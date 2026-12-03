---
title: "FreeRTR"
layout: single
classes: wide
permalink: "/devices/freertr/"
author_profile: false
sidebar:
  nav: "docs"
---

## Overview

**FreeRTR** is an open-source router written in Java. SiteRM uses the `sense.freertr` Ansible collection to read FreeRTR facts and add them to the MRML topology model. The integration does not yet provision the router.

| Property | Value |
|---|---|
| **Ansible `network_os`** | `sense.freertr.freertr` |
| **Ansible Collection** | [sense-freertr-collection](https://github.com/sdn-sense/sense-freertr-collection) |
| **VLAN Creation** | No |
| **BGP Control** | No |
| **BGP Multipath** | No |
| **QoS (network-level)** | No |
| **Ping / Traceroute** | No |
| **Viz in MRML** | Yes |

---

## Ansible Inventory Configuration

```yaml
inventory:
  freertr_s0:
    network_os: sense.freertr.freertr
    host: 192.168.1.10
    user: admin
    pass: <password>            # or use sshkey
    # sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
```

---

## Facts Collection

SiteRM runs these commands to collect topology and interface data from FreeRTR:

```bash
show platform
show running-config
show interfaces
show ipv4 interface
show ipv6 interface
show lldp neighbor
show vrf routing
```

For per-VRF routing information (one command per discovered VRF):

```bash
show ipv4 route <vrf_name>
show ipv6 route <vrf_name>
```

For per-interface LLDP detail (one command per interface with LLDP neighbors):

```bash
show lldp detail <interface_name>
```

SiteRM extracts:
- Platform version, hardware ID, hostname (`show platform`)
- Full running configuration (`show running-config`)
- Interface status, descriptions, MAC addresses, MTU, bandwidth (`show interfaces`)
- IPv4 and IPv6 addresses per interface (`show ipv4 interface`, `show ipv6 interface`)
- LLDP neighbors, including the remote hostname, port, and chassis ID used to stitch the topology
- VRF routing tables with IPv4 and IPv6 routes per VRF

---

## Current Status and Roadmap

FreeRTR support is limited to visualization:

- Supported: facts collection and representation in the MRML topology model
- Not yet supported: VLAN provisioning, BGP control, QoS, or active ping and traceroute probes

Full control-plane integration (VLAN creation, BGP) is planned for a future release. If your site requires FreeRTR control, contact the SENSE team.

---

## Switch Configuration in `main.yaml`

```yaml
freertr_s0:
  vlan_range:
    - 3600-3699
  allports: false
  ports:
    eth0:
      capacity: 100000         # Port capacity in Mbps
    eth1:
      capacity: 100000
      isAlias: urn:ogf:network:remote-site.net:2024:freertr_s0:port_xyz
      wanlink: true
```

Do not configure `rsts_enabled` or `private_asn` for FreeRTR; BGP control is not supported yet.

---

## Known Limitations and Notes

- FreeRTR is only used for topology discovery (MRML visualization). No provisioning operations are performed on FreeRTR devices by SENSE.
- LLDP must be enabled on FreeRTR interfaces for automatic topology stitching with adjacent devices.
- The facts collector dynamically discovers VRFs and issues routing commands per VRF. Large numbers of VRFs will result in more SSH commands per collection cycle.

---

## Useful Links

- [sense-freertr-collection GitHub](https://github.com/sdn-sense/sense-freertr-collection)
- [FreeRTR Project](http://www.freertr.org/)
- [Back to Supported Network Devices](/getting-started/install-supported-network-devices/)
