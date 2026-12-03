---
title: "Manual Testing: Network Control (VLAN)"
layout: single
classes: wide
permalink: "/operational/manual-testing-network-control/"
author_profile: false
sidebar:
  nav: "docs"
---

<!-- markdownlint-disable MD036 -->

`test-runner.py` exercises the same `getfacts.yaml` and `applyconfig.yaml` path SiteRM uses on network devices, without submitting a SENSE delta. Use it to validate a new device or template change before it touches a production circuit.

Run every test through the script. Do not edit `host_vars`, build an inventory, or call `ansible-playbook` by hand.

**This can push live, saved config to real hardware.** Always:

* Use `--dry-run` first and read the rendered config before pushing for real.
* Use an obviously-fake VLAN ID/description (e.g. `SENSE-TEST-DELETE-ME`) that won't collide with anything real.
* Run `delete-vlan` when finished. Do not leave test configuration on a production device.

## Getting a shell

Run all commands below **inside your SiteRM Frontend container**:

```bash
cd /opt/siterm/config/ansible/sense
```

## Get current config/facts

```bash
python3 test-runner.py get --host <host>
```

Omit `--host` to check every host in your inventory. Add `--dry-run` to just see which hosts would be queried, with no device contact.

## Create a VLAN

```bash
python3 test-runner.py create-vlan --host <host> --vlan <vlanid> --members <interface> --description "SENSE-TEST-DELETE-ME" --dry-run
```

This renders the configuration without touching the device. Read it. For the selected vendor and mode, it should contain the device CLI commands for the VLAN and, when supplied, each `--members` interface.

Once it looks right, drop `--dry-run` to push it for real:

```bash
python3 test-runner.py create-vlan --host <host> --vlan <vlanid> --members <interface> --description "SENSE-TEST-DELETE-ME"
```

`--members` is optional and repeatable (`--members ae4 --members ae5`). Leaving it out is the safest test: it creates the VLAN with no interface attached, so there's zero traffic impact.

## Verify it landed

```bash
python3 test-runner.py get --host <host>
```

Confirm that the returned facts contain the VLAN. This uses the `getfacts.yaml` path that SiteRM relies on for drift detection, so it tests whether SiteRM understands the device response as well as whether the device accepted the change.

## Delete the test VLAN

```bash
python3 test-runner.py delete-vlan --host <host> --vlan <vlanid> --members <interface> --dry-run
```

Same idea: check the rendered `delete ...` commands first, then drop `--dry-run` to push it. Pass the same `--members` you used when creating the VLAN. Re-run `get --host <host>` afterwards to confirm it's gone from facts too.

## Full command reference

```bash
python3 test-runner.py -h
```

* `get [--host H] [--dry-run] [--verbosity N]`: get facts/config, all hosts by default
* `create-vlan --host H --vlan V [--members M ...] [--description TEXT] [--dry-run] [--verbosity N]`
* `delete-vlan --host H --vlan V [--members M ...] [--dry-run] [--verbosity N]`

`--verbosity` raises Ansible's own verbosity (like repeating `-v`) if you need to debug a failure.
