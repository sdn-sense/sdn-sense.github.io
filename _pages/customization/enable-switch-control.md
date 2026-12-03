---
title: "Enable Switch Control"
layout: single
classes: wide
permalink: "/customization/enable-switch-control/"
author_profile: false
sidebar:
  nav: "docs"
---

## Allow switch control for SENSE

Add every switch that SENSE may control to the Frontend `main.yaml` for the site.

* Define switch names under the site's `switch` key. Each name must match its entry in the Ansible inventory.
* With LLDP enabled, SiteRM discovers links between switches. Use `isAlias` when LLDP is unavailable, when a port points to another Network Resource Manager STP, and for port channels or LAGs.
* With `allports: true`, SiteRM includes every reported switch port except those in `ports_ignore`.
* With `allports: false`, SiteRM includes only the ports listed under `ports`.

> `allports` defaults to `true`. In that mode, SENSE can provision every port the switch reports, including ports absent from `main.yaml`. Set `allports: false` in production unless SENSE should control the entire switch. See the switch defaults in [Frontend Configuration](/customization/configuration-frontend/).

Each port can override switch-wide settings in `main.yaml`. To restrict one port's `vlan_range`:

```yaml
"Ethernet 1/1/30":
  vlan_range: [3985-3989,3610,3611,3612]
```

See [Frontend Configuration](/customization/configuration-frontend/) for the remaining settings and the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs) for complete examples.

## Configuration for Ansible control

Never commit `ansible-conf.yaml`, passwords, or private keys to a public repository.

Notes:

* A `siterm-startup` deployment reads `fe/conf/etc/ansible-conf.yaml`. Start with the example for your device below.
* Authenticate over SSH with either a password or a private key, never both.
* A switch in the Ansible inventory appears in the topology only when the site's [`main.yaml`](https://github.com/sdn-sense/rm-configs) also names it.
* If a device accepts SSH only over IPv6 and the Frontend runs in Docker, start the container with `-n host`.
* Put every SENSE-controlled device port in trunk mode. Use a native VLAN for untagged traffic instead of an access VLAN.
* On Cisco NX-OS and Arista EOS, initialize the trunk with no allowed VLANs or only VLANs outside SENSE control: `switchport trunk allowed vlan <none-or-non-SENSE-vlans>`.
* Dell OS 9 permits at most three rate limits on one port. With `rate_limit: true`, remove unused limits before SENSE reaches that platform limit. SiteRM does not enforce it.
* Arista EOS has a maximum policy rate of 268 Gbps. Confirm the device limit before enabling `rate_limit`.

<a id="general-ansible-configuration-template-file"></a>

## General Ansible configuration template

```yaml
inventory:
  dellos9_s0: # This name must match same name inside Site configuration main.yaml file
    network_os: <NETWORK_OS_BASED_ON_MODEL_SEE_BELOW>
    host: 192.168.1.1 # Change this to IP of the device
    # One of two (pass or sshkey) must be defined. Defining both or none with result in failure.
    user: <Change to user which will be used to access device>
    pass: <Change To password if using password. Remove if using sshkey>
    sshkey: <Change to ssh key path, if using sshkey. See Section 'How to use SSH Keys' on path location. Remove if using pass>
    become: <true|false|0|1> # Change it to true or false if it is required to use become feature on your network device.
    ssh_common_args: <Change to ssh common args if needed. For example -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ProxyCommand="ssh -W %h:%p -q  username@jump.host.net -i <sshkey>" Will allow to use jump host>
    snmp_params:
      session_vars:
        # See 'How to enable SNMP' section for supported parameters
        community: <SNMP COMMUNITY>
        hostname: <SNMP HOSTNAME>
        <ANY_OTHER_SNMP_METADATA_PARAMS>
```

## Plugin configuration options

### Network OS Selection

