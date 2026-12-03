---
title: "Frontend Installation"
layout: single
classes: wide
permalink: "/main-install/frontend/"
author_profile: false
sidebar:
  nav: "docs"
---

## Information and Requirements

Each administrative domain needs at least one **SiteRM Frontend**. The Frontend communicates with Orchestrators, accepts deltas, prepares the site model, controls LAN switches, and collects configuration from DTNs and Agents.

- Supported platforms: Docker, Podman, and Kubernetes
- Certificates: a PEM-encoded `tls.crt` and `tls.key`
- Networking: the outbound access listed under [Firewall requirements](/install-quick-start/#firewall-requirements); you may restrict it to the listed hosts

Use the deployment method your site already supports. For a site without an existing container platform, Docker or Podman is the shortest path.

## SiteRM-FE Installation First time (Docker/Podman)

Before you start:

- Install Docker or Podman and start its service.
- Add the site configuration to the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs). Record the site name and the Frontend MD5 hash. The MD5 value is optional; SiteRM uses `md5(hostname -f)` when you omit it. See [Configuration Layout](/customization/configuration-layout/).
- Have the certificate and private key ready.

Clone [siterm-startup](https://github.com/sdn-sense/siterm-startup) on the Frontend host:

```bash
git clone https://github.com/sdn-sense/siterm-startup
```

- Check out a stable release tag with `git fetch --all --tags` and `git checkout <tag>`. The `master` branch is for development; the current stable version appears in the documentation sidebar.
- Set the Frontend site name and MD5 from `mapping.yaml` in `fe/conf/etc/siterm.yaml`.
- Set `MARIA_DB_PASSWORD` in `fe/conf/environment`. Choose a secure value and keep it unchanged across redeployments. SiteRM 1.6.5 and later refuse to start when the value is empty, still set to `REPLACEME`, contains whitespace, or contains any of `` " ' ` \ / & $ ; | < > ( ) ``.
- Prepare `fe/conf/etc/ansible-conf.yaml`. The [supported network devices guide](/getting-started/install-supported-network-devices/) covers device-specific settings.
- Obtain a valid TLS certificate and private key. If you do not already have them, use Let's Encrypt:

  ```bash
  # Install certbot if not already present
  sudo apt install certbot   # Debian/Ubuntu
  # or: sudo yum install certbot

  # Obtain a certificate (port 443 must be free; stop any existing webserver first)
  sudo certbot certonly --standalone -d <your-frontend-fqdn>
  ```

  The certificate files will be placed under `/etc/letsencrypt/live/<your-frontend-fqdn>/`:

  | File | Use for SiteRM |
  | --- | --- |
  | `fullchain.pem` | Use as `tls.crt`; **always use this, not `cert.pem`** |
  | `privkey.pem` | Use as `tls.key` |

  Use `fullchain.pem`, not `cert.pem`, for `tls.crt`. The latter omits the intermediate CA chain and causes `unable to get local issuer certificate` errors.

  SiteRM supports the ECDSA P-256 certificates that Let's Encrypt issues by default; you do not need to request an RSA certificate.

  **Verify the certificate and key match before copying:**
  ```bash
  # Both commands must produce the same SHA-256 hash
  openssl x509 -in /etc/letsencrypt/live/<fqdn>/fullchain.pem -noout -pubkey | openssl sha256
  openssl pkey -in /etc/letsencrypt/live/<fqdn>/privkey.pem -pubout | openssl sha256
  ```

Copy the certificate and key into the startup tree:

  ```bash
  cp /etc/letsencrypt/live/<your-frontend-fqdn>/fullchain.pem fe/conf/etc/secret-mount/tls.crt
  cp /etc/letsencrypt/live/<your-frontend-fqdn>/privkey.pem fe/conf/etc/secret-mount/tls.key
  ```
- Start the service with `cd fe/docker/ && ./run.sh -i latest`. The `-i latest` option selects the stable image.
- If the Frontend reaches a network device only over IPv6, use host networking: `cd fe/docker/ && ./run.sh -i latest -n host`.

## SiteRM-FE Installation First time (Kubernetes cluster with Helm)

Before you start:

- Have a working Kubernetes cluster, kubeconfig, and target namespace.
- Add the site configuration to the Git repository and record the site name and MD5 hash. The MD5 value is optional; SiteRM uses `md5(hostname)` when you omit it.
- Have a valid certificate and key, or configure the chart's certificate section if the cluster runs cert-manager.

1. Download the chart's [values.yaml](https://raw.githubusercontent.com/sdn-sense/helm-charts/refs/heads/main/siterm-fe/values.yaml).
2. Set the site name, Frontend MD5, certificate issuer, and any other site-specific values.
3. Add the repository once: `helm repo add siterm https://sdn-sense.dev/helm-charts`.
4. Refresh it: `helm repo update`.
5. Install the chart: `helm install siterm siterm/siterm-fe -f values.yaml`.

## Check if services are running correctly

Run the health checks inside the Frontend container:

```bash
# Enter the Frontend container
docker exec -it siterm-fe bash

# Run the readiness check — confirms all internal services are ready
siterm-readiness

# Run the liveness check — confirms the service is alive
siterm-liveness

# If running on Kubernetes, you can trigger checks manually:
kubectl exec -n sense <siterm-fe-pod> -- siterm-readiness
kubectl exec -n sense <siterm-fe-pod> -- siterm-liveness
```

Open `https://<your-frontend-fqdn>:<port>` and confirm that the SiteRM topology dashboard loads.

Check Ansible connectivity to the configured switches:

```bash
# From inside the Frontend container, test Ansible can reach a configured switch
siterm-ansible-runner --printports

# For full debug output
siterm-ansible-runner --fulldebug
```

AutoGOLE Grafana monitors SiteRM deployments. If the site is not registered, contact **sense-info@es.net**. See [SiteRM Operations](/operational/siterm-operations/) for details.
