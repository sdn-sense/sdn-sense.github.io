---
title: "Quality of Service"
layout: single
classes: wide
permalink: "/operational/quality-of-service/"
author_profile: false
sidebar:
  nav: "docs"
---

## Overview

SENSE applies Quality of Service (QoS) at the host and, on supported hardware, at the network device. The request type determines where SiteRM places the rules:

- End-to-end path: applies explicit QoS to one host.
- L3 path between routers: targets an IP range that may contain several physical, virtual, or containerized hosts. SiteRM divides the requested bandwidth among hosts registered with the Frontend.
- Multipath L3 path between routers: uses several paths between BGP peers and adds their QoS allocations together.

SiteRM defines host rules with [FireHOL FireQOS](https://firehol.org/tutorial/fireqos-new-user/), which translates them into Linux traffic-control (`tc`) commands.

---

## End-to-end path requests (Layer2)

For an end-to-end Layer 2 request, the SiteRM Agent can enforce three modes.

### L2 HardQoS

With a 10 Gbps NIC, VLAN 3600, IP `10.1.2.3/24`, and a 1 Gbps hard-QoS request, the Agent limits the VLAN interface to 1 Gbps and assigns the remaining 9 Gbps to the master interface.
  
  ```bash
  vlan.3600 committed 1 Gbps, max 1 Gbps
    class default rate 1Gbps
  <master_interface> committed 9 Gbps max 9 Gbps
  ```

### L2 SoftQoS

With the same NIC, VLAN, address, and request, soft QoS reserves 1 Gbps but lets the VLAN use up to 10 Gbps when there is no contention.

  ```bash
  vlan.3600 committed 1 Gbps, max 10 Gbps
    class default rate 1Gbps
  <master_interface> committed 9 Gbps max 10 Gbps
  ```

### L2 BestEffort

For `bestEffort`, the Agent reserves 100 Mbps and lets the VLAN use available capacity up to the 10 Gbps link rate.

  ```bash
  vlan.3600 committed 1 Gbps, max 10 Gbps
    class default rate 100mbps
  <master_interface> committed 9 Gbps max 10 Gbps
  ```

---

## L3 path requests between routers

For an L3 request, the Frontend and Agents divide the allocation for an IP range across the matching hosts.

With BGP multipath, SiteRM adds the QoS values from all path requests.

### Example scenario

- Site Uplink: 100 Gbps
- 10 SiteRM Agents, each on a 10 Gbps NIC
- Request: 50 Gbps to an IP range shared among multiple hosts

#### Calculation

- `TotalHostSpeed = 10 × 10 Gbps = 100 Gbps`
- `Requested = 50 Gbps`
- `NewRate = 5 Gbps/server`

SiteRM weights each server's allocation by NIC speed. A 100 Gbps server therefore receives a larger share than a 40 Gbps server.

### Host-level enforcement modes

#### L3 HardQoS

Each host receives a rule for the IP range, such as `192.168.0.0/24`, with a 5 Gbps guarantee and may use up to its 10 Gbps link rate when capacity is free.
  
```bash
  <master_interface> committed 5 Gbps max 10 Gbps
    class priority1 commit 5Gbps max 5Gbps
      match <src_ip_range|dst_ip_range>
    class default commit 5Gbps max 5Gbps
```

#### L3 SoftQoS

Each host receives a rule for the IP range with a 5 Gbps guarantee and may use up to its 10 Gbps link rate when capacity is free.
  
```bash
  <master_interface> committed 5 Gbps max 10 Gbps
    class priority1 commit 5Gbps max 10Gbps
      match <src_ip_range|dst_ip_range>
    class default commit 5Gbps max 10Gbps
```

### L3 BestEffort

Each host receives a 100 Mbps minimum for the IP range and may use up to its 10 Gbps link rate when capacity is free.

  ```bash
  <master_interface> committed 100mbps max 10 Gbps
    class priority1 commit 100mbps max 10Gbps
      match <src_ip_range|dst_ip_range>
    class default commit 9900mbps max 10Gbps
  ```

## Multus and private network namespaces

The SiteRM Agent applies L3 QoS by matching the requested IP range with the addresses it sees on the host. A container with a private network namespace has its own interfaces and addresses, and the Agent does not see them. This is the case for:

- Kubernetes pods with a Multus interface (macvlan, ipvlan, VLAN, SR-IOV)
- Docker or Podman containers on a macvlan or ipvlan network
- Services in a named network namespace on a host

For these, run the standalone QoS service **`siterm-qos`** inside the container, or in a second container of the same pod. It is one Python file that does only QoS. A site can add it to its own image and point it at its SiteRM Frontend. The container does not need a SiteRM Agent.

| Where the storage service runs | QoS is applied by |
| --- | --- |
| Bare metal, or a container with `hostNetwork` | SiteRM Agent (FireQOS) |
| Container with a private network namespace | `siterm-qos` in that namespace |

Each container shapes its own part of the request:

```text
share = request x capacity of the container / capacity of all containers in the range
```

`guaranteedCapped` is a hard limit at this share. `softCapped` and `bestEffort` may use the capacity of the container when it is free.

Installation, configuration and troubleshooting: [QoS only service (siterm-qos)](/optional-install/siterm-qos/).

## Admin-controlled host QoS

When `qos.admin_control: true` is enabled in an Agent's `main.yaml` (default `false`), site administrators (`admin` permission in `siterm-usertool`) can apply host-level FireQOS classes from the Frontend Web UI (**Host QoS**, `/qos.html`) or the `/api/<sitename>/qos` REST endpoints ([siterm#1020](https://github.com/sdn-sense/siterm/pull/1020)).

```text
interface ens1f0np0 admin-out output rate 100gbit
  class bulk commit 20gbit max 100gbit burst 300000 cburst 300000
    match6 dst 2001:db8:10::/48
```

- **Validated FireQOS subset.** Both the Frontend and Agent validate each line before writing `/etc/firehol/fireqos.conf`. Only `interface` / `interface46`, `class` (`group` is reserved), and `match` / `match6` (`src`, `dst`, `sport`, `dport`, `all`) statements with integer rates (`kbit`, `mbit`, `gbit`, or `%`) and allowlisted `tc` parameters (`mtu`, `mpu`, `quantum`, `burst`, `cburst`, `qdisc`) are accepted; `minrate` and shell metacharacters are rejected.
- **Capacity accounting.** Once an Agent reports a policy as `applied`, the committed bandwidth per NIC (counting at least 1% of the interface rate for each named non-`default` class, keeping at least 1 Mbps free for SENSE) is subtracted from the host's advertised `maximumCapacity`, preventing SENSE from overcommitting the link.
- **Coexistence and rollback.** Admin QoS coexists with SENSE VLAN circuits (`privatens` VLAN devices) and is suspended automatically while a site-wide **QoS Stop** is active. Because FireQOS allows one block per network device, an active SENSE Layer 3 block on the same master NIC is reported as a conflict. If `fireqos start` fails, the Agent rolls back to the previous rules and reports `failed` with stderr.
- **Admin API endpoints.** `GET /api/<sitename>/qos` lists policies and Agent status; `PUT /api/<sitename>/qos` validates and queues a new policy version (`hostnames` or `["*"]`, `config`, and `baseversion`); `PUT /api/<sitename>/qos/state` toggles `enabled`; and `GET /api/<sitename>/qos/<hostname>` returns a host's policy history.

## Traffic control tuning support

Administrators can tune the `tc` parameters in the SiteRM configuration:

```bash
mtu 9000 mpu 9000 quantum 200000 burst 300000 cburst 300000 qdisc sfq balanced
```

Values such as `mtu`, `quantum`, and `burst` control jumbo-frame and burst behavior. See the [FireQOS manual](https://firehol.org/fireqos-manual.html) before changing them.

### Network-level enforcement (beta feature)

SiteRM also supports QoS provisioning at the switch/router level for Dell OS9-based systems.

- If a request is for 50 Gbps for an L3 path, the SiteRM Frontend's ProvisioningService can configure policing rules on the network device:
  - IP Range (e.g., 192.168.0.0/24): **policed at 50 Gbps**
  - See Dell OS9 rate-police CLI: [Dell Documentation](https://www.dell.com/support/manuals/en-us/dell-emc-os-9/s4048-on-9.14.2.8-cli-pub/rate-police?guid=guid-ad1fa7fb-ad93-4ae2-973b-84dce2c6f057&lang=en-us)

This beta feature is limited to Dell OS9. The SENSE team is evaluating network-device QoS on other platforms.

<a id="summary"></a>
