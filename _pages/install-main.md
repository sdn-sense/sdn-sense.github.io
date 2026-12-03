---
title: "SiteRM quick installation"
layout: single
classes: wide
permalink: "/install-quick-start/"
author_profile: false
sidebar:
  nav: "docs"
---

Before you deploy SiteRM, contact the SENSE team at **sense-info@es.net** to review orchestration, policy, and security requirements.

A SiteRM deployment consists of three services:

## Frontend

The **SiteRM Frontend** is the site's control and coordination endpoint. It:

- Communicates with SENSE Orchestrators
- Accepts and validates requested deltas (state changes)
- Prepares the site resource model
- Coordinates LAN-level switch control and BGP control
- Aggregates configuration and state from all DTNs and Agents

**At least one Frontend is required per administrative domain.**

---

## Agent

The **SiteRM Agent** runs on each DTN or host that SiteRM monitors or controls. It:

- Collects DTN and host information
- Creates and manages VLAN interfaces
- Applies QoS and traffic-control policies
- Reports telemetry and state to the Frontend

---

## Debugger

The **SiteRM Debugger** runs active diagnostics, usually alongside the Agent on each DTN or host. It supports:

- iPerf tests
- FDT tests
- Ping probes
- Traceroute probes

## Configuration files

- Most sites keep Frontend and Agent configuration in the central [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs/). You can use your own repository if needed.
- Each service pulls the latest configuration from the remote repository once per hour by default.
- Services apply changed configuration automatically.

Notes:

- Frontend and Agent use separate configuration files.
- Debugger can reuse its Agent's configuration file.

---

## Firewall Requirements

### Frontend Firewall Requirements

The Frontend needs outbound access to the following services. You may restrict access to these hosts.

- **Production Orchestrator**
  - `sense-o.es.net` (ports 8080, 8443)
- **Development Orchestrator**
  - `sense-o-dev.es.net` (ports 8080, 8443)
  - `sense-o-pilot.es.net` (ports 8080, 8443)
- **SENSE Monitoring and Alarming**
  - `k8s-igrok-0[1–6].calit2.optiputer.net`
  - IP range: `67.58.51.132–67.58.51.137`
  - Ports: 8080, 8443, 9100

### Agent Firewall Requirements

- Every Agent must be able to reach the Frontend on port **443** (HTTPS).

## Installation Methods

You can install SiteRM with:

- Kubernetes (via Helm)
- Docker

Each site's hardware and topology differ. Use the component guides for configuration, installation, examples, and operational details:

- [Prepare the configuration](/customization/configuration-layout/)
- [Install the Frontend](/main-install/frontend/)
- [Install the Agent](/main-install/agent/)
- [Install the Debugger](/main-install/debugger/)
- [Install Node Exporter](/main-install/node-exporter/)
- Tune the hosts and switches for your site.

For a complete worked example (IPv6 allocation, router configuration, DNS, certificates, storage redirector and SiteRM configuration for 8 storage servers), see [Example: L3 Deployment](/getting-started/l3-deployment-example/).


## Quick installation notes for new sites

### Configuration preparation

- Fork [sdn-sense/rm-configs](https://github.com/sdn-sense/rm-configs/fork) into your GitHub account.
- Clone the fork:

```bash
GIT_USERNAME=<REPLACE_ME_TO_GIT_USERNAME>
git clone https://github.com/${GIT_USERNAME}/rm-configs
```

- Create a site directory. Copy an existing site such as `T2_US_Nebraska`, or create the directory structure yourself:

```bash
SITENAME="T3_US_ExampleSite" # Replace sitename to T<1|2|3>_<COUNTRY_CODE>_<SITENAME>
cd rm-configs
# Option A: copy from an existing site as a template
cp -R T2_US_Nebraska $SITENAME
# Option B: create from scratch
mkdir -p $SITENAME/FE
```

The minimum layout under `$SITENAME/` is:
```
mapping.yaml        # MD5 → config directory mapping
FE/main.yaml        # Frontend configuration
FE/auth.yaml        # Authorized X.509 DNs
Agent01/main.yaml   # Agent configuration (one per DTN host)
```

- Choose where to run the Frontend. It can share a node with an Agent or run on a dedicated node, VM, or Kubernetes workload. The remaining steps use `sense-site.sdn-sense.dev` as the Frontend FQDN.

```bash
SENSE_FQDN="sense-site.sdn-sense.dev"
```

- Edit `mapping.yaml` in the new site directory. Set the Frontend `md5` to the MD5 hash of its FQDN. The repository includes `md5-gen.py`:

```bash
# From inside the rm-configs checkout:
python3 md5-gen.py "${SENSE_FQDN}"
# Example output:
# INPUT: sense-site.sdn-sense.dev MD5: a1b2c3d4e5f6...
```

- Copy the hexadecimal string after `MD5:` into the `md5` value in `mapping.yaml`.
- Set `maintainer` to an administrator's name or email address.

- Edit `FE/main.yaml` in the new site directory:
  - Replace every `T0_XX_REPLACEME` with the site name used for the directory.
  - Replace `REPLACE_ME_WEB_DOMAIN` with the Frontend URL, such as `"https://sense-site.sdn-sense.dev:443"`.
  - Replace `REPLACE_ME_DOMAIN_NAME` with the site's top-level domain, such as `sdn-sense.dev`.
  - Set `latitude` and `longitude` for the site.

- Obtain a host certificate from a Certificate Authority (CA) trusted by the [OSG CA Distribution](https://osg-htc.org/security/CaDistribution/). Options include:
  - InCommon IGTF: follow the [OSG certificate instructions](https://osg-htc.org/docs/security/host-certs/incommon/).
  - Let's Encrypt: follow the [Let's Encrypt instructions](https://letsencrypt.org/getting-started/).
  - Another trusted CA: follow that CA's issuance procedure.

- After receiving the certificate, print its issuer and subject in the required format:

```bash
CERT_PATH=/etc/grid-security/hostcert.pem
openssl x509 -in ${CERT_PATH} -noout -issuer -subject -nameopt compat
#issuer=/C=US/O=Let's Encrypt/CN=R13
#subject=/CN=sense-site.sdn-sense.dev
```

- Add an entry to the site's `FE/auth.yaml` using the `openssl` output:

```yaml
siterm_frontend:
  # full_dn: "<value_of_openssl_issuer><value_of_opennsl_subject>"
  full_dn: "/C=US/O=Let's Encrypt/CN=R13/CN=sense-site.sdn-sense.dev"
  permissions: w
```

`allowed_ips` can be added when access should be limited to specific client networks. If `allowed_ips` is not specified, the credential can authenticate from any client IP.

- Push the configuration changes to GitHub. The Frontend is now ready to install.

### SiteRM Frontend Installation

Continue with the [Frontend installation guide](/main-install/frontend/) for Docker, Podman, or Kubernetes setup and post-installation checks.
