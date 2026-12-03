---
title: "Debugger Installation"
layout: single
classes: wide
permalink: "/main-install/debugger/"
author_profile: false
sidebar:
  nav: "docs"
---

## Information

Install and verify the [SiteRM Frontend](/main-install/frontend/) before installing a Debugger.

The optional **SiteRM Debugger** runs iPerf, FDT, ping, and traceroute tests. When you deploy it, run it beside the Agent on each DTN. In a Kubernetes deployment with Multus, run a Debugger in each Multus network namespace so it can issue Layer 3 probes.

- Supported platforms: Docker, Podman, and Kubernetes
- Certificate: a host certificate and key pair from a CA trusted by the OSG CA Distribution, such as Let's Encrypt or InCommon; the Debugger can reuse the Agent pair
- Networking: no inbound ports required

## SiteRM-Debugger Installation First time (Docker/Podman)

Before you start:

- Install Docker or Podman and start its service.
- Add the site configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Record the site name and Agent MD5. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it. See [Configuration Layout](/customization/configuration-layout/).
- Have the certificate and private key ready.

1. Clone [siterm-startup](https://github.com/sdn-sense/siterm-startup).
2. Check out a stable tag with `git fetch --all --tags` and `git checkout <tag>`. The `master` branch is for development; the [SiteRM README](https://github.com/sdn-sense/siterm/blob/master/README.MD) identifies the stable version.
3. Set the site name and Agent MD5 in `debugger/conf/etc/siterm.yaml`.
4. Copy the certificate to `debugger/conf/etc/secret-mount/tls.crt` and the key to `debugger/conf/etc/secret-mount/tls.key`.
5. Start the service: `cd agent/docker/ && ./run.sh -i latest`.

## SiteRM-Debugger upgrade (Docker/Podman)

1. Review the [release tags](https://github.com/sdn-sense/siterm/tags) for required configuration changes.
2. Check out the stable release tag with `git fetch --all --tags` and `git checkout <tag>`; do not deploy `master` as a stable release.
3. Run `git pull` in the `siterm-startup` checkout.
4. Apply the documented changes, then restart: `cd agent/docker/ && ./restart-new-image.sh -i latest`.

## SiteRM-Debugger Installation (Kubernetes cluster with Helm)

Before you start:

- Have a working Kubernetes cluster, kubeconfig, and target namespace.
- Add the site configuration to the Git repository and record the site name and Agent MD5. The Debugger reuses the Agent configuration and does not need its own file.
- Have the certificate and key ready, or configure an Issuer or ClusterIssuer so Helm can create them.

1. Download the chart's [values.yaml](https://github.com/sdn-sense/helm-charts/blob/main/siterm-debugger/values.yaml).
2. Set the site name, Agent MD5, certificate issuer, and any other site-specific values.
3. If several Debuggers reuse one configuration file, give each one a `customPodName`; `values.yaml` documents the field.
4. Add the repository once: `helm repo add siterm https://sdn-sense.dev/helm-charts`.
5. Refresh it: `helm repo update`.
6. Install the chart: `helm install siterm siterm/siterm-debugger -f values.yaml`.

## SiteRM-Debugger Upgrade (Using Kubernetes cluster with Helm)

1. Review the [releases](https://github.com/sdn-sense/siterm/releases) for required configuration changes.
2. Refresh the chart repository: `helm repo update`.
3. Update `values.yaml` with any new or changed parameters.
4. Apply the chart command: `helm install siterm siterm-agent/siterm-debugger -f values.yaml`.

## Check if services are running correctly

Run the health checks inside the Debugger container:

```bash
# Enter the Debugger container
docker exec -it siterm-debugger bash

# Run the readiness check
siterm-readiness

# Run the liveness check
siterm-liveness

# If running on Kubernetes:
kubectl exec -n sense <siterm-debugger-pod> -- siterm-readiness
kubectl exec -n sense <siterm-debugger-pod> -- siterm-liveness
```

Open the Frontend Web UI at `https://<frontend-fqdn>:<port>`, then open **Debug**. Confirm that the DTN appears as a source for ping, traceroute, and iperf3 tests.

Test a debug action from the Web UI:
1. Navigate to the Frontend Web UI
2. Go to **Debug** > **Ping**
3. Select the source DTN (the host running the Debugger)
4. Enter a destination IP address
5. Submit the request and check the returned ping results.

AutoGOLE monitors the Debugger with the Agent. See [SiteRM Operations](/operational/siterm-operations/) for details.
