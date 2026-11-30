---
layout: article
title: "Watching SENSE-O from the SiteRM Frontend"
date: 2026-11-30 09:30:00 -0600
summary: "SenseOMonitor compares what SiteRM has active with what SENSE-O reports, and warns when the driver, an instance, or an isAlias link disagrees. How to log in, what it checks, and how to read the output."
description: "How to give the SiteRM Frontend a read-only SENSE-O login, what SenseOMonitor checks, and how to read print-senseo."
author: SENSE team
category: guides
categories: [guides]
permalink: /blog/siterm-monitors-sense-o/
image:
  path: /assets/images/social/sense-social-card.png
  width: 1200
  height: 630
  alt: SENSE end-to-end network orchestration for science workflows
cover: /assets/images/blog/sense-o-monitor.svg
cover_alt: "Title card for Watching SENSE-O from the SiteRM Frontend"
cover_width: 1200
cover_height: 675
---
A SENSE service lives in two places. SENSE-O holds the instance and the model of every site. SiteRM holds the deltas it accepted and the configuration it applied. When the two disagree, the first sign is usually a user asking why a path is not up.

SenseOMonitor is a Frontend daemon that does the comparison for you. It logs in to SENSE-O with a read-only token, looks at what SiteRM has active, and raises a warning when SENSE-O tells a different story.

<!--more-->

## What it checks

The daemon runs every 10 minutes, once per orchestrator you logged in to.

| Check | What it looks at | How often |
|---|---|---|
| SiteRM driver | How SENSE-O sees the driver of your site: `UP`, `DEGRADED`, `DOWN`, `DISABLED` or `NOT REGISTERED`. It uses the driver's status, health, error count, the time of its last refresh, and how far the SENSE-O model of your site trails the newest SiteRM model. | every run |
| Instances | Every instance UUID found in SiteRM's active deltas is looked up in SENSE-O. An instance that is active here but missing, unknown, or in a failed state there is reported. | every run |
| Manifest | The all-hops manifest of each provisioned instance: ports, VLANs, MACs and addresses. | every 6 hours, or when the instance changes |
| isAlias and VLANs | Each isAlias link on your site's ports must be answered by the peer port, and both ports must share at least one VLAN. | hourly |

The monitor only reads. It never changes an instance and never fails the Frontend service. It also starts quiet: a finding becomes a SiteRM warning after five runs in a row, and it clears when it stops appearing, so a single slow answer from SENSE-O does not page anyone.

## Log in once

The login uses the Keycloak device flow with the public `sense-cli` client, the same flow as in [SENSE client discovery and scheduling]({{ '/blog/sense-client-discovery-and-scheduling/' | relative_url }}). No password or client secret is stored. On the Frontend:

```bash
siterm-sense-login login
```

The command prints a URL and a short code. Open the URL in a browser, sign in, and approve the code. To use a different orchestrator or realm, pass `--api-url` and `--issuer`. Both must be `https` URLs.

The access and refresh tokens are encrypted with a key derived from the Frontend's database password and stored in the SiteRM database. The monitor refreshes them on its own and stores the rotated refresh token. Two details to remember:

- If `MARIA_DB_PASSWORD` changes, the stored tokens can no longer be decrypted. The monitor raises an authentication warning, and you log in again.
- A new login for the same orchestrator replaces the old one.

Check or remove a login at any time:

```bash
siterm-sense-login status    # who is logged in, token age, last error; never prints tokens
siterm-sense-login logout    # revokes the refresh token, then deletes the login
```

The same login is available from the interactive `siterm-fe-helper` as `sense-login`. Without a stored login the monitor does nothing.

## Read the result

`siterm-fe-helper` has two commands for the stored results:

- `print-senseo` prints the logins, the driver state, and one block per instance.
- `print-senseo-full` adds the full manifest of each instance.

The values below are made up. The layout is what the command prints.

```text
sense-o.example.net: user alice, access token valid for 4 more min, updated 6 min ago, api https://sense-o.example.net:8443/StackV-web/restapi, issuer https://sense-o.example.net:8543/realms/StackV
--------------------------------------------------
sense-o.example.net SiteRM driver urn:ogf:network:example.org:2024: UP status PLUGGED, health HEALTHY, 0 errors
   orchestrator model version 2026-11-30T14:10:02, driver refreshed 2026-11-30T14:14:30
--------------------------------------------------
sense-o.example.net instance 3f1b2c4d-0000-4000-8000-000000000001: CREATE - READY, STABLE
   alias: demo-vlan
   requestor: alice
   provisioned: true
   request: guaranteedCapped 5000
   checked 3 min ago, manifest 41 min ago
```

Three things to look at first:

- **The driver line.** `DEGRADED` or `DOWN` means SENSE-O is not getting fresh models of your site. A new request will plan against stale data. The lines under it say which of status, health, refresh time, or model lag caused it.
- **`STABLE`.** An instance that is not stable is still changing or has a configuration problem. The state next to it says which.
- **`requestor`.** It tells you who asked for a path you did not expect to see on your hosts.

## Warnings and codes

Findings appear next to the other service warnings of the Frontend. Each has its own code, so an alert can match on it:

| Code | Meaning |
|---|---|
| `-124` `SENSEO_AUTH_FAILED` | The login is missing, expired, or cannot be decrypted. |
| `-125` `SENSEO_API_ERROR` | A request to SENSE-O failed. |
| `-126` `SENSEO_INSTANCE_MISMATCH` | An instance active in SiteRM is missing or unknown at SENSE-O. |
| `-127` `SENSEO_ISALIAS_MISMATCH` | A port's isAlias peer points somewhere else. |
| `-128` `SENSEO_ISALIAS_PORT_MISSING` | The isAlias peer is not in the SENSE-O model, or has no VLAN range. |
| `-129` `SENSEO_VLAN_NO_OVERLAP` | Two linked ports have no VLAN in common. |
| `-130` `SENSEO_DRIVER_DOWN` | The driver is down, unhealthy, not plugged in, or not refreshed. |
| `-131` `SENSEO_DRIVER_DISABLED` | The driver is disabled at SENSE-O. |
| `-132` `SENSEO_DRIVER_DEGRADED` | The driver has errors, or its model is behind. |

The isAlias check is the one that finds problems before a user does. A VLAN range changed on one side of a link, or a port renamed in a site configuration, shows up as a missing peer or an empty overlap long before the first request lands on it.

## Where the results are kept

Logins are in the `senseotokens` table and the latest result of each check is in `senseomonitor`. The database cleaner removes old results. Both tables are created when the Frontend starts, and nothing else in the schema changes.
