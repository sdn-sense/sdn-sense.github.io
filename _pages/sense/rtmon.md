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
| Internet2 | SNMP (via NSI-Mon) | Per-port in/out bit rates |
| CENIC | SNMP (via NSI-Mon) | Per-port in/out bit rates |

RTMon does not measure anything of its own. It locates what each domain already publishes and assembles it against the path described in the manifest.

Once a dashboard is built and uploaded to Grafana, RTMon runs a check loop every 30 seconds: it resubmits diagnostic actions via the SiteRM API once a previous run has finished or expired, and it checks that any domain-specific exporter actions are still active. When an instance leaves the ready states or is cancelled, RTMon removes the dashboard and clears all submitted actions.

## Monitoring stack

The central Prometheus database and Grafana instance run inside the [National Research Platform (NRP)](https://nationalresearchplatform.org/nautilus/) Kubernetes cluster. Prometheus scrapes all SiteRM monitoring endpoints and Node Exporters discovered from the SENSE site configurations, as well as the NSI-Mon exporters for WAN domains.

| Component | Role |
|---|---|
| Prometheus | Scrapes and stores time-series metrics from all site and WAN exporters |
| Grafana | Hosts the per-instance dashboards |
| Node Exporter | Runs on endpoint hosts; exposes NIC metrics scraped by Prometheus |
| NSI-Mon | Custom exporter layer; queries each WAN domain backend and exposes normalized metrics for Prometheus to scrape |

## Per-instance monitoring options

Monitoring is enabled per service instance through the SENSE-O portal under the **ADDONS → RTMON** tab on the instance detail page. The addon is only available once the instance reaches a stable configuration state.

[![SENSE-O instance detail page showing the ADDONS tab with the Real Time Mon enable toggle](/assets/images/rtmon/RTMon_control_SENSE-O.png)](/assets/images/rtmon/RTMon_control_SENSE-O.png)

The following options are available on each instance. They can also be set in a service profile so that every instance created from that profile carries the same defaults.

| Option | Effect |
|---|---|
| Ping Test from Hosts | Pings between the endpoint hosts of the path; repeated each cycle once the previous run completes, for as long as it stays enabled |
| Traceroute from Hosts | Traceroute between the endpoint hosts; repeated each cycle once the previous run completes, for as long as it stays enabled |
| Ping Test from Network | Pings from the network endpoints; runs once; disable and re-enable to run again |
| Traceroute from Network | Traceroute from the network endpoints; runs once; disable and re-enable to run again |
| Dashboard Retention | How many days to keep the dashboard after the instance is cancelled; `0` removes it with the instance; a request above the deployment ceiling is reduced to it |
| Show All MACs | Adds a table of every MAC address the devices on the path have learned, not only those belonging to this instance |
| Debug Mode | Shows all panels even when no data exists in Prometheus (blank graphs instead of hidden rows), and adds a collapsed row containing the full SENSE-O instance manifest and instance record |
| Performance Test | A throughput test between two endpoints; tool choices are IPerf3, FDT, or Ethr; streams default to 4, max 16; runtime defaults to 600 s; optionally bidirectional |

[![SENSE-O monitoring options panel showing all available toggles including ping, traceroute, retention, Show All MACs, Debug Mode, and Performance Test with tool selection](/assets/images/rtmon/Diagnostic_Actions_SENSE-O.png)](/assets/images/rtmon/Diagnostic_Actions_SENSE-O.png)

## What the dashboard shows

Each dashboard is organized into collapsible rows. A row is omitted entirely when there is no data to put in it — RTMon checks Prometheus before building each panel, and anything with no data behind it is recorded in the **Graph Generation Warnings** row at the bottom instead of drawing a blank graph.

### End-to-End Flow Topology (Mermaid diagram)

A left-to-right path diagram of the full service: every domain, switch, host, VLAN, peer link, and IP address from the manifest. Switches that have not learned the expected MAC address on the VLAN are highlighted in red so the broken hop is visible at a glance.

[![End-to-End Flow Monitoring panel showing a Mermaid path diagram across four sites](/assets/images/rtmon/End-to-End-Flow-Monitoring.png)](/assets/images/rtmon/End-to-End-Flow-Monitoring.png)

### End-to-End Flow Topology (Interactive)

A second, interactive version of the same path, rendered as an embedded HTML topology viewer. Collapsed by default; expand it to pan and zoom the diagram.

[![Interactive topology panel showing the same path as a zoomable node graph](/assets/images/rtmon/End-to-End-Flow-Topology.png)](/assets/images/rtmon/End-to-End-Flow-Topology.png)

### Host Flow Summary (one row per endpoint host)

Per-NIC in/out bit rates from the Node Exporter on each endpoint host, filtered to the interface on the path.

<!-- TODO: add screenshot of a healthy Host Flow Summary row (in/out bit rate time-series for one host NIC) -->

### Switch Flow Summary (one row per switch)

Per-port in/out bit rates, discards, and errors for every switch on the path. Each switch row also contains:
- a **QoS reservation panel** (when the switch reports a reservation for the VLAN via SNMPMon), and
- a **BGP session state timeline** (when the SiteRM FE exporter publishes BGP data for that switch).

ESnet switches use Stardust rather than SNMPMon for their flow data.

**A switch row is omitted when Prometheus has no `interface_statistics` or `interfaces_rx_packets` entries for that switch.** This is not a dashboard bug — it means the switch's SNMPMon exporter is not publishing data to the central Prometheus. The BGP row is still shown even when the flow row is omitted, because BGP state comes from the SiteRM FE exporter, not from SNMP.

[![Switch Flow Summary panel showing per-port in/out bit rates, discards, and errors](/assets/images/rtmon/Switch-Flow-Summary.png)](/assets/images/rtmon/Switch-Flow-Summary.png)

### L2 Debugging

MAC address table lookups for every switch and host on the path: which MACs each switch has learned on the VLAN, and whether each host's ARP table shows the far end. A text panel at the top of this row lists every endpoint and the MAC address being searched for; endpoints with no MAC in the manifest are flagged there.

[![L2 Debugging row showing MAC address state timelines for each switch on the path](/assets/images/rtmon/L2_Debugging.png)](/assets/images/rtmon/L2_Debugging.png)

<!-- TODO: add screenshot of L2 Debugging row in a failure state (one or more state-timeline bars all-red, showing a MAC not learned on the VLAN) -->

### SiteRM Service Warnings

Complaints reported by the LookUpService or ValidatorService at each SiteRM on the path. Shown when the SiteRM HTTP API is reachable and the results datasource is configured in Grafana.

[![SiteRM Service Warnings panel showing validator warnings for each site](/assets/images/rtmon/SiteRM-Service-Warnings.png)](/assets/images/rtmon/SiteRM-Service-Warnings.png)

### Debug Action Results

One Grafana table per enabled action (Ping from Hosts, Ping from Network, Traceroute from Hosts, Traceroute from Network, and one for the selected performance tool if enabled). Each table has the following columns:

| Column | Contents |
|---|---|
| site | The SiteRM site the action ran on |
| host | The host the action ran on |
| action | The specific action type submitted (e.g. `ping`, `traceroute`) |
| state | Current state of the run: `new`, `active`, `finished`, `failed`, or `cancelled` |
| exit | Exit code of the command (0 = success) |
| updated | Timestamp of the last update from the site frontend |
| truncated | `true` if the output exceeded 200 lines and was trimmed |
| output | The raw command output — ping statistics, hop-by-hop traceroute, or iperf3/FDT/ethr results |

Rows are sorted newest first. RTMon caches the last result from each site, so the table keeps showing the previous run while a site is temporarily unreachable.

If this row is absent entirely, check **Graph Generation Warnings** — it records if the RTMon Results datasource is missing from Grafana, which prevents all result panels from being built.

<!-- TODO: add screenshot of Debug Action Results panel showing ping or traceroute output from a completed SiteRM action -->

### Debug Info (SENSE-O Output)

The full instance manifest and instance record from SENSE-O, as formatted text. Only present when **Debug Mode** is enabled on the task.

### Graph Generation Warnings

Every panel that was left out of the dashboard, and why. Expanded automatically when there is at least one warning; collapsed when the dashboard is clean. **This is the first place to look when an expected panel is missing.**

[![Graph Generation Warnings row listing omitted panels and the reason each was dropped](/assets/images/rtmon/Graph-Generation-Warnings.png)](/assets/images/rtmon/Graph-Generation-Warnings.png)

## Dashboard lifecycle

- The dashboard appears shortly after monitoring is enabled on the instance.
- It is regenerated in place as RTMon's dashboard templates are updated, so new panels reach existing dashboards automatically without losing history.
- When the instance is cancelled, the dashboard is removed unless a retention period was set before cancellation. Retention must be configured before the instance is cancelled; it cannot be applied after.

## Troubleshooting

### A switch's Flow Summary row is missing

The most common issue on multi-domain paths. RTMon checks Prometheus for `interface_statistics` and `interfaces_rx_packets` before building each switch row. If Prometheus returns zero time-series for both metrics, the flow row is dropped and the reason is recorded in **Graph Generation Warnings**. For example:

```
⚠ No SNMP data in Prometheus for switch T2_US_UCSD:edgecore_s0.
  Its flow and L2 debugging panels are not shown.
⚠ No SNMP data in Prometheus for switch T2_US_SDSC_OASIS:oasis.
  Its flow and L2 debugging panels are not shown.
```

**What this means:** The switch's SNMPMon exporter is either not running, not reachable from the central Prometheus scraper, or reporting under a different site name or hostname label than what the SENSE manifest contains.

**What to check:**
1. Open **Graph Generation Warnings** at the bottom of the dashboard — it names exactly which switch and what data is missing.
2. Open the site's switch monitoring dashboard (linked at the top of the RTMon dashboard). If the switch appears there but its interface counters are flat or absent, the SNMPMon exporter is running but not collecting SNMP from the switch.
3. If the switch does not appear in the site monitoring dashboard at all, the SNMPMon exporter is not scraping it. Verify that the switch hostname and site name in the SENSE manifest match the `sitename` and `hostname` labels that SNMPMon exports to Prometheus.
4. BGP session state and L2 MAC table data come from the SiteRM FE exporter, not from SNMPMon. If those panels are also absent, the SiteRM FE exporter at that site may also be down — see [A whole site's panels are all missing](#a-whole-sites-panels-flow-l2-bgp-are-all-missing) below.

> **Note:** A Prometheus outage (timeout or unreachable) is treated as "could not determine" rather than "no data", so panels are **left in place** rather than hidden when Prometheus itself cannot be reached.

### A switch's BGP or QoS panel is missing but its flow row is present

BGP session state and QoS reservation data are checked independently of interface statistics. Missing panels are recorded separately in **Graph Generation Warnings**:

```
⚠ No BGP session data in Prometheus for switch NRM_CENIC_LA:aristaeos_s0.
  Its BGP panel is not shown.
⚠ No QoS reservation data in Prometheus for switch NRM_CENIC_LA:aristaeos_s0.
  Its QoS panel is not shown.
```

- **BGP panel missing:** `bgp_session_state` is exported by the SiteRM FE, not by SNMPMon. A switch can have SNMP counters without BGP data if the SiteRM FE does not expose BGP metrics for it, or if no BGP sessions are configured on the switch in SiteRM.
- **QoS panel missing:** `qos_status` is exported by SNMPMon only when the switch has a SENSE reservation active on the VLAN. No reservation means no panel, which is normal and not a fault.

### A whole site's panels (flow, L2, BGP) are all missing

When all three metric types are absent for the same switch, the warnings pile up together:

```
⚠ No SNMP data in Prometheus for switch T2_US_SDSC_OASIS:oasis.
  Its flow and L2 debugging panels are not shown.
⚠ No BGP session data in Prometheus for switch T2_US_SDSC_OASIS:oasis.
  Its BGP panel is not shown.
```

This pattern — SNMP data and BGP data both absent — suggests the site's monitoring stack (both SNMPMon and SiteRM FE) is not reachable from the central Prometheus, or the site name in the manifest does not match the labels in Prometheus. Check the **Site Monitoring** link at the top of the RTMon dashboard for that site — if that dashboard is also empty, the issue is with the site's exporters rather than with RTMon.

### A test option is labelled `(temporarily off)`

The deployment is holding SiteRM tests off. Enabling the option has no effect until the operator turns them back on.

### A test was enabled but Debug Action Results is empty

No run has returned yet. Network tests (Ping from Network, Traceroute from Network) run once; host tests (Ping from Hosts, Traceroute from Hosts) repeat each cycle once the previous run finishes. The first result is not immediate — allow a few minutes. If the panel is still empty after 10 minutes, check the **SiteRM Service Warnings** panel to see whether a site is reporting errors that would prevent the action from running.

### The dashboard disappeared when the instance was cancelled

No retention was requested. Retention must be set before cancellation; it cannot be applied retroactively.

### Monitoring was enabled but no dashboard was ever created

An orchestrator-side or deployment-side mismatch. Check that the RTMon addon is correctly configured for the SENSE-O deployment, and that the instance is in a `READY` state rather than a transitional one. RTMon only builds dashboards for instances in `CREATE - READY`, `REINSTATE - READY`, or `MODIFY - READY`.

### A switch appears highlighted in red in the topology diagram

RTMon checks whether each switch has learned the MAC addresses of the other path endpoints on the VLAN. If Prometheus returns zero entries for a MAC on a VLAN where the switch does export a MAC table, the switch port is outlined in red and a warning is recorded:

```
⚠ Switch T2_US_SDSC:edgecore_s0 has not learned the MAC b8:59:9f:a9:d1:00 of T2_US_SDSC sn3700_s0 on VLAN 1466. It is marked in red in the flow diagram.
```

[![End-to-End Flow Topology diagram with NRM_CENIC_LA:aristaeos_s0 and T2_US_SDSC:edgecore_s0 ports outlined in red, indicating those switches have not learned the far-end MAC on VLAN 1466](/assets/images/rtmon/Red-switch-in-the-topology-diagram.png)](/assets/images/rtmon/Red-switch-in-the-topology-diagram.png)

In the example above, `NRM_CENIC_LA:aristaeos_s0` (Port-Channel501, Port-Channel502) and `T2_US_SDSC:edgecore_s0` (PortChannel500, PortChannel502) are both red on VLAN 1466. The other nodes on the same path (`T2_US_SDSC_OASIS:oasis`, `T2_US_SDSC:sn3700_s0`) are not red, which narrows the fault to those two switches specifically.

Expand the **L2 Debugging** row to see the full MAC address state timeline for each of the red switches and find out when the MAC was last seen on the VLAN.

### The L2 Debugging row shows "no MAC in manifest" for some endpoints

The MAC address summary table at the top of the L2 Debugging row lists every endpoint on the path and the MAC address RTMon searched for. As the dashboard itself notes: *"An endpoint with no MAC in the manifest is not searched for below."*

[![MAC addresses searched for below panel, showing a mix of endpoints with known MACs and several flagged as "no MAC in manifest"](/assets/images/rtmon/MAC_addresses_searched.png)](/assets/images/rtmon/MAC_addresses_searched.png)

This is not always a fault. Some switch ports on the path (transit hops, WAN uplinks) may legitimately carry no host MAC in the manifest — they are path segments, not endpoints that ARP. However, if a port that should have a MAC (such as a host-facing port or a directly connected DTN interface) shows `no MAC in manifest`, it means SiteRM has not reported that MAC back into the SENSE-O manifest for that port yet. Check the SiteRM frontend at that site to see whether MAC learning has been recorded for the port.

### A host's Flow Summary row is missing

The same availability check that gates switch rows also applies to hosts. RTMon queries Prometheus for Node Exporter metrics before building each host row. If no data is found, the row is dropped and recorded in **Graph Generation Warnings**:

```
⚠ No host monitoring data in Prometheus for host T2_US_UCSD:dtn01.
  Its flow and L2 debugging panels are not shown.
```

**What to check:**
1. Verify the Node Exporter is running on the host (`systemctl status node_exporter` or equivalent).
2. Check whether the host appears in the site's Node monitoring dashboard (linked at the top of the RTMon dashboard). If it does not, Prometheus is not scraping it — confirm the Node Exporter is reachable from the Prometheus scraper and that the host is included in the site's scrape configuration.
3. Verify the hostname and site name in the SENSE manifest match the `instance` and `sitename` labels that the Node Exporter reports to Prometheus. RTMon matches on a prefix (`instance=~"hostname.*"`), but a site name mismatch means no data is found even when the exporter is healthy.
