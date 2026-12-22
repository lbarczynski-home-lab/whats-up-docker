# What's Up Docker (WUD)

> Version: `9.11.0` | Image: `ghcr.io/getwud/wud:9.11.0` | Upstream: https://github.com/getwud/wud

Centralized multi-host Docker image update monitor for the homelab fleet, serving an OIDC-protected web UI, an HTTP Basic Auth API for automation, and multi-channel update notifications.

## Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://wud.intranet.xbhl.online` |
| **Node** | `infrastructure.vm.xbhl.intranet` |
| **Ingress** | Direct intranet HTTPS via Traefik (`proxy` network, port `3000`) |
| **Authentication** | Native Authelia OIDC (`Domain Power Users`) + APR1 HTTP Basic Auth (`api` user) |
| **Ecosystem** | Gatus (`/health`), Homepage widget, Authelia OIDC, `triage-updates` API consumer, Home Assistant MQTT |

## Architecture & Key Decisions

```mermaid
flowchart LR
  Clients["Browser / Homepage / triage-updates / Gatus"] -->|"HTTPS"| Traefik["Traefik"] -->|"HTTP :3000"| WUD["What's Up Docker"]
  WUD <-->|"OIDC"| Authelia["Authelia"]
  WUD -->|"Socket / TCP :2375"| Fleet["7 Watched Docker Hosts (Local + 5 VMs + NAS Socket Proxy)"]
  WUD -->|"Webhook / MQTT / SMTP"| Channels["Discord / Home Assistant / Mail"]
```

- **Opt-In Multi-Host Polling**: Monitors only containers explicitly labeled `wud.watch=true` across 7 watched Docker hosts (local read-only socket on `infrastructure`, 5 remote Proxmox VMs on internal TCP `:2375`, and `nas.srv.xbhl.intranet` via `docker-socket-proxy`; `networking.vm.xbhl.intranet` has no watcher yet).
- **Dual Native Authentication**: Pairs native Authelia OIDC auto-redirect for browser SSO with committed APR1 HTTP Basic Auth (`api` user) and omits Traefik `forwardAuth` middleware so `/api/containers` (`home-lab/automations` `triage-updates`, Homepage) and `/health` (Gatus) stay reachable; browser sessions are signed with a persistent `WUD_AUTH_SESSION_SECRET` so logins survive container recreation and upgrades.
- **Read-Only Alert Fan-Out**: Dispatches release notifications to Discord webhooks, Home Assistant MQTT discovery, and one-shot SMTP mail with zero Docker auto-update triggers, keeping upgrades strictly GitOps-driven.
- **Registry Allow-Listing & UI Defaults**: Restricts default anonymous registry polling via `WUD_REGISTRY_DEFAULTS` (`hub,ghcr,lscr,quay,gcr,ecr`) and sets the web UI default page size to `50` items (`WUD_SERVER_UI_ITEMSPERPAGE`).

### External Credentials

- `DISCORD_NOTIFICATIONS_CHANNEL_WEBHOOK_URL`: Discord channel webhook URL for container update alerts.
- `MQTT_HOSTNAME`, `MQTT_USERNAME`, `MQTT_PASSWORD`: Home Assistant MQTT broker address and credentials for update entity discovery.

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Official `ghcr.io/getwud/wud` image (tracked via `wud.link.template`); watcher, trigger, and auth schemas at https://getwud.app/.
- **Version & Flavor Constraints**: Pure SemVer tags without a `v` prefix (`^\d+\.\d+\.\d+$$`); image must retain `/bin/sh` and `wget` for the `/health` probe.
- **Intentional Choices (Do Not Propose)**: Opt-in `wud.watch=true` label filtering with zero Docker auto-update triggers; no Traefik `forwardAuth` middleware; intranet TCP `:2375` polling across remote hosts (`networking.vm.xbhl.intranet` intentionally omitted until onboarded).
- **Upgrade & CI Gotchas**: Legacy `whats-up-docker` service, container, and router identifiers are retained despite the `wud` slug; APR1 hashes in `src/envs/auth/basic.env` require `$$apr1$$` escaping, and added/removed `src/envs/**/*.env` files must match `src/docker-compose.yml` `env_file`.
