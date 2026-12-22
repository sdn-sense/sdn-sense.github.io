---
title: "SiteRM Operations"
layout: single
classes: wide
permalink: "/operational/siterm-operations/"
author_profile: false
sidebar:
  nav: "docs"
---

## Operations information

Open the SiteRM Frontend at `https://<frontend-host>:<port>`, using the URL configured as `general.webdomain`.

The Web UI lets operators:

* View topology
* Inspect Frontend and Agent configuration
* Reload Frontend or Agent configuration
* Remove a host from the Frontend
* Check Frontend and Agent service states
* Inspect recent models and deltas
* Manage site-wide **QoS Stop** windows and admin-controlled **Host QoS** policies (see [Admin-controlled host QoS](/operational/quality-of-service/#admin-controlled-host-qos))
* Run diagnostics such as rapid ping, `tcpdump`, ARP table lookup, and iperf

AutoGOLE monitors every SiteRM with Prometheus and Grafana. The [AutoGOLE dashboard](https://autogole-grafana.nrp-nautilus.io) requires GitHub or SENSE authentication; contact the SENSE team to add your GitHub username. Each site dashboard begins with its [topology diagram](/operational/topology-view/).

Grafana sends failure and recovery alerts to the [AutoGOLE Alarms Slack workspace](https://autogolealarms.slack.com). Join at least the channel for your domain. The free Slack plan retains messages for 90 days.

The workspace has:

* One channel for each SiteRM domain
* One channel for each NSI domain
* `all_nsi_endpoints`
* `all_siterm_endpoints`

## Configuration reload

SiteRM checks for configuration changes every hour. To apply a change sooner, open **Frontend Configuration** in the Web UI and reload the Frontend or Agent.

## Delete host from SiteRM Frontend

To remove a host record without changing the network, open **Frontend Configuration** in the Web UI and delete the host.

## Frontend CLI Commands

Run all commands in this section inside the Frontend container.

## Command siterm-fe-helper

`siterm-fe-helper` is an interactive tool for inspecting and managing SiteRM resources.

```bash
siterm-fe-helper
--------------------------------------------------
Available commands:
--------------------------------------------------
print-help        : Print all available commands
print-active      : Print all active resources in SiteRM.
print-hosts       : Print all hosts information in Frontend
change-delta      : Change Delta State
cancel-resource   : Cancel resource in SiteRM.
cancel-all        : Cancel all active resources in SiteRM.
exit              : Exit helper script.
--------------------------------------------------
Which command you want to execute?
```

* **`print-help`** displays all helper commands.
* **`print-active`** lists active SiteRM resources.
* **`print-hosts`** shows hosts known to the Frontend.
* **`change-delta`** changes the internal delta state to force a reapply.
* **`cancel-resource`** cancels one active resource.
* **`cancel-all`** cancels every active resource.
* **`exit`** closes the helper.

## Command siterm-ansible-runner

`siterm-ansible-runner` runs Ansible manually. It can print ports, dump the rendered configuration, show switch cleanup commands, apply those cleanup commands, or enable full debug output.

```bash
siterm-ansible-runner -h
usage: siterm-ansible-runner [-h] [--printports] [--dumpconfig] [--cleanswitch {exceptactive,onlyactive,all}] [--autoapply] [--fulldebug]

SENSE Ansible test runner

optional arguments:
  -h, --help            show this help message and exit
  --printports          Run ansible and print ports for rm-configs.
  --dumpconfig          Run ansible and dump configuration received from ansible.
  --cleanswitch {exceptactive,onlyactive,all}
                        Run ansible to clean switch with specified option: 'exceptactive', 'onlyactive', or 'all'.It will not execute on the device, just print the
                        commands. Default is None.IMPORTANT:While exceptactive is safe to run, onlyactive and all are dangerous and execute only if you know what you are
                        doing.exceptactive - clean all vlans except active ones/provisioned by SENSE.onlyactive - clean all vlans provisioned by SENSE.all - clean all
                        vlans.
  --autoapply           auto apply the configuration to the switch. Only for 'cleanswitch' option.
  --fulldebug           Run ansible with full debug output.
```

---

## Frontend and Agent CLI commands

Run these commands inside the relevant Frontend or Agent container.

## Liveness check `siterm-liveness`

`siterm-liveness` runs the probe Kubernetes uses to decide whether to restart the container. Disabling the check prevents a failed liveness test from triggering a restart.

```bash
siterm-liveness [OPTIONS]
-h, --help       Show help message and exit
--enable         Enable the liveness check
--disable        Disable the liveness check
--ignorelock     Ignore the liveness lock file and run all checks
                 (useful for debugging failing services)
```

## Readiness check `siterm-readiness`

`siterm-readiness` runs the probe Kubernetes uses to decide whether the service can receive traffic. Readiness failures do not restart the container.

```bash
siterm-readiness [OPTIONS]
-h, --help       Show help message and exit
--enable         Enable the readiness check
--disable        Disable the readiness check
--ignorelock     Ignore the readiness lock file and run all checks
                 (useful for debugging failing service)
```

## Log Archiver for Developers `siterm-log-archiver`

`siterm-log-archiver` creates a compressed archive of SiteRM logs for support.

```bash
siterm-log-archiver
```

The script checks for log directories in the following order and archives all of them:

1. `/var/log/siterm-agent/`
2. `/var/log/siterm-site-fe/`
3. `/var/log/httpd/`

It writes the resulting archive to `/tmp/log-YYMMDD.tar.gz`.

## Network devices debugging

To inspect the actions SiteRM performs on network devices:

1. Enter the Frontend Docker container or Kubernetes pod and run `cd /opt/siterm/config/ansible/sense`.
2. Run `python3 test-runner.py`. Full debug output is verbose.

## In case of issue with a Service

* Read `/var/log/siterm-site-fe/<Service>/api.log` or `/var/log/siterm-site-agent/<Service>/api.log`.
* If the cause is still unclear, [open a SiteRM issue](https://github.com/sdn-sense/siterm).
* Support may ask for a full log archive. Run `siterm-log-archiver` on the affected host and send the tarball privately. Never upload the archive to GitHub.

## Host cleaner

Run `siterm-agent-cleaner` inside the Frontend Docker container or Kubernetes pod to print the commands that would remove SENSE configuration from the host. The cleaner prints commands; it does not execute them.

## Monitoring inside AutoGOLE

The [AutoGOLE dashboard](https://autogole-grafana.nrp-nautilus.io) shows Prometheus data and Grafana alerts for every registered SiteRM. Contact the SENSE team after adding a Frontend or Agent so it can be registered. An administrator with access to the [AutoGOLE monitoring repository](https://github.com/sdn-sense/autogole-monitoring) can force an endpoint resync and publish the updated Prometheus configuration.

![AutoGOLE monitoring dashboard]({{ site.url }}{{ site.baseurl }}/images/Autogole-mon.png "AutoGOLE monitoring view")

<a id="custom-monitorings"></a>

### Custom monitoring

Contact the SENSE team to add a custom monitor. Existing integrations include:

* **NSI SNMPMonitor** monitors NSI domains through the ESnet Stardust wrapper, Internet2 OESS wrapper, and CENIC SNMP. It can be extended to other providers.
* **XRootD Node Exporter** monitors XRootD in pods. Add Node Exporter to the XRootD pod and update the monitoring configuration.

Custom monitors are configured in [`default-prometheus-config.yml`](https://github.com/sdn-sense/autogole-monitoring/blob/main/scripts/default-prometheus-config.yml).