* Dell OS 9 - `sense.dellos9.dellos9`
* Dell OS 10 - `sense.dellos10.dellos10`
* Azure SONiC - `sense.sonic.sonic`
* Arista EOS - `sense.aristaeos.aristaeos`
* Juniper Junos - `sense.junos.junos`
* FreeRTR - `sense.freertr.freertr`
* Cisco Nexus 9 - `sense.cisconx9.cisconx9`
* Cisco Nexus 10 - `sense.cisconx9.cisconx9`
* FRRouting (FRR) - `sense.frr.frr`
* FRRouting (FRR+VPP) - `sense.frr.frr`

<a id="how-to-use-ssh-keys-docker-siterm-frontend-installation"></a>

### SSH keys with a Docker Frontend

Place SSH keys on the host inside the `siterm-startup` directory tree. The startup script mounts that directory into the container. In `ansible-conf.yaml`, use the path inside the container, not the host path:

| Location | Path example |
| --- | --- |
| **Host filesystem** (where you place the file) | `fe/conf/opt/siterm/config/ssh-keys/id-rsa-sense` |
| **Inside container** (use this path in `ansible-conf.yaml`) | `/opt/siterm/config/ssh-keys/id-rsa-sense` |

The startup script mounts `fe/conf/opt/` at `/opt/` inside the container, so both paths refer to the same file.

SSH refuses a private key that other users can read. Set its mode to `600`:
```bash
chmod 600 fe/conf/opt/siterm/config/ssh-keys/id-rsa-sense
```

After placing the key, set the `sshkey` parameter in `fe/conf/etc/ansible-conf.yaml` to the container-internal path:
```yaml
sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
```

<a id="how-to-use-ssh-keys-kubernetes-siterm-frontend-installation"></a>

### SSH keys with a Kubernetes Frontend

Store the SSH private key as a Kubernetes Secret and mount it into the Frontend pod.

**1. Create a Secret from the SSH key:**

```bash
kubectl create secret generic siterm-ssh-keys \
  --from-file=id-rsa-sense=/path/to/your/id_rsa_sense \
  -n sense
```

**2. Reference the Secret in your Helm `values.yaml`:**

```yaml
# In siterm-fe/values.yaml
extraVolumes:
  - name: ssh-keys
    secret:
      secretName: siterm-ssh-keys
      defaultMode: 0400

extraVolumeMounts:
  - name: ssh-keys
    mountPath: /opt/siterm/config/ssh-keys
    readOnly: true
```

**3. Set the `sshkey` path in `ansible-conf.yaml`:**

```yaml
inventory:
  my_switch:
    network_os: sense.dellos10.dellos10
    host: 192.168.1.1
    user: admin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
```

The pod now sees the key at `/opt/siterm/config/ssh-keys/id-rsa-sense`, the same path used in Docker deployments.

### How to enable SNMP

