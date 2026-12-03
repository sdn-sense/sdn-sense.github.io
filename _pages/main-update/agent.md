---
title: "Agent Update"
layout: single
classes: wide
permalink: "/main-update/agent/"
author_profile: false
sidebar:
  nav: "docs"
---

## Information

The [SiteRM Frontend](/main-install/frontend/) must be running before you install or update an Agent.

**SiteRM Agent** runs on each DTN that SENSE controls or monitors. It registers with the Frontend, receives control instructions, and reports host state.

- Supported platforms: Docker, Podman, and Kubernetes
- Certificate: a host certificate and key pair from a CA trusted by the OSG CA Distribution, such as Let's Encrypt or InCommon
- Networking: no inbound ports for the Agent itself
- Monitoring: Prometheus and `node_exporter` monitor DTNs. Install `node_exporter` and open its port if the SENSE monitoring service should alert on this DTN.

## SiteRM-Agent Installation First time (Docker/Podman)

Before a first installation:

- Install Docker or Podman and start its service.
- Add the Agent configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Record the site name and Agent MD5 from `mapping.yaml`. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it. See [Configuration Layout](/customization/configuration-layout/).
- Have the host certificate and private key ready.

1. Clone [siterm-startup](https://github.com/sdn-sense/siterm-startup).
2. Check out a stable tag with `git fetch --all --tags` and `git checkout <tag>`. The `master` branch is for development; the [SiteRM README](https://github.com/sdn-sense/siterm/blob/master/README.MD) identifies the stable version.
3. Set the site name and Agent MD5 in `agent/conf/etc/siterm.yaml`.
4. Copy the certificate to `agent/conf/etc/secret-mount/tls.crt` and the key to `agent/conf/etc/secret-mount/tls.key`.
5. Start the Agent: `cd agent/docker/ && ./run.sh -i latest`.

## SiteRM-Agent upgrade (Docker/Podman)

Read the [release notes](/docs/release-notes/) and apply any required configuration changes before upgrading.

### Upgrading from 1.6.0 or later

Pull the latest image and restart:

```bash
cd agent/docker/ && ./restart-new-image.sh -i latest
```

### Upgrading from 1.5.x or older

The `siterm-startup` directory structure changed in 1.6.0, including certificate paths and mount names. Re-clone the repository and migrate the configuration; `git pull` alone is not enough:

1. Re-clone siterm-startup and migrate config:

   ```bash
   mv siterm-startup siterm-startup-old
   git clone https://github.com/sdn-sense/siterm-startup

   cd siterm-startup/agent/conf/etc/
   cp ~/siterm-startup-old/agent/conf/etc/siterm.yaml siterm.yaml
   # Certificates are now under secret-mount/ with new filenames
   cp ~/siterm-startup-old/agent/conf/etc/grid-security/hostcert.pem secret-mount/tls.crt
   cp ~/siterm-startup-old/agent/conf/etc/grid-security/hostkey.pem secret-mount/tls.key
   ```

2. Stop and remove old containers and volumes, then start fresh:

   ```bash
   docker ps -a
   docker stop <old-container-ids>
   docker rm <old-container-ids>
   docker volume ls
   docker volume remove <old-volume-names>

   cd ../../docker/
   ./restart-new-image.sh -i latest
   ```

3. Open **Frontend Configuration** in the Frontend Web UI and confirm that the Agent hostname appears with a current status.

## SiteRM-Agent Installation (Kubernetes cluster with Helm)

Before a first installation:

- Have a working Kubernetes cluster, kubeconfig, and target namespace.
- Add the Agent configuration to Git and record the site name and MD5. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it.
- Have the certificate and key ready, or configure an Issuer or ClusterIssuer so Helm can create them.

1. Download the chart's [values.yaml](https://raw.githubusercontent.com/sdn-sense/helm-siterm-agent/main/values.yaml).
2. Set the site name, Agent MD5, certificate issuer, and other site-specific values.
3. Add the repository once: `helm repo add siterm https://sdn-sense.dev/helm-charts`.
4. Refresh it: `helm repo update`.
5. Install the chart: `helm install siterm siterm/siterm-agent -f values.yaml`.

## SiteRM-Agent Upgrade (Using Kubernetes cluster with Helm)

1. Review the [release notes](/docs/release-notes/) for required changes.
2. Refresh the chart repository: `helm repo update`.
3. Update `values.yaml` with any new or changed parameters.
4. Upgrade the chart: `helm upgrade siterm siterm/siterm-agent -f values.yaml`.

## Check if services are running correctly

After an upgrade, confirm the Agent is healthy:

```bash
# Docker/Podman — enter the Agent container
docker exec -it siterm-agent bash

# Run health checks
siterm-readiness
siterm-liveness

# Kubernetes
kubectl exec -n sense <siterm-agent-pod> -- siterm-readiness
kubectl exec -n sense <siterm-agent-pod> -- siterm-liveness
```

Open **Frontend Configuration** in the Frontend Web UI and confirm that the Agent hostname appears with a current status.

Confirm that you applied the configuration changes in the [release notes](/docs/release-notes/).

See [SiteRM Operations](/operational/siterm-operations/) for CLI and monitoring details.
