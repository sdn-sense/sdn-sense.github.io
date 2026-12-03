---
title: "Common Issues"
layout: single
classes: wide
permalink: "/operational/common-issues/"
author_profile: false
sidebar:
  nav: "docs"
---

<!-- markdownlint-disable MD036 -->

## Debugging SiteRM issues

Start with the Frontend Web UI and AutoGOLE dashboard. They show which service failed, its latest message, and whether the problem affects one host or the whole site.

## SiteRM Frontend

Every SiteRM Frontend serves a Web UI at the `webdomain` URL in its Git configuration. For example, see Caltech's [`FE/main.yaml`](https://github.com/sdn-sense/rm-configs/blob/master/T2_US_Caltech/FE/main.yaml#L5).

Every Frontend API call carries a JWT. The Frontend issues one through either of these authorized flows:

- Machine-to-machine (X.509 cert-challenge): agents, debuggers, and automated services sign a challenge with their host key and receive a token. The certificate DN must be whitelisted in the FE auth config in GitHub: [FE-Auth.yaml](https://github.com/sdn-sense/rm-configs/blob/master/T2_US_Caltech/FE/auth.yaml)
- User / password: human users log in and receive a token. Contact the Frontend administrator to create an account or grant the required permissions.

The Web UI shows:

![alt]({{ site.url }}{{ site.baseurl }}/images/SiteRM-FE.png "SiteRM Frontend Web UI")

- Topology: known switches, servers, enabled ports, and WAN connections.
- Frontend Configuration: runtime configuration for the Frontend and registered Agents, with controls to reload from GitHub or delete a host.
- Service States: current state of each site service.
- Models: recent topology models in MRML, Turtle, and JSON-LD.
- Deltas: changes submitted by the SENSE Orchestrator, such as creating or removing a VLAN or setting an IP address.
- Active Requests: active SENSE requests in JSON.
- Debugging Tools: on-demand ping, traceroute, ARP, ethr, FDT, and iperf3 tests.
- Change Active Start/End: start and end times for active requests during a site drain or cleanup.

The top-right status panel shows Alive, Ready, Readiness, and Liveness, with links to the Swagger documentation and Prometheus endpoint.

## AutoGOLE monitoring and Slack alerts

The SENSE team maintains an [AutoGOLE dashboard](https://autogole-grafana.nrp-nautilus.io) and sends site alerts to the [AutoGOLE Alarms Slack workspace](https://join.slack.com/t/autogolealarms/shared_invite/zt-3lh9omgrm-GXCaaHgZWX7MJC3drYNaOw).

Dashboard access requires a SENSE-O account.

![AutoGOLE monitoring dashboard]({{ site.url }}{{ site.baseurl }}/images/Autogole-mon.png "AutoGOLE monitoring view")

The entries below cover common failures. Since SiteRM 1.6.3, most service states also carry a stable numeric `exccode`; use the [error code reference](/operational/error-codes/) when the message is not listed here.

---

## Kubernetes installation issues

**Error** `INSTALLATION FAILED: create: failed to create: Request entity too large: limit is 3145728
`

**Cause**:  The Helm chart or generated Kubernetes resources exceed the API server size limit.

**Resolution:** Use `helm template` and apply the output directly.

```bash
helm template ... | kubectl apply -f -
```

or:

```bash
helm template ... > deployment.yaml
kubectl apply -f deployment.yaml
```

---

## Docker startup failure (Frontend)

```text
ERROR: Configuration file ../conf/etc/ansible-conf.yaml was not modified. SiteRM will fail to start.
```

**Cause**: The configuration file has not been modified. Even in raw switch mode, this file must be edited.

**Resolution:** Ensure correct information is added to `ansible-conf.yaml`. See:
[Switch control and Ansible configuration](/customization/enable-switch-control/#configuration-for-ansible-control)

---

## Config fetcher missing mapping file

```text
Config fetcher is still running. Check stdout/stderr.
Got 10 consecutive failures. Will not try to fetch config anymore.
Exception: Mapping file /tmp/git_config/<SITE_NAME>/mapping.yaml does not exist.
```

**Cause:** The SiteRM configuration for this site is missing from the Git configuration repository, or the configured site name does not match the directory in the repository. In Kubernetes, repeated failures usually force a container restart after the timeout. In Docker, this may require manual intervention.

**Resolution**

1. Check the Config Fetcher log:

   ```bash
   /var/log/supervisor/config_fetcher-daemon.log
   ```

2. Verify that the site directory exists in the configuration repository: [rm-configs](https://github.com/sdn-sense/rm-configs/)
3. Verify that `<SITE_NAME>/mapping.yaml` exists and is committed.
4. Verify that the configured site name matches the directory name in the repository.
5. After fixing the repository/configuration, restart the SiteRM Frontend container if it does not restart automatically.

---

## PluginException: interface not found

```text
SiteRMLibs.CustomExceptions.PluginException: Interface enp1s0np0 was not found on the system. Misconfiguration
```

**Cause:** The interface is configured in [rm-configs](https://github.com/sdn-sense/rm-configs/), but does not exist on the system.

**Resolution**

1. Verify the interface exists on the system.
2. Check for kernel updates that may have renamed the interface.
3. Update the configuration and submit a pull request to [rm-configs](https://github.com/sdn-sense/rm-configs/) if needed.

---

## Interface down

```text
Interface {interface} is not up. Check why interface is down.
```

**Cause:** The interface under SENSE control is down.

**Resolution:** Investigate and bring the interface back up.

---

## Oversubscription warning

```text
Interface {key} has no remaining reservable capacity! Oversubscribed?
```

**Cause**: The node is oversubscribed due to too many requests.

**Resolution:**  This is a warning. No new path requests can be provisioned until capacity is freed. Inform SENSE team about this.

---

## VLAN range not defined

```text
Interface {key} has no VLAN range list defined!
```

**Cause**: The interface does not have a VLAN range configured.

**Resolution:** Define the VLAN range in the [rm-configs](https://github.com/sdn-sense/rm-configs/) file.

---

## No remaining VLANs

### Error message

```text
No remaining VLANs in VLAN range list for interface {key}. All used?
```

**Cause:** All VLANs in the range are currently allocated.

**Resolution:** This is a warning. No new requests will be accepted.

---

## VLAN manually configured

```text
VLAN {vlan} is configured manually on {host}. It does not originate from a delta.
```

**Cause:** A VLAN allocated from the SENSE range was configured manually.

 **Resolution**

- Host: delete manually configured VLANs:

  ```bash
  ip link delete vlan.XXXX
  ```

- Switch: remove the VLAN from the device configuration.

Check the logs to see why deletion failed:

- Host: `/var/log/siterm-agent/Ruler/api.log`
- Switch: `/var/log/siterm-site-fe/{LookUpService,ProvisioningService}/api.log`

---

## BGP monitoring data stale

```text
BGP monitoring for {host} did not update in the last {N} minutes. Skipping.
```

**Cause:** The Prometheus exporter (`SNMPMonitoring`) only trusts a `bgpmon` row for up to `BGP_MONITORING_DOWN_TIMEOUT` (70 minutes). `BGPMonitoring` itself runs on an hourly cycle (or sooner, on an active BGP delta change), so seeing this once in a while as the two cycles drift apart is normal, not an error.

**Resolution:** If this persists well past 70 minutes for a host with an active BGP delta, check the `BGPMonitoring` service logs for that site. It likely stopped updating that host's `bgpmon` row (an Ansible failure, or the host dropping out of scope).

---
