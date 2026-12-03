---
title: "Configuration Layout"
layout: single
classes: wide
permalink: "/customization/configuration-layout/"
author_profile: false
sidebar:
  nav: "docs"
---

Never commit passwords, private keys, or Ansible credentials to a public repository. See [Supported Network Devices](/getting-started/install-supported-network-devices/) for Ansible configuration details.

## Main Site directory

SiteRM configuration files must be valid YAML. Store them in a GitHub or GitLab repository under a `/<SITENAME>/` directory. Omit settings that should keep their defaults.

The SENSE team maintains the public [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Each site directory needs a `mapping.yaml` file in this format:

```yaml
---
8feb35ed655904aa30d466658756a87f: # echo -n "<hostname>" | md5sum - replace hostname with full fqdn
  config: FE/ # This is the directory where configuration files will be stored for that hostname. Directory name can be anything. To make it easier in future, preferrable to use fqdn hostname for dir names
  maintainer: "Justas Balcas" # Name of the person responsible for the this specific deployment
  status: production # Status of the deployment. Can be production, development, testing
  type: FE # Type of the deployment. Can be FE, Agent, Debugger
8e27a5535404f39045af089421c38e78: # echo -n "<hostname>" | md5sum - replace hostname with full fqdn
  config: Agent01/
  maintainer: "Justas Balcas"
  status: production
  type: Agent
```

The `config` directory name does not identify the host; the MD5 key in `mapping.yaml` does. An FQDN such as `red-xfer1.example.edu/` is usually easiest to recognize, though numbered directories such as `Agent01/` also work. Give every DTN its own directory and mapping entry.

Every site needs at least one Frontend. A minimal site directory looks like this:

```bash
└── T3_US_SITENAME (directory)
    ├── Agent01 (directory)
    ├── FE (directory)
    └── mapping.yaml (file)
```

## Manual configuration files

Git-backed configuration is the default mode. SiteRM can also read local configuration files directly when `MAIN_CONFIG_FILE` is specified in `/etc/siterm.yaml` or passed as an environment variable.

In manual mode:

* Frontend reads `main.yaml`, `auth.yaml`, and optionally `auth-re.yaml` directly from the paths configured by `MAIN_CONFIG_FILE`, `AUTH_CONFIG_FILE`, and `AUTH_RE_CONFIG_FILE`.
* Agent and Debugger read `main.yaml` directly from `MAIN_CONFIG_FILE`.
* `MAPPING_TYPE` must be `FE` for Frontend and `Agent` for Agent/Debugger when it cannot be inferred.
* If `MAIN_CONFIG_FILE` is not specified, SiteRM keeps the existing Git clone/pull behavior.

Example Frontend bootstrap:

```yaml
SITENAME: T3_US_SITENAME
MAPPING_TYPE: FE
MAIN_CONFIG_FILE: /etc/siterm-config/main.yaml
AUTH_CONFIG_FILE: /etc/siterm-config/auth.yaml
AUTH_RE_CONFIG_FILE: /etc/siterm-config/auth-re.yaml
```

Example Agent or Debugger bootstrap:

```yaml
SITENAME: T3_US_SITENAME
MAPPING_TYPE: Agent
MAIN_CONFIG_FILE: /etc/siterm-config/main.yaml
```

## Frontend configuration files

The Frontend configuration directory contains three files:

* `main.yaml`: Frontend settings
* `auth.yaml`: exact certificate identities allowed to use the Frontend
* `auth-re.yaml`: certificate identities matched with regular expressions

All three files must exist in a directory mapped as type `FE`:

```bash
└── T3_US_SITENAME
    ├── Agent01 (directory)
    ├── FE (directory)
    │   ├── auth-re.yaml (file)
    │   ├── auth.yaml (file)
    │   └── main.yaml (file)
    └── mapping.yaml (file)
```

## Agent configuration files

Each Agent directory contains one file, `main.yaml`, with that Agent's configuration:

```bash
└── T3_US_SITENAME
    ├── Agent01 (directory)
    │   └── main.yaml (file)
    ├── FE (directory)
    │   ├── auth-re.yaml (file)
    │   ├── auth.yaml (file)
    │   └── main.yaml (file)
    └── mapping.yaml (file)
```

## Debugger configuration files

A Debugger can have its own configuration file, but normally shares the Agent's `main.yaml` on the same node.
