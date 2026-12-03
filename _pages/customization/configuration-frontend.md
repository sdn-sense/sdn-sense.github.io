---
title: "Frontend Configuration"
layout: single
classes: wide
permalink: "/customization/configuration-frontend/"
author_profile: false
sidebar:
  nav: "docs"
---

<a id="intro"></a>

## Configuration files

The Frontend reads three files from its configuration directory:

* `main.yaml`: Frontend and site settings
* `auth.yaml`: exact certificate identities allowed to use the Frontend
* `auth-re.yaml`: certificate identities matched with regular expressions

All three files must exist in a directory mapped as type `FE`. See [Configuration Layout](/customization/configuration-layout/) for the full repository structure.

```bash
└── T3_US_SITENAME
    ├── Agent01 (directory)
    ├── FE (directory)
    │   ├── auth-re.yaml (file)
    │   ├── auth.yaml (file)
    │   └── main.yaml (file)
    └── mapping.yaml (file)
```

The advanced `main.yaml` sections (`ansible`, `daemoncontrols`, `debuggers`, `prefixes`, `servicedefinitions`, `snmp`) are documented in [Advanced Frontend Configuration](/customization/configuration-advanced/).

<a id="frontend-configuration-authyaml-and-auth-reyaml"></a>

## Frontend authentication (`auth.yaml` and `auth-re.yaml`)


For X.509 machine-to-machine authentication, the Frontend accepts certificates whose distinguished names (DNs) appear in the site's authentication files. Store exact DNs in `/<SITENAME>/<FE_DIRNAME>/auth.yaml`; the example layout uses `/T3_US_SITENAME/FE/auth.yaml`. Add the certificate DN for every DTN or host that must call the Frontend. This example grants the SENSE services write access:

```yaml
senseoprod: # This is username. Must be unique between auth.yaml and auth-re.yaml file
  full_dn: "/C=US/O=Internet2/CN=InCommon RSA Server CA 2/C=US/ST=California/O=Energy Sciences Network/CN=sense-o.es.net"
  permissions: w # Permissions - r is for read; w is for write. SENSE Requires full write permissions. Read permissions for users/operators, that do not require any modification capabilities.
  allowed_ips: # Optional. If omitted, this credential is allowed from any client IP.
    - 198.51.100.10/32
    - 2001:db8:1234::/64
senseodev:
  full_dn: "/C=US/O=Internet2/CN=InCommon RSA Server CA 2/C=US/ST=California/O=Energy Sciences Network/CN=sense-o-dev.es.net"
  permissions: w
senseoeast:
  full_dn: "/C=US/O=Internet2/CN=InCommon RSA Server CA 2/C=US/ST=California/O=Energy Sciences Network/CN=sense-o-east.es.net"
  permissions: w
```

Use `auth-re.yaml` only when a regular expression must match several identities. This example accepts IGTF server certificates whose CN is a host below `unl.edu`. If no regular-expression match is needed, create an empty `auth-re.yaml`.

```yaml
unlallhosts:
  full_dn: "/C=US/O=Internet2/CN=InCommon RSA IGTF Server CA 3/O=University of Nebraska-Lincoln/CN=[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?.unl.edu"
  permissions: w
```

### Entry format

```yaml
username:
  full_dn: "<X.509 Distinguished Name or regex>"
  permissions: r | w
  allowed_ips:
    - "<IPv4 or IPv6 CIDR>"
```

### Fields

| Field | Required | Description |
| --- | --- | --- |
| `full_dn` | **Yes** | Full X.509 Distinguished Name. Regex allowed only in `auth-re.yaml`. |
| `permissions` | **Yes** | `r` = read-only, `w` = read/write. SENSE requires write access. |
| `allowed_ips` | No | Optional list of IPv4 or IPv6 CIDR ranges allowed to use this credential. If this field is not specified, requests for that credential are allowed from any client IP. If specified, it must be a non-empty list, for example `198.51.100.10/32` or `2001:db8:1234::/64`. |

<a id="frontend-configuration-mainyaml"></a>

## Frontend settings (`main.yaml`)

### `MAIN.general`

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `logDir` | No | `/var/log/siterm-site-fe/` | Directory for Frontend logs. |
| `logLevel` | No | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`). |
| `privatedir` | No | `/opt/siterm/config/` | Base directory for runtime artifacts. |
| `sitename` | Yes | - | Site name in the form `T<level>_<two-letter-country>_<facility>`. It should match the site directory. |
| `webdomain` | Yes | - | Full Frontend URL, normally `https://<fqdn>:443`. |
| `probes` | No | predefined list | Prometheus probe names for health checks run by SENSE Monitoring tools. |

Default probes:

