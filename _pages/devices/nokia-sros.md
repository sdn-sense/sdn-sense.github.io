---
title: "Nokia SR-OS"
layout: single
classes: wide
permalink: "/devices/nokia-sros/"
author_profile: false
sidebar:
  nav: "docs"
---

## Overview

**Nokia SR-OS** (Service Router Operating System) runs on Nokia 7750 SR and related service-router platforms, formerly sold under Alcatel-Lucent. The SiteRM integration is in development and is expected in 2026.

| Property | Value |
|---|---|
| **Ansible `network_os`** | `sense.nokiasros.nokiasros` *(planned)* |
| **Ansible Collection** | [sense-nokiasros-collection](https://github.com/sdn-sense/sense-nokiasros-collection) *(in development)* |
| **VLAN Creation** | No *(planned)* |
| **BGP Control** | No *(planned)* |
| **BGP Multipath** | No *(planned)* |
| **QoS (network-level)** | No *(planned)* |
| **Ping / Traceroute** | No *(planned)* |
| **Viz in MRML** | No *(planned)* |

---

## Current Status

The `sense-nokiasros-collection` repository is a placeholder and does not contain implementation code yet. SiteRM cannot read or configure Nokia SR-OS devices at this time.

If your site requires Nokia SR-OS integration, contact the SENSE team at [sense-user@googlegroups.com](mailto:sense-user@googlegroups.com) to discuss requirements and timelines.

---

## Useful Links

- [sense-nokiasros-collection GitHub](https://github.com/sdn-sense/sense-nokiasros-collection) *(placeholder)*
- [Nokia SR-OS Documentation](https://documentation.nokia.com/)
- [Back to Supported Network Devices](/getting-started/install-supported-network-devices/)
