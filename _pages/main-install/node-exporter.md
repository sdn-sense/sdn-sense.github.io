---
title: "Node Exporter Installation"
layout: single
classes: wide
permalink: "/main-install/node-exporter/"
author_profile: false
sidebar:
  nav: "docs"
---

## SiteRM Node Monitoring

SiteRM uses Prometheus `node_exporter` for host metrics.

- If the DTN already runs `node_exporter`, keep that instance and allow the SENSE monitoring services to reach it. See the [firewall requirements](/install-quick-start/#firewall-requirements), then [configure host monitoring](#configure-host-monitoring).
- Otherwise, install it with one of the methods below.

## Bare metal installation

Follow the official [node_exporter guide](https://prometheus.io/docs/guides/node-exporter/). Start it with `--path.rootfs=/host` and `--collector.netdev.address-info`, then [configure host monitoring](#configure-host-monitoring).

## Docker/Podman installation

Use the [SENSE helper scripts](https://github.com/sdn-sense/siterm-startup/tree/master/node-exporter/docker) to run `node_exporter` in a container. Once it is running, [configure host monitoring](#configure-host-monitoring).

## Kubernetes installation

Install `node_exporter` with the method used by your Kubernetes platform, then [configure host monitoring](#configure-host-monitoring).

## Configure Host Monitoring

In the remote Git configuration repository, set `general.node_exporter` in the Agent's `main.yaml`.

## Security: Restrict Port 9100 and Enable Passthrough

By default, `node_exporter` listens on port 9100. Security scanners often flag its `/debug/pprof` endpoint, which is part of the Go runtime, when that port is widely reachable.

Limit that exposure:

1. **Restrict port 9100** on the agent/DTN so that only the SiteRM Frontend IP is allowed to connect.
2. **Enable the passthrough** (`node_exporter_passthrough: true` in `main.yaml`) so that external monitoring systems scrape metrics through the Frontend proxy instead of accessing the agent directly.

The [Node Exporter Security guide](/optional-install/node-exporter-security/) has the firewall and passthrough configuration.
