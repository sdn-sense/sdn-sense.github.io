---
title: "Real-time monitoring (RTMon)"
summary: "How RTMon watches a SENSE-provisioned circuit across every domain it crosses and builds a Grafana dashboard for it."
description: "SENSE RTMon: real-time monitoring of multi-domain network services provisioned by SENSE-O, using Prometheus exporters, SiteRM, and Grafana."
layout: single
classes: wide
permalink: "/rtmon/"
author_profile: false
sidebar:
  nav: "docs"
---

RTMon watches each network service that SENSE-O provisions and builds one Grafana dashboard for it, covering every domain the path crosses. It does not replace routine infrastructure monitoring; it focuses on a single active service instance for the duration of that instance.

The live dashboards are hosted at [autogole-grafana.nrp-nautilus.io](https://autogole-grafana.nrp-nautilus.io). The source code is at [github.com/esnet/sense-rtmon](https://github.com/esnet/sense-rtmon).

## How it works

RTMon polls SENSE-O for service instances assigned to it. For each instance that is in a ready state (`CREATE - READY`, `REINSTATE - READY`, or `MODIFY - READY`), RTMon fetches the instance manifest from SENSE-O. The manifest describes the full path: every domain, switch port, host, MAC address, and IPv4/IPv6 address on it.

From that manifest, RTMon builds a Grafana dashboard using per-instance templates. Panels are assembled from three sources:

- **Per-site Prometheus exporters** — Node Exporters on the endpoint hosts, and SNMPMon exporters on the switches along the path.
- **SiteRM frontends** — RTMon queries the SiteRM frontend at each site on the path for per-flow metrics and to submit diagnostic actions such as ping and traceroute.
- **Domain-specific exporters (NSI-Mon)** — For WAN domains that run their own monitoring backends, RTMon uses a custom exporter layer (NSI-Mon) to collect per-port in/out statistics and learned MAC addresses in a normalized format.

| Domain | Monitoring backend | What is collected |
|---|---|---|
| ESnet | Stardust (Elasticsearch) | Per-port in/out bit rates, learned MAC addresses |
| Internet2 | GlobalNOC TSDS | Per-port in/out bit rates |
| CENIC | SNMP | Per-port in/out bit rates |

RTMon does not measure anything of its own. It locates what each domain already publishes and assembles it against the path described in the manifest.

Once a dashboard is built and uploaded to Grafana, RTMon checks every 30 seconds: it resubmits ping requests via the SiteRM API when a previous action has finished or expired, and it checks that any domain-specific exporter actions are still active. When an instance leaves the ready states or is cancelled, RTMon removes the dashboard and clears all submitted actions.

## Monitoring stack

The central Prometheus database and Grafana instance run inside the [National Research Platform (NRP)](https://nationalresearchplatform.org/nautilus/) Kubernetes cluster. Prometheus scrapes all SiteRM monitoring endpoints and Node Exporters discovered from the SENSE site configurations, as well as the NSI-Mon exporters for WAN domains.

| Component | Role |
|---|---|
| Prometheus | Scrapes and stores time-series metrics from all site and WAN exporters |
| Grafana | Hosts the per-instance dashboards; authentication via username/password or GitHub (AutomatedGOLE team) |
| Node Exporter | Runs on endpoint hosts; exposes CPU, memory, and NIC metrics on port 9100 |
| Blackbox Exporter | Performs ICMP ping probes between endpoints |
| NSI-Mon | Custom exporter layer; queries each WAN domain backend and exposes normalized metrics for Prometheus to scrape |

## Per-instance monitoring options

Monitoring is enabled per service instance through the SENSE-O portal. The following options are available on each instance and can also be set in a service profile so that every instance created from that profile carries the same choices.

| Option | Effect |
|---|---|
| Ping Test from Hosts | Pings between the endpoint hosts of the path, repeated every 5 minutes for as long as it stays enabled |
| Traceroute from Hosts | Traceroute between the endpoint hosts, repeated every 5 minutes for as long as it stays enabled |
| Ping Test from Network | Pings from the network endpoints; runs once for 5 minutes; disable and re-enable to run again |
| Traceroute from Network | Traceroute from the network endpoints; runs once; disable and re-enable to run again |
| Performance Test | A throughput test between two endpoints using iperf3, FDT, or Ethr; streams default to 4 (capped at 16); runtime defaults to 600 s (capped at 1800 s); can run in both directions simultaneously |
| Dashboard Retention | How many days to keep the dashboard after the instance is cancelled; `0` removes it with the instance; a request above the deployment ceiling is reduced to it |
| Show All Learned MACs | Adds a table of every MAC address the devices on the path have learned, not only those belonging to this instance |

## What the dashboard shows

Each dashboard is organized into rows. A row is omitted when the path has nothing to put in it — a path with no BGP has no BGP row, and a site that exports no QoS reservation for the VLAN contributes no QoS panel.

| Row | Contents |
|---|---|
| Topology | A Mermaid diagram of the full path: every domain, switch, and host, with VLANs and peer connections |
| Host Throughput | Per-NIC in/out bit rates from Node Exporters on the endpoint hosts |
| Host Latency | Ping round-trip time between endpoint hosts, from Blackbox Exporter probes |
| Switch / WAN Port Stats | Per-port in/out bit rates from SNMPMon (site switches) and NSI-Mon (WAN domains) |
| L2 Debugging | Learned MAC address tables for the devices on the path |
| Debug Action Results | Output of submitted ping, traceroute, and performance test actions |
| Debug Info (SENSE-O Output) | The manifest and instance as returned by the orchestrator; present only in Debug Mode |
| Graph Generation Warnings | Every panel that was left out of this dashboard, and why |

A panel with no monitoring behind it is not drawn. Whatever is left out is recorded in the **Graph Generation Warnings** row with the reason and the device or site it concerns. That row is the first place to look when an expected panel is missing.

If a site's exporter cannot be reached at all, nothing is hidden: "this device reports no such metric" and "nobody could ask" are treated as different answers.

## Dashboard lifecycle

- The dashboard appears shortly after monitoring is enabled on the instance.
- It is regenerated in place as RTMon's dashboard templates are updated, so new panels reach existing dashboards automatically without losing history.
- When the instance is cancelled, the dashboard is removed unless a retention period was set before cancellation. Retention must be configured before the instance is cancelled; it cannot be applied after.

## Troubleshooting

| Symptom | What to check |
|---|---|
| A panel or a whole row you expected is missing | Look at the **Graph Generation Warnings** row; it names what was left out and why. A site not exporting the metric is the common cause. |
| A test option is labelled `(temporarily off)` | The deployment is holding SiteRM tests off. Enabling the option has no effect until the operator turns them back on. |
| A test was enabled but **Debug Action Results** is empty | No run has returned yet. Network tests run once; host tests repeat every 5 minutes, so the first result is not immediate. |
| The dashboard disappeared when the instance was cancelled | No retention was requested. Retention must be set before cancellation. |
| Monitoring was enabled but no dashboard was ever created | An orchestrator-side or deployment-side mismatch. Check that the RTMon addon is correctly configured for the SENSE-O deployment. |