SiteRM queries devices with the `easysnmp` library. Put its session parameters under `session_vars`; see the [Easy SNMP session reference](https://easysnmp.readthedocs.io/en/latest/session_api.html) for the complete list.

* SNMPv1:

```yaml
snmp_params:
  session_vars:
    community: public
    hostname: 123.123.123.123
    version: 1
```

* SNMPv2c:

```yaml
snmp_params:
  session_vars:
    community: public
    hostname: 123.123.123.123
    version: 2
```

* SNMPv3:

```yaml
snmpParams:
  session_vars:
    version: 3
    hostname: <full-qualified-domain-name.com>
    security_level: <security_level, one of: no_auth_or_privacy, auth_without_privacy, auth_with_privacy>
    security_username: <security_username>
    auth_protocol: <auth_protocol, like: SHA, MD5>
    auth_password: <auth_password>
    privacy_protocol: <privacy_protocol, like: DES, AES>
    privacy_password: <privacy_password>
```


### Examples

Below are complete `ansible-conf.yaml` examples for each supported network OS.

> A host entry may include `ansparams` for device-specific settings such as Junos `vlanmode` or `vlanip`. It can also use `subset_config` to skip a facts subset, for example `{routing: false}`, on Junos, Dell, Arista, or Cisco devices. SiteRM reads `ansparams` only from `ansible-conf.yaml`; `ansible-prepare.py` copies it into generated `host_vars`. The switch entry in the SiteRM Git configuration does not accept it. Each [network device page](/getting-started/install-supported-network-devices/) lists the supported fields.

**Dell OS 9 (SNMPv2c + SSH password):**

```yaml
inventory:
  dellos9_s0:
    network_os: sense.dellos9.dellos9
    host: 10.0.1.10
    user: admin
    pass: mysecretpassword
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
    snmp_params:
      session_vars:
        community: public
        hostname: 10.0.1.10
        version: 2
```

**Dell OS 10 (SSH key + SNMPv3):**

```yaml
inventory:
  dellos10_s0:
    network_os: sense.dellos10.dellos10
    host: 10.0.1.11
    user: admin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
    snmp_params:
      session_vars:
        version: 3
        hostname: 10.0.1.11
        security_level: auth_with_privacy
        security_username: snmpuser
        auth_protocol: SHA
        auth_password: authpassword
        privacy_protocol: AES
        privacy_password: privpassword
```

**Azure SONiC (SSH key + SNMPv2c):**

```yaml
inventory:
  sonic_s0:
    network_os: sense.sonic.sonic
    host: 10.0.1.12
    user: admin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: true
    ssh_common_args: "-o StrictHostKeyChecking=no"
    snmp_params:
      session_vars:
        community: public
        hostname: 10.0.1.12
        version: 2
```

**Arista EOS (SSH key + SNMPv2c):**

```yaml
inventory:
  arista_s0:
    network_os: sense.aristaeos.aristaeos
    host: 10.0.1.13
    user: admin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
    snmp_params:
      session_vars:
        community: public
        hostname: 10.0.1.13
        version: 2
```

**Juniper Junos (SSH key + SNMPv3):**

```yaml
inventory:
  junos_s0:
    network_os: sense.junos.junos
    host: 10.0.1.14
    user: netadmin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-junos
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
    # ansparams: Junos-specific tuning (vlanip / vlanmode / routing_instance /
    # stp_enabled / subset_config). Optional; see the Juniper Junos device page.
    # ansparams:
    #   vlanmode: mx
    snmp_params:
      session_vars:
        version: 3
        hostname: 10.0.1.14
        security_level: auth_with_privacy
        security_username: snmpv3user
        auth_protocol: SHA
        auth_password: authpass
        privacy_protocol: AES
        privacy_password: privpass
```

**Cisco NX-OS 9 (SSH password + SNMPv2c):**

```yaml
inventory:
  cisco_s0:
    network_os: sense.cisconx9.cisconx9
    host: 10.0.1.15
    user: admin
    pass: mysecretpassword
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
    snmp_params:
      session_vars:
        community: public
        hostname: 10.0.1.15
        version: 2
```

**FRRouting (FRR) - Software Router (SSH key):**

```yaml
inventory:
  frr_router:
    network_os: sense.frr.frr
    host: 10.0.1.20
    user: ubuntu
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
```

**FreeRTR (SSH password):**

```yaml
inventory:
  freertr_router:
    network_os: sense.freertr.freertr
    host: 10.0.1.21
    user: admin
    pass: mysecretpassword
    become: false
    ssh_common_args: "-o StrictHostKeyChecking=no"
```

**Using a Jump Host (for devices not directly reachable from Frontend):**

```yaml
inventory:
  switch_behind_firewall:
    network_os: sense.dellos10.dellos10
    host: 192.168.100.50
    user: admin
    sshkey: /opt/siterm/config/ssh-keys/id-rsa-sense
    become: false
    ssh_common_args: >-
      -o StrictHostKeyChecking=no
      -o UserKnownHostsFile=/dev/null
      -o ProxyCommand="ssh -W %h:%p -q admin@jump.host.example.net -i /opt/siterm/config/ssh-keys/id-rsa-jumphost"
```

See the [SiteRM configuration repository](https://github.com/sdn-sense/rm-configs) for complete switch examples.
