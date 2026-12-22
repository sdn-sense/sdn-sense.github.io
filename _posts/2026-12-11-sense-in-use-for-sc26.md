---
layout: article
title: "SENSE in use for SC26"
date: 2026-12-11 12:00:00 -0600
summary: "How ESnet's NRE-122 demonstration and 13 wide-area circuits with SENSE VLANs supported Rucio/XRootD transfers, the 559.9 Gbps WC30 Data Tsunami, distributed LLM serving, and Kubernetes-native P4 networking at SC26."
description: "How ESnet's NRE-122 demonstration and 13 wide-area circuits with SENSE VLANs powered data transfers, distributed LLM serving, and P4 networking at SC26."
author: SENSE team
blog_type: News
category: news
categories: [news]
permalink: /blog/sense-in-use-for-sc26/
image:
  path: /assets/images/sc26/sense-in-use-sc26-cover.png
  width: 1280
  height: 720
  alt: ESnet SENSE wide-area research network paths converging on SCinet in Chicago
cover: /assets/images/sc26/sense-in-use-sc26-cover.png
cover_alt: "ESnet SENSE wide-area research network paths converging on SCinet in Chicago"
cover_width: 1280
cover_height: 720
video: /assets/videos/sense_sc26_narrated.mp4
video_poster: /assets/images/sc26/sense-sc26-poster.png
video_width: 2560
video_height: 1440
video_caption: "Narrated walkthrough of SENSE at SC26 (2 min 31 s): NRE-122, the SCinet NRP cluster, the WC30 Data Tsunami, NRE-106, NRE-107, NRE-108, and live circuit monitoring."
---
At [Supercomputing 2026 (SC26)](https://sc26.supercomputing.org/) in Chicago, ESnet's [NRE-122]({{ '/blog/customized-end-to-end-services-sense-sc26/' | relative_url }}) demonstration brought customized end-to-end SENSE network services to the show floor across [SCinet](https://sc26.supercomputing.org/scinet/)'s 39 wide-area circuits (103.20 PB total, October 29 – November 19). Thirteen wide-area circuits carried SENSE VLANs across five provider and exchange paths—StarLight/FABRIC (`WC09`), FIU (`WC26`), ESnet (`WC29`, `WC31`), Internet2 (`WC30`), and LA Arista (`WC34`–`WC41`)—including shared links where SENSE managed specific VLANs alongside other conference traffic.

This post covers NRE-122, those wide-area circuits and the SCinet NRP cluster, and the partner [Network Research Exhibition (NRE)](https://sc26.supercomputing.org/scinet/network-research-exhibition/) demonstrations that ran across them.

<!--more-->

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable architecture diagram of SENSE at SC26 with SCinet">
    <img src="{{ '/images/sc26/sense-at-sc26-architecture.jpg' | relative_url }}" alt="SENSE at SC26 with SCinet architecture diagram showing NRE-122, the wide-area circuits carrying SENSE VLANs across Caltech booth 5438 and StarLight booth 3651, and the SCinet NOC 3034 Cisco 8100 switch and UCS GPU blades" width="2720" height="1530" loading="lazy">
  </div>
  <figcaption>SENSE wide-area circuits and show-floor endpoints across Caltech booth #5438, StarLight booth #3651, and the SCinet NOC #3034 <a href="https://nrp.ai/">National Research Platform (NRP)</a> cluster.</figcaption>
</figure>

## NRE-122, SENSE circuits, and the SCinet NRP cluster

NRE-122 (*[Customized End-to-End Services for Science Workflows via SENSE]({{ '/blog/customized-end-to-end-services-sense-sc26/' | relative_url }})*) was the main SENSE demonstration at SC26, showing how workflows such as LHC CMS and ATLAS transfers use Rucio and the Data Movement Manager (DMM) to bind priority traffic to SENSE paths and fall back to default routing automatically. On the two show-floor Cisco GPU blades in SCinet NOC (#3034), 317.3 TB crossed dedicated SENSE VLANs (`140.2 TB` to UC San Diego and `177.1 TB` to Internet2 Ann Arbor) alongside verified CERN CMS XRootD pulls.

Across the show floor, SENSE managed VLANs on 13 wide-area circuits:

- **StarLight / FABRIC:** `WC09`
- **FIU:** `WC26`
- **ESnet:** `WC29`, `WC31`
- **Internet2:** `WC30`
- **LA Arista:** `WC34`, `WC35`, `WC36`, and `WC37`–`WC41` (`WC34`–`WC36` connected through the SCinet NOC cluster and booth #5438, while `WC37`–`WC41` went directly into Caltech booth #5438 without crossing the SCinet cluster)

Some of these links, such as `WC09` and `WC26`, were shared trunks: SENSE controlled specific VLANs on them while other VLANs carried separate conference traffic. On `WC30`, the Data Tsunami combined eight SENSE paths from StarLight Chicago, Minneapolis, Dallas, and Denver into one Caltech server at 559.9 Gbps simultaneously (`365.3 Gbps` inbound, `194.6 Gbps` outbound; 996 TB total).

In SCinet NOC (#3034), a Cisco 8122-64EH-O (8100 Series) 800G SONiC switch (`NRM_SC26`, 3.18 Tbps five-minute peak in SENSE counters) and two Cisco UCS X210c M8 GPU blades (`2× NVIDIA L40S` and `2× NVIDIA H100 NVL`), together with three 400G Caltech servers in booth #5438, joined NRP's Nautilus Kubernetes cluster across 129 sites, carrying 329 TB on the blades' host interfaces over the five conference days.

<figure class="service-diagram">
  <div class="service-diagram__viewport" tabindex="0" role="region" aria-label="Scrollable chart of simultaneous WC30 Data Tsunami throughput by Internet2 city">
    <img src="{{ '/images/sc26/video_wc30_paths.png' | relative_url }}" alt="Simultaneous throughput on circuit WC30 across eight SENSE paths from StarLight Chicago, Minneapolis, Dallas, and Denver into a single Caltech server" width="2595" height="1035" loading="lazy">
  </div>
  <figcaption>Simultaneous throughput on circuit WC30 across eight SENSE paths from StarLight Chicago, Minneapolis, Dallas, and Denver into a single Caltech server (559.9 Gbps combined).</figcaption>
</figure>

## NRE-106: one 501B model across two sites

NRE-106 tested where to split a language model too large for one site. Using vLLM and NVIDIA NIXL over TCP, it served `Reflection Beam 1.0` (a 501.3-billion-parameter sparse mixture-of-experts model with 23.4B active parameters) across `8× A100-80GB` nodes at UC San Diego / SDSC and Internet2 MACC in Ann Arbor. SENSE connected the two sites with a 90 Gbps `guaranteedCapped`, 50.9 ms Layer 2 circuit across seven hops and four network operators (NRP SDSC, OASIS, FABRIC, and Internet2 AL2S), exposed into pods by SiteRM as Multus `macvlan` (`net1`) interfaces.

Across 58,236 requests, the study compared layer pipelining against prefill/decode disaggregation at 8,000-token prompts and 16 concurrent requests:

| Architecture | 8k-prompt token latency | 1× bandwidth cap |
|:--|--:|:--|
| One site (8× A100) | 212 ms | not applicable |
| Layers split across sites | stalled near 210 ms | 16 of 16 requests failed |
| Prompt processing and generation split across sites | 12 ms | 62% of throughput kept, no failures (single run) |

- **Splitting layers across the wide area stalls.** Token latency rose about 4 ms for every millisecond of round-trip time at 16 concurrent requests, peaking at 783 Mbps and leaving over 99% of the 90 Gbps circuit idle.
- **Splitting prefill from decode works.** Shipping the key-value cache once per request matched single-node decode speed (`1,313` vs. `1,279 tok/s` at concurrency 64), smoothed 8k-prompt decoding by about 18×, and followed a linear wire-cost rule of `40.4 KB` per prompt token plus `77.8 MB` per request—making bandwidth needs predictable from prompt length. A three-site run pooling the show-floor H100 NVL with UC San Diego also cut 8k-prompt first-token time from 15.9 s to 10.6 s over NRP's routed network.

## NRE-107: circuits as Kubernetes objects

Hosted with the SCinet Research Hotel (#3532), NRE-107 paired the Kubernetes-native `SensePath` operator with NRP's distributed P4 testbed—32 Xilinx Alveo U55C FPGAs, seven BlueField-2 DPUs across PacWave peering points, and an Arista Tofino2 switch—so users could request multi-domain Layer 2 circuits declaratively:

```yaml
apiVersion: sense.nrp-nautilus.io/v1
kind: SensePath
metadata:
  name: floor-to-sdsc
spec:
  endpoint1: <site A port URN>
  endpoint2: <site B port URN>
  bandwidth: 10000   # Mbps
  vlan: any
  autoCreateNAD: true
```

In production on NRP, the operator held 25 `SensePath` resources (24 active), automatically created Multus `NetworkAttachmentDefinition` objects so pods attached directly to the provisioned VLAN, and cleaned up both the NAD and the SENSE circuit on `kubectl delete`. A development-orchestrator test scaled a path from 1 to 10 Gbps in place, while the P4 data plane sustained batched rule updates at 30,084 rules/s on BlueField-2 DPUs.

## NRE-108: show-floor GPUs behind NRP's AI gateway

NRE-108 joined the show-floor compute nodes directly into NRP behind [NRP's AI gateway](https://nrp.ai/llms/), an OpenAI-compatible endpoint used by research and classroom projects across the platform. Serving `gpt-oss-120b` on the H100 NVL blade (`66 ms` median first-token latency) and `Gemma 4 12B` on the L40S blade alongside campus GPU pools, the two Cisco NOC blades handled an estimated 53,600 requests (~98% HTTP 200) and logged 125 GPU-hours with zero GPU XID errors over the conference week.

## Seeing it live

SENSE's [Real-Time Monitor (RTMon)]({{ '/architecture/' | relative_url }}#real-time-monitoring-rtmon) builds a dedicated Grafana dashboard for each provisioned service instance from its manifest, per-site Prometheus exporters, and the SiteRM frontends along the path, and can submit ping, traceroute, and throughput checks directly to participating sites. Alongside RTMon, the SENSE Integrated Operations Portal (IOP) and Data Movement Manager (DMM) bring Rucio transfer state, SiteRM health, and the live SENSE-O multi-domain topology together in a single operational view.

These SC26 demonstrations brought together [ESnet](https://www.es.net/), SCinet, Caltech, UC San Diego / SDSC, Internet2, [NRP](https://nrp.ai/), FABRIC, FIU / AmLight, StarLight, PacWave, and Cisco Systems, supported by U.S. Department of Energy Office of Science Contract DE-AC02-05CH11231 and National Science Foundation Awards OAC-2112167 and 1935966.
