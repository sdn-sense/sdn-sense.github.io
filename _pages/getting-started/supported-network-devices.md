---
title: "Supported Network Devices"
layout: single
classes: wide
permalink: "/getting-started/install-supported-network-devices/"
author_profile: false
sidebar:
  nav: "docs"
---

SiteRM supports the following network platforms and control options. `1` means supported; `0` means unsupported.

|      Switch OS      | Viz in MRML | VLAN Creation | VLAN Translation | Ping/Traceroute | BGP Control | BGP Multipath |      QoS      |                                          Comments                                          |
|:-------------------:|:-----------:|:-------------:|:----------------:|:---------------:|:-----------:|:-------------:|:-------------:|:------------------------------------------------------------------------------------------:|
|         RAW         |      1      |       0       |        0         |        0        |      0      |       0       |       0       |   RAW Plugin (Fake switch, no control on hardware. use only if instructed by SENSE Team)   |
|      [Dell OS 9](/devices/dell-os9/)      |      1      |       1       |        0         |        1        |      1      |       0       |  1 (see note below)  |    [Dell OS9 Ansible Collection](https://github.com/sdn-sense/sense-dellos9-collection)    |
|     [Dell OS 10](/devices/dell-os10/)      |      1      |       1       |        0         |        1        |      1      |       1       |       0       |   [Dell OS10 Ansible Collection](https://github.com/sdn-sense/sense-dellos10-collection)   |
|     [Azure SONiC](/devices/azure-sonic/)     |      1      |       1       |        0         |        1        |      1      |       1       |       0       |   [Azure SONiC Ansible Collection](https://github.com/sdn-sense/sense-sonic-collection)    |
|     [Arista EOS](/devices/arista-eos/)      |      1      |       1       |        0         |        1        |      0      |       0       |       1       |  [Arista EOS Ansible Collection](https://github.com/sdn-sense/sense-aristaeos-collection)  |
|    [Juniper Junos](/devices/juniper-junos/)    |      1      |       1       |        0         |        1        |      1      |       1       |       0       |  [Juniper Junos Ansible Collection](https://github.com/sdn-sense/sense-junos-collection). EX/QFX standard mode plus MX/PTX virtual-switch mode (`ansparams.vlanmode`)   |
|       [FreeRTR](/devices/freertr/)       |      1      |       0       |        0         |        0        |      0      |       0       |       0       |    [FreeRTR Ansible Collection](https://github.com/sdn-sense/sense-freertr-collection)     |
|  [Cisco Nexus 9/10](/devices/cisco-nexus/)   |      1      |       1       |        0         |        1        |      1      |       1       |       0       | [Cisco Nexus 9 Ansible Collection](https://github.com/sdn-sense/sense-cisconx9-collection) |
|   [FRRouting (FRR)](/devices/frr/)   |      1      |       1       |        0         |        1        |      1      |       1       |       0       |     [FRRouting Ansible Collection](https://github.com/sdn-sense/sense-frr-collection)      |
| [FRRouting (FRR+VPP)](/devices/frr/) |      1      |       1       |        0         |        1        |      1      |       1       |       0       |     [FRRouting Ansible Collection](https://github.com/sdn-sense/sense-frr-collection)      |
|     Mellanox OS     |      0      |       0       |        0         |        0        |      0      |       0       |       0       |                          Development, expected 2026                                        |
|     [Nokia SR OS](/devices/nokia-sros/)     |      0      |       0       |        0         |        0        |      0      |       0       |       0       |    [Nokia SR-OS Collection](https://github.com/sdn-sense/sense-nokiasros-collection). Development, expected 2026   |

The columns mean the following:

* **Viz in MRML** means SiteRM can read the device configuration and represent it in the MRML model. On Dell OS 10, SiteRM runs these commands to collect the data. See the Ansible collection for each other device to find its command set.

```bash
  show running-config
  show lldp neighbors detail
  show interfaces
  show vlans
  show interface port-channel
  show system
```

* **VLAN Creation** means SiteRM can create and delete VLANs on the device. The example below shows the Dell OS 10 commands for a SENSE-provisioned VLAN. Your site's [Git configuration](https://github.com/sdn-sense/rm-configs/) controls the allowed IP ranges, MTU, VRF, and ports for each device. For other platforms, see the [Ansible templates](https://github.com/sdn-sense/ansible-templates/tree/master/project/templates).

```bash
# Create
interface vlan 3618
 mtu 9216
 ip vrf forwarding Vrf_sense01
 description urn:ogf:network:service+8731092c-0bcb-4233-992d-d70c0a9fe144:vt+l2-policy::Connection_2
 ipv6 address fc00:0:504:4000:0:0:0:1/64
 no shutdown
interface Port-channel 102
 switchport trunk allowed vlan 3618
# Delete
no interface vlan 3618
# Note: It does not execute vlan deletion from switchport trunk, as Dell OS 10 takes care that automatically once vlan deleted. This might be diff for other devices, as each has unique set of commands.
```

* **VLAN Translation** is not currently supported.

* **Ping/Traceroute** means SiteRM can run a ping or traceroute after assigning an IP address to the provisioned VLAN. These are the Dell OS 10 commands. For other devices, see the templates ending in `_ping.j2` or `_traceroute.j2` in the [Ansible templates repository](https://github.com/sdn-sense/ansible-templates/tree/master/project/templates).

```bash
ping6 vrf Vrf_sense01 fc00:0:504:4000:0:0:0:2 -c 10 -i 5
traceroute vrf Vrf_sense01 fc00:0:504:4000:0:0:0:2
```

* **BGP Control** lets SiteRM configure BGP on the device. SiteRM accepts advertisements only for the ranges in the site's Git configuration, which also sets the BGP ASN, allowed public and private IPv6 ranges, and VRF options. The example below shows the Dell OS 10 commands. For other devices, see the [Ansible templates](https://github.com/sdn-sense/ansible-templates/tree/master/project/templates).

```bash
#BPG Create
route-map sense-eb95dea88c650f9564357b952959e48d-mapin permit 10
 match ipv6 address sense-eb95dea88c650f9564357b952959e48d-from
route-map sense-eb95dea88c650f9564357b952959e48d-mapout permit 10
 match ipv6 address sense-eb95dea88c650f9564357b952959e48d-to

router bgp 64516
 vrf Vrf_sense01
  address-family ipv6 unicast
   network 2605:d9c0:6:2655::/64
  neighbor fc00:0:504:4000:0:0:0:2
   remote-as 65000
   no shutdown
   address-family ipv6 unicast
     activate
     route-map sense-eb95dea88c650f9564357b952959e48d-mapin in
     route-map sense-eb95dea88c650f9564357b952959e48d-mapout out
ipv6 prefix-list sense-eb95dea88c650f9564357b952959e48d-from permit 2001:48d0:3001:11c::/64
ipv6 prefix-list sense-eb95dea88c650f9564357b952959e48d-to permit 2605:d9c0:6:2655::/64

# BGP Delete
no route-map sense-eb95dea88c650f9564357b952959e48d-mapin
no route-map sense-eb95dea88c650f9564357b952959e48d-mapout

router bgp 64516
 vrf Vrf_sense01
  address-family ipv6 unicast
   no network 2605:d9c0:6:2655::/64
  no neighbor fc00:0:504:4000:0:0:0:2
no ipv6 prefix-list sense-eb95dea88c650f9564357b952959e48d-from
no ipv6 prefix-list sense-eb95dea88c650f9564357b952959e48d-to
```

* **BGP Multipath** lets SiteRM install several routes to the same destination for load balancing and redundancy. It needs no separate SiteRM setting. SiteRM creates the required VLANs, route maps, prefix lists, and BGP peers through the existing VLAN and BGP workflows.

* **QoS** lets SiteRM control Quality of Service on supported network devices. The site switch configuration supplies these defaults, which a site can override:

```json
"qos_policy": {
    "traffic_classes": {
        "default": 1,
        "bestEffort": 2,
        "softCapped": 4,
        "guaranteedCapped": 7
    },
    "max_policy_rate": "268000",
    "burst_size": "256"
}
```

Device limits still apply. Dell allows at most three rate limits per port, while Arista imposes a maximum policy rate. The relevant settings are:

```bash
    max_policy_rate is the maximum police rate that can be set for a class.
    burst_size is the maximum burst size.
```

SENSE can request `guaranteedCapped`, `softCapped`, or `bestEffort` bandwidth. SiteRM calculates each allocation from the available port capacity and the active requests:

* Available port capacity. A site can override this value in the RM configuration to reserve part of the link for other traffic.
* For a `guaranteedCapped` request, SiteRM adds the following Arista configuration:

```bash
    policy-map type quality-of-service SENSE_QOS
       class VLAN{VLAN_ID}
          set traffic-class {TRAFFICCLASSGC}
          police rate {GC_REQUEST_BW} mbps burst-size {BURST_SIZE} mbytes
```

* After configuring all `guaranteedCapped` allocations, SiteRM calculates the remaining bandwidth:

```bash
{NewRemainingCapacity} = {AvailablePortCapacity} - {ActiveGuaranteedCapped}
```

* For `softCapped`, SiteRM configures:

```bash
   class VLAN{VLAN_ID}
      set traffic-class {TRAFFICCLASSSC}
      police rate {SC_REQUEST_BW} mbps burst-size {BURST_SIZE} mbytes \
         action set drop-precedence rate {NewRemainingCapacity} mbps burst-size {BURST_SIZE} mbytes
```

* For `bestEffort`, SiteRM configures at least 100 Mbps and allows traffic to use the remaining capacity:

```bash
   class VLAN{VLAN_ID}
      set traffic-class {TRAFFICCLASSBE}
      police rate 100 mbps burst-size {BURST_SIZE} mbytes \
         action set drop-precedence rate {NewRemainingCapacity} mbps burst-size {BURST_SIZE} mbytes
```

Both `softCapped` and `bestEffort` can use the capacity left after `guaranteedCapped` requests. When they compete, the traffic classes decide priority: `bestEffort` uses class 2 and has lower priority than `softCapped` in class 4.
