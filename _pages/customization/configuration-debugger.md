---
title: "Debugger Configuration"
layout: single
classes: wide
permalink: "/customization/configuration-debugger/"
author_profile: false
sidebar:
  nav: "docs"
---

## Debugger configuration files

A Debugger can have its own configuration file, but normally shares the Agent's `main.yaml` on the same host. Use the Agent's site name and MD5 mapping for the Debugger.

## Manual file mode

Git-backed configuration is the default. To use a local file, provide `main.yaml` at startup. This is the same [manual file mode used by the Agent](/customization/configuration-agent/#manual-file-mode), and both services can share the file on one node.

**Docker/Podman:**

```bash
./run.sh -i latest -m /path/to/main.yaml
```

The startup script mounts the file under `/etc/siterm-config/main.yaml`, sets `MAIN_CONFIG_FILE`, sets `MAPPING_TYPE=Agent`, and SiteRM skips the Git configuration fetch. You can also configure the same behavior directly in `debugger/conf/etc/siterm.yaml`:

```yaml
SITENAME: T3_US_SITENAME
MAPPING_TYPE: Agent
MAIN_CONFIG_FILE: /etc/siterm-config/main.yaml
```

**Kubernetes (Helm, `siterm-debugger` chart):**

```yaml
manualConfig:
  enabled: true
  main: |
    MAIN:
      general:
        sitename: T3_US_SITENAME
```

Debugger has no separate mapping type. Its `MAPPING_TYPE` is always `Agent`; the chart and `run.sh` set it automatically.
