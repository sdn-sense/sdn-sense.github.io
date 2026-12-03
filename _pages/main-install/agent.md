---
title: "Agent Installation"
layout: single
classes: wide
permalink: "/main-install/agent/"
author_profile: false
sidebar:
  nav: "docs"
---

## Information

Install and verify the [SiteRM Frontend](/main-install/frontend/) before installing an Agent.

**SiteRM Agent** runs on each DTN that SENSE controls or monitors. It registers with the Frontend, receives control instructions, and reports host state.

- Supported platforms: Docker, Podman, and Kubernetes
- Certificate: a host certificate and key pair from a CA trusted by the OSG CA Distribution, such as Let's Encrypt or InCommon
- Networking: no inbound ports for the Agent itself
- Monitoring: Prometheus and `node_exporter` monitor DTNs. Install `node_exporter` and open its port if the SENSE monitoring service should alert on this DTN.

## SiteRM-Agent Installation First time (Docker/Podman)

Before you start:

- Install Docker or Podman and start its service.
- Add the Agent configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Record the site name and Agent MD5 from `mapping.yaml`. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it. See [Configuration Layout](/customization/configuration-layout/).
- Have the host certificate and private key ready.

1. Clone [siterm-startup](https://github.com/sdn-sense/siterm-startup).
2. Check out a stable tag with `git fetch --all --tags` and `git checkout <tag>`. The `master` branch is for development; the [SiteRM README](https://github.com/sdn-sense/siterm/blob/master/README.MD) identifies the stable version.
3. Set the site name and Agent MD5 in `agent/conf/etc/siterm.yaml`.
4. Copy the certificate to `agent/conf/etc/secret-mount/tls.crt` and the key to `agent/conf/etc/secret-mount/tls.key`.
5. Start the Agent: `cd agent/docker/ && ./run.sh -i latest`.

## SiteRM-Agent upgrade (Docker/Podman)

1. Review the new release for required configuration changes.
2. Check out the stable release tag with `git fetch --all --tags` and `git checkout <tag>`; do not deploy `master` as a stable release.
3. Run `git pull` in the `siterm-startup` checkout.
4. Apply the documented configuration changes, then restart: `cd agent/docker/ && ./restart-new-image.sh -i latest`.

## SiteRM-Agent Installation (Kubernetes cluster with Helm)

Before you start:

- Have a working Kubernetes cluster, kubeconfig, and target namespace.
- Add the Agent configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs) and record the site name and MD5. SiteRM uses `md5(hostname)` when you omit the MD5. See [Configuration Layout](/customization/configuration-layout/).
- Have a certificate and key ready, or configure an Issuer or ClusterIssuer so Helm can create them.

1. Download the chart's [values.yaml](https://raw.githubusercontent.com/sdn-sense/helm-siterm-agent/main/values.yaml).
2. Set the site name, Agent MD5, certificate issuer, and any other site-specific values.
3. Add the repository once: `helm repo add siterm https://sdn-sense.dev/helm-charts`.
4. Refresh it: `helm repo update`.
5. Install the chart: `helm install siterm siterm/siterm-agent -f values.yaml`.

## SiteRM-Agent Upgrade (Using Kubernetes cluster with Helm)

1. Review the new release for required configuration changes.
2. Refresh the chart repository: `helm repo update`.
3. Update `values.yaml` with any new or changed parameters.
4. Apply the chart command: `helm install siterm siterm/siterm-agent -f values.yaml`.

## Check if services are running correctly

Run the health checks inside the Agent container:

```bash
# Enter the Agent container
docker exec -it siterm-agent bash

# Run the readiness check — confirms all agent services are ready
siterm-readiness

# Run the liveness check — confirms the agent process is alive
siterm-liveness

# If running on Kubernetes:
kubectl exec -n sense <siterm-agent-pod> -- siterm-readiness
kubectl exec -n sense <siterm-agent-pod> -- siterm-liveness
```

Open the Frontend Web UI at `https://<frontend-fqdn>:<port>`, then open **Frontend Configuration**. The Agent hostname should appear in the host list within a few minutes.

Check the kernel modules required for QoS:

```bash
# On the host running the Agent container, verify TC modules are loaded
lsmod | grep -E 'sch_htb|sch_sfq|ifb|sch_ingress|cls_u32|act_mirred'
```

If any modules are missing, the Agent startup script will attempt to load them automatically. If it fails, load them manually:

```bash
modprobe sch_htb sch_sfq ifb sch_ingress cls_u32 act_mirred
```

See [SiteRM Operations](/operational/siterm-operations/) for AutoGOLE monitoring and Agent health alerts.