```bash
https_v4_siterm_2xx
icmp_v4
icmp_v6
https_v6_siterm_2xx
```

## Site configuration (`MAIN.<SITENAME>`)

The value of `MAIN.general.sitename` must have a matching site section.

### Site section

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `domain` | **Yes** | - | DNS domain of the site. |
| `latitude` | **Yes** | - | Geographic latitude of the site. |
| `longitude` | **Yes** | - | Geographic longitude of the site. |
| `plugin` | **Yes** | - | Control plugin (`ansible` or `raw`). |
| `privatedir` | No | `/opt/siterm/config/<SITENAME>/` | Site-specific runtime directory. |
| `year` | **Yes** | - | First deployment year. |
| `metadata` | No | - | Arbitrary site metadata for lookup and site description. |
| `switch` | **Yes** | - | Names of switches controlled by SiteRM, such as `["cisco_s0", "arista_s1"]`. |
| `ipv4-address-pool` | **No** | `"10.251.85.0/24", "10.251.86.0/24", "10.251.87.0/24", "10.251.88.0/24", "10.251.89.0/24", "172.16.3.0/30", "172.17.3.0/30", "172.18.3.0/30", "172.19.3.0/30", "172.31.10.0/24", "172.31.11.0/24", "172.31.12.0/24", "172.31.13.0/24", "172.31.14.0/24", "172.31.15.0/24"` | IPv4 addresses SENSE may configure on the switch or router. Replace or exclude any range already used on the device. |
| `ipv6-address-pool` | **No** | `"fc00:0000:0100::/40", "fc00:0000:0200::/40", "fc00:0000:0300::/40", "fc00:0000:0400::/40", "fc00:0000:0500::/40", "fc00:0000:0600::/40", "fc00:0000:0700::/40", "fc00:0000:0800::/40", "fc00:0000:0900::/40", "fc00:0000:ff00::/40"` | IPv6 addresses SENSE may configure on the switch or router. Replace or exclude any range already used on the device. |
| `ipv4-subnet-pool` | No | - | IPv4 subnets allowed for SENSE to be advertised via BGP. |
| `ipv6-subnet-pool` | No | - | IPv6 subnets allowed for SENSE to be advertised via BGP. |

---

## Switch configuration (`MAIN.<SWITCHNAME>`)

Every name in `MAIN.<SITENAME>.switch` needs a corresponding `MAIN.<SWITCH_NAME>` section.

### Switch defaults (auto-injected)

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `rsts_enabled` | No | - | Enables BGP control. Accepts `ipv4`, `ipv6`, or `ipv4,ipv6`. The site section must define the matching `ipv<N>-subnet-pool`, and the switch section must define `private_asn`. |
| `rate_limit`| No | `False` | Enables QoS enforcement on the network device. |
| `bgpmp`| No | `True` | Enables BGP multipath. Check [Supported Network Devices](/getting-started/install-supported-network-devices/) for device support. |
| `private_asn` | No | - | Private ASN assigned by the SENSE team. |
| `vrf` | No | - | VRF name. |
| `vlan_mtu`| No | `9000` | Default VLAN MTU. |
| `allports`| No | `True` | Automatically include all ports identified on the device by Ansible. Defaults to `true`, which exposes **all** device ports. Set to `false` in production to restrict SENSE control to explicitly listed ports. See [Enable Switch Control](/customization/enable-switch-control/) for details. |
| `allvlans`| No | `False` | Automatically include all VLANs. |
| `vlan_range` | **Yes** | - | VLANs SENSE may create on this device. Supports comma-and-dash syntax such as `100-200,300`. |

---

### Ports (`MAIN.<SWITCH>.ports`)

Each port may define:

| Key | Required | Description |
| --- | --- | --- |
| `vlan_range` | No | Overrides switch-wide VLAN range. |
| `capacity` | Conditional | Required for `raw` and optional for `ansible`. When set with `ansible`, it overrides the port's detected maximum capacity. |
| `isAlias` | No | Alias of the remote port. Use it when LLDP is unavailable, for a port channel, or for a link to a remote site or network. |
| `wanlink` | No | Marks WAN-facing links. |
| `rate_limit` | No | Enables per-port rate limiting. |

<a id="final-notes"></a>

## Runtime behavior

The Frontend will not start if a required field is missing. SiteRM supplies optional defaults at runtime without writing them back to Git. The site configuration remains the source of truth; startup files only tell SiteRM which configuration to load.

<a id="example-and-other-site-configuration-files"></a>

## Site configuration examples

See the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs) for complete site examples.

## Startup configuration

The startup configuration file tells SiteRM which site configuration to pull from Git at boot time.

**Docker/Podman:** Edit `fe/conf/etc/siterm.yaml` in the cloned `siterm-startup` repository:

