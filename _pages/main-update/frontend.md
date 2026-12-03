---
title: "Frontend Update"
layout: single
classes: wide
permalink: "/main-update/frontend/"
author_profile: false
sidebar:
  nav: "docs"
---

## Information

Each administrative domain needs at least one **SiteRM Frontend**. It communicates with Orchestrators, accepts deltas, prepares the site model, controls LAN switches, and collects configuration from DTNs and Agents.

Supported platforms are Docker, Podman, and Kubernetes. You need a valid certificate and private key from a CA trusted by the OSG CA Distribution, such as Let's Encrypt or InCommon. For networking, open the access listed under [Firewall requirements](/install-quick-start/#firewall-requirements); you may restrict it to the listed hosts.

## SiteRM-FE Installation First time (Docker/Podman)

Before a first installation:

- Install Docker or Podman and start its service.
- Add the site configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Record the site name and Frontend MD5. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it. See [Configuration layout](/customization/configuration-layout/).
- Have the certificate and private key ready.

1. Clone [siterm-startup](https://github.com/sdn-sense/siterm-startup).
2. Check out a stable tag with `git fetch --all --tags` and `git checkout <tag>`. The `master` branch is for development; the [SiteRM README](https://github.com/sdn-sense/siterm/blob/master/README.MD) identifies the stable version.
3. Set the site name and Frontend MD5 from `mapping.yaml` in `fe/conf/etc/siterm.yaml`.
4. Set `MARIA_DB_PASSWORD` in `fe/conf/environment`. Keep this secure value unchanged across redeployments. SiteRM 1.6.5 and later reject an empty value, `REPLACEME`, whitespace, or any of `` " ' ` \ / & $ ; | < > ( ) ``.
5. Prepare `fe/conf/etc/ansible-conf.yaml`; see [Supported network devices](/getting-started/install-supported-network-devices/).
6. Copy the certificate to `fe/conf/etc/secret-mount/tls.crt` and the key to `fe/conf/etc/secret-mount/tls.key`.
7. Start the Frontend with `cd fe/docker/ && ./run.sh -i latest`. If it reaches a network device only over IPv6, use `cd fe/docker/ && ./run.sh -i latest -n host`.

## SiteRM-FE upgrade (Docker/Podman)

Read the [release notes](/docs/release-notes/) and apply any required configuration changes before upgrading.

### Upgrading from 1.6.0 or later

Pull the latest image and restart:

```bash
cd fe/docker/ && ./restart-new-image.sh -i latest
```

> If you started the service with `-n host`, include that flag here too.

### Upgrading from 1.5.x or older

The `siterm-startup` directory structure changed in 1.6.0, including certificate paths and mount names. Re-clone the repository and migrate the configuration; `git pull` alone is not enough:

1. Contact the SENSE team to cancel all active services for your site first.

2. Clean the Frontend config and database state (inside the container or on the host volume):

   ```bash
   rm -rf /opt/siterm/config/mysql/
   rm -rf /opt/siterm/config/*
   ```

3. Re-clone siterm-startup and migrate the config:

   ```bash
   mv siterm-startup siterm-startup-old
   git clone https://github.com/sdn-sense/siterm-startup

   cd siterm-startup/fe/conf/etc/
   cp ~/siterm-startup-old/fe/conf/etc/siterm.yaml siterm.yaml
   # Certificates are now under secret-mount/ with new filenames
   cp ~/siterm-startup-old/fe/conf/etc/grid-security/hostcert.pem secret-mount/tls.crt
   cp ~/siterm-startup-old/fe/conf/etc/grid-security/hostkey.pem secret-mount/tls.key
   ```

4. Stop and remove old containers and volumes, then start fresh:

   ```bash
   docker ps -a
   docker stop <old-container-ids>
   docker rm <old-container-ids>
   docker volume ls
   docker volume remove <old-volume-names>

   cd ../../docker/
   ./restart-new-image.sh -i latest
   ```

5. Create the initial admin user (inside the Frontend container):

   ```bash
   siterm-usertool create <USERNAME>
   # Enter a strong password when prompted (minimum 12 characters)
   ```

6. Verify that the Web UI is accessible and the status panel (top right) shows all services as **Ready**. See [Common issues](/operational/common-issues/) if not.

## SiteRM-FE Installation First time (Kubernetes cluster with Helm)

Before a first installation:

- Have a working Kubernetes cluster, kubeconfig, and target namespace.
- Add the site configuration to Git and record the site name and MD5. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it.
- Have a valid certificate and key, or configure the chart's certificate section if the cluster runs cert-manager.

1. Download the chart's [values.yaml](https://raw.githubusercontent.com/sdn-sense/helm-charts/refs/heads/main/siterm-fe/values.yaml).
2. Set the site name, Frontend MD5, certificate issuer, and other site-specific values.
3. Add the repository once: `helm repo add siterm https://sdn-sense.dev/helm-charts`.
4. Refresh it: `helm repo update`.
5. Install the chart: `helm install siterm siterm/siterm-fe -f values.yaml`.

## SiteRM-FE upgrade (using Kubernetes with Helm)

1. Review the [release notes](/docs/release-notes/) for required changes.
2. Refresh the chart repository: `helm repo update`.
3. Update `values.yaml` with any new or changed parameters.
4. Upgrade the chart: `helm upgrade siterm siterm/siterm-fe -f values.yaml`.

> Sites upgrading from 1.5.x must remove the `haproxy-ingress.github.io/ssl-passthrough: "true"` annotation from the Frontend ingress values. Clean the Frontend configuration before starting with `rm -rf /opt/siterm/config/mysql/ && rm -rf /opt/siterm/config/*`. After the upgrade, create an admin user inside the Frontend container with `siterm-usertool create <USERNAME>` and a password of at least 12 characters.

## Check if services are running correctly

After an upgrade, confirm the Frontend is healthy before informing the SENSE team:

```bash
# Docker/Podman — enter the container
docker exec -it siterm-fe bash

# Run health checks
siterm-readiness
siterm-liveness

# Kubernetes
kubectl exec -n sense <siterm-fe-pod> -- siterm-readiness
kubectl exec -n sense <siterm-fe-pod> -- siterm-liveness
```

Open `https://<your-frontend-fqdn>:<port>` and confirm that the topology and model sections load.

Confirm that you applied the configuration changes in the [release notes](/docs/release-notes/).

See [SiteRM Operations](/operational/siterm-operations/) for CLI and monitoring details.
