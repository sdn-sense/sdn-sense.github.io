---
title: "Agent Configuration"
layout: single
classes: wide
permalink: "/customization/configuration-agent/"
author_profile: false
sidebar:
  nav: "docs"
---

<a id="intro"></a>

## Configuration files

An Agent reads one file from its configuration directory:

* `main.yaml`: settings for that Agent

The file must be inside the Agent directory described in [Configuration Layout](/customization/configuration-layout/):

```bash
└── T3_US_SITENAME
    ├── Agent01 (directory)
    │   └── main.yaml (file)
    ├── FE (directory)
    └── mapping.yaml (file)
```

The tables below describe the available settings.

## Manual file mode

Git-backed configuration is the default. To run an Agent or Debugger from a local `main.yaml` file instead, provide that file at startup.

**Docker/Podman:**

```bash
./run.sh -i latest -m /path/to/main.yaml
```

The startup script mounts the file under `/etc/siterm-config/main.yaml`, sets `MAIN_CONFIG_FILE`, and SiteRM skips the Git configuration fetch. You can also configure the same behavior in `agent/conf/etc/siterm.yaml` or `debugger/conf/etc/siterm.yaml`:

```yaml
SITENAME: T3_US_SITENAME
MAPPING_TYPE: Agent
MAIN_CONFIG_FILE: /etc/siterm-config/main.yaml
```

**Kubernetes (Helm):**

```yaml
manualConfig:
  enabled: true
  main: |
    MAIN:
      general:
        sitename: T3_US_SITENAME
```

## Agent Configuration (`Agent01/main.yaml`)

### `MAIN.general`

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `ip` | Yes | - | Host IP address. The Frontend uses it as the Agent's unique identifier during registration. |
| `sitename`  | Yes | - | Site name in the form `T<level>_<two-letter-country>_<facility>`. It must match the Frontend's `sitename`. |
| `webdomain` | Yes | - | Full URL of the Frontend. |
| `logDir` | No | `/var/log/siterm-agent/` | Directory for Agent logs. |
| `logLevel` | No | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`). |
| `privatedir` | No | `/opt/siterm/config/` | Base directory for runtime artifacts. |
| `node_exporter` | No | - | Node Exporter host and port. See [Node Exporter Installation](/main-install/node-exporter/). |

---

### `MAIN.agent`

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `interfaces` | Yes | - | Interfaces that SENSE may control. |
| `hostname` | Yes | - | Fully qualified hostname. |

---

### `MAIN.<PORT_NAME>`

Every interface listed under `MAIN.agent.interfaces` needs a matching `MAIN.<PORT_NAME>` section:

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `switch` | Yes | - | Switch connected to this host interface. |
| `port` | Yes | - | Port on that switch. |
| `vlan_range` | Yes | - | VLANs SENSE may create on this interface. Supports comma-and-dash syntax such as `100-200,300`. |

<a id="83-mainqos"></a>

### `MAIN.qos`

This section controls host-level QoS for paths created by SENSE. [Quality of Service](/operational/quality-of-service/) explains how each policy behaves.

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `policy` | Yes | - | `hostlevel` when the host can see every managed IP; `privatens` when traffic runs in private network namespaces. |
| `qos_params` | No | `mtu 9000 mpu 9000 quantum 200000 burst 300000 cburst 300000 qdisc sfq balanced` | Traffic-control parameters tuned for high-throughput transfers. See [Quality of Service](/operational/quality-of-service/) before changing them. |
| `admin_control` | No | `False` | Allows site administrators to push validated host-level FireQOS policies from the Frontend Web UI (**Host QoS**) or `/api/<sitename>/qos`. See [Admin-controlled host QoS](/operational/quality-of-service/#admin-controlled-host-qos). |
| `interfaces` | Yes | - | Interfaces on which SiteRM may configure QoS. Include `master_intf`. With bridges, the configured interface and `master_intf` may differ; `master_intf` identifies the interface carrying the traffic. |

Example:

```yaml
qos:
  policy: hostlevel
  admin_control: false
  qos_params: "mtu 9000 mpu 9000 quantum 200000 burst 300000 cburst 300000 qdisc sfq balanced"
  interfaces:
    ens1f0np0:
      master_intf: ens1f0np0
```