```yaml
GIT_URL: https://github.com/
GIT_REPO: <your-org>/rm-configs
GIT_BRANCH: master
MD5: <md5-hash-from-mapping.yaml>    # Leave empty to auto-compute md5(hostname -f)
SITENAME: T2_US_YOURSITE
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `GIT_URL` | No | `https://github.com/` | Base URL of the Git host. Prepended to `GIT_REPO` to build the clone URL. |
| `GIT_REPO` | No | `sdn-sense/rm-configs` | Path (`<org>/<repo>`) of the Git repository containing site configuration files. Do **not** include the `https://` host prefix here. That belongs in `GIT_URL`. |
| `GIT_BRANCH` | No | `master` | Branch of the Git repository to pull configuration from. |
| `MD5` | No | `md5(hostname -f)` | MD5 hash from `mapping.yaml` identifying this Frontend. If omitted, computed as `md5(hostname -f)`. |
| `SITENAME` | **Yes** | - | Must match the `sitename` value in `FE/main.yaml` and `mapping.yaml`. |

Use `GIT_BRANCH`, not `BRANCH`. The current `fe/conf/etc/siterm.yaml`, `agent/conf/etc/siterm.yaml`, and `debugger/conf/etc/siterm.yaml` templates in `siterm-startup` contain a `BRANCH:` key that SiteRM does not read. If you leave it unchanged, SiteRM uses the `GIT_BRANCH` default of `master`. Set `GIT_BRANCH` explicitly for any other branch.

### Manual file mode

If you do not want SiteRM to clone/pull the Git configuration repository, provide the Frontend files directly.

**Docker/Podman:**

```bash
./run.sh -i latest -m /path/to/main.yaml -a /path/to/auth.yaml -r /path/to/auth-re.yaml
```

`auth-re.yaml` is optional. When these flags are used, the startup script mounts the files under `/etc/siterm-config/` and SiteRM skips the Git configuration fetch.

You can also set paths in `fe/conf/etc/siterm.yaml`:

```yaml
SITENAME: T2_US_YOURSITE
MAPPING_TYPE: FE
MAIN_CONFIG_FILE: /etc/siterm-config/main.yaml
AUTH_CONFIG_FILE: /etc/siterm-config/auth.yaml
AUTH_RE_CONFIG_FILE: /etc/siterm-config/auth-re.yaml
```

**Kubernetes (Helm):** These same parameters are specified as top-level keys directly in the Helm `values.yaml` (not nested under a `siterm:` section):

```yaml
sitename: T2_US_YOURSITE
md5: <md5-hash-from-mapping.yaml>
# Usually you do not need to set these, as the defaults are correct.
#gitrepo: <your-org>/rm-configs
#gitbranch: master
#giturl: https://github.com/
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `sitename` | **Yes** | - | Must match the `sitename` value in `FE/main.yaml` and `mapping.yaml`. |
| `md5` | No | `md5(hostname -f)` | MD5 hash from `mapping.yaml` identifying this Frontend. |
| `gitrepo` | No | `sdn-sense/rm-configs` | Path (`<org>/<repo>`) of the Git repository, without the `https://` host prefix. Maps to `GIT_REPO`. |
| `gitbranch` | No | `master` | Branch of the Git repository to pull configuration from. Maps to `GIT_BRANCH`. |
| `giturl` | No | `https://github.com/` | Base URL of the Git host, prepended to `gitrepo`. Maps to `GIT_URL`. |

The `siterm-agent` and `siterm-debugger` Helm charts accept the same `sitename`, `md5`, `gitrepo`, `gitbranch`, and `giturl` values.

For manual files in Helm, enable `manualConfig` and put the file contents in the values file. Helm creates a ConfigMap and mounts the files:

```yaml
manualConfig:
  enabled: true
  main: |
    MAIN:
      general:
        sitename: T2_US_YOURSITE
  auth: |
    senseoprod:
      full_dn: "/C=US/O=Example/CN=sense-o.example.net"
      permissions: w
  auth_re: |
    {}
```

The environment file (`fe/conf/environment` for Docker, or Helm `env` values for Kubernetes) must also contain the MariaDB password:

```bash
# fe/conf/environment (Docker/Podman only)
MARIA_DB_PASSWORD=<your-secure-password>
```

Choose a strong password and keep it unchanged when redeploying the same Frontend. Existing database data is encrypted with the original password.

The password cannot be empty, equal `REPLACEME`, or contain whitespace or any of `` " ' ` \ / & $ ; | < > ( ) ``. Those characters break the container environment file and database initialization. Since SiteRM 1.6.5, the Frontend rejects an invalid password at startup and reports the reason in its readiness check.
