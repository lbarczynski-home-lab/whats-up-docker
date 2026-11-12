# What's Up Docker (WUD)

> Version: `9.6.0` | Image: `ghcr.io/getwud/wud:9.6.0` | Upstream: https://github.com/getwud/wud

Centralized multi-host Docker container update monitor for the homelab fleet, exposing an OIDC-protected web UI and HTTP Basic Auth REST API while dispatching update notifications across Discord, Home Assistant MQTT, and SMTP.

## Service Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://wud.intranet.xbhl.online` |
| **Primary Node** | `infrastructure.vm.xbhl.intranet` (`Proxmox VM`) |
| **Deploy Path** | `/opt/containers/whats-up-docker` |
| **Ingress Strategy** | `Direct` (Traefik `websecure` router `whats-up-docker-router` -> container port `3000` on external `proxy` network; `cloudflare-dns-strategy: "direct"`) |
| **Topology Archetype** | `Cluster Controller / Control Plane` |
| **Authentication** | Native Authelia OIDC (`wud` client, `REDIRECT=true`, admin group `Domain Power Users`) + native APR1 HTTP Basic Auth (`api` user for `/api/*`; no Traefik `forwardAuth` middleware) |
| **Ecosystem** | Gatus (`whats-up-docker.yaml` `/health` + container probe), Homepage (`whatsupdocker` widget + `whats-up-docker` container status), Authelia (`wud` confidential OIDC client), `home-lab/automations` (`triage-updates` `/api/containers` consumer), Home Assistant (`WUD_TRIGGER_MQTT_HA_*` MQTT discovery), WUD self-tracking (`wud.watch=true`) |

## Architecture & Communication

```mermaid
flowchart LR
  subgraph Consumers["Clients & Ecosystem"]
    Browser["Browser UI"]
    Authelia["Authelia OIDC (auth.xbhl.online)"]
    Automations["home-lab/automations (triage-updates)"]
    Homepage["Homepage Widget"]
    Gatus["Gatus (/health)"]
  end

  subgraph InfraVM["infrastructure.vm.xbhl.intranet"]
    Traefik["Traefik (proxy network)"]
    WUD["whats-up-docker (:3000)"]
    Store[("Docker Volume (store:/store)")]
    LocalSock["/var/run/docker.sock (ro)"]
  end

  subgraph WatchedFleet["Remote Docker Watchers"]
    ProxmoxVMs["5 Proxmox VMs (Docker TCP :2375)"]
    NASProxy["nas.srv.xbhl.intranet (docker-socket-proxy :2375)"]
  end

  subgraph Triggers["Notification Triggers"]
    Discord["Discord Webhook"]
    MQTT["Home Assistant MQTT"]
    SMTP["SMTP Mail"]
  end

  Browser -->|"HTTPS"| Traefik
  Automations -->|"Basic Auth (/api/containers)"| Traefik
  Homepage -->|"Basic Auth (/api)"| Traefik
  Gatus -->|"HTTPS (/health)"| Traefik
  Traefik -->|"HTTP :3000"| WUD
  WUD <-->|"OIDC Discovery & Token"| Authelia
  WUD --- Store
  WUD -->|"Unix Socket"| LocalSock
  WUD -->|"TCP :2375"| ProxmoxVMs
  WUD -->|"TCP :2375"| NASProxy
  WUD -->|"HTTPS Webhook"| Discord
  WUD -->|"mqtt://"| MQTT
  WUD -->|"SMTP / SMTPS"| SMTP
```

### Watched Docker Nodes

All 7 configured watchers in `src/envs/watchers/*.env` enforce strict opt-in label filtering (`WATCHALL="false"`, `WATCHBYDEFAULT="false"`), startup scans (`WATCHATSTART="true"`), real-time container event subscriptions (`WATCHEVENTS="true"`), and scheduled polling (`CRON="*/30 * * * *"`).

| Watcher Key | Target Node | Endpoint / Transport | Source File |
| :--- | :--- | :--- | :--- |
| `INFRASTRUCTURE` | `infrastructure.vm.xbhl.intranet` | Local read-only Unix socket (`/var/run/docker.sock:/var/run/docker.sock:ro`) | `src/envs/watchers/infrastructure.vm.xbhl.intranet.env` |
| `CLOUD` | `cloud.vm.xbhl.intranet` | Internal host Docker TCP `:2375` | `src/envs/watchers/cloud.vm.xbhl.intranet.env` |
| `CODE` | `code.vm.xbhl.intranet` | Internal host Docker TCP `:2375` | `src/envs/watchers/code.vm.xbhl.intranet.env` |
| `DNS` | `dns.vm.xbhl.intranet` | Internal host Docker TCP `:2375` | `src/envs/watchers/dns.vm.xbhl.intranet.env` |
| `HA` | `ha.vm.xbhl.intranet` | Internal host Docker TCP `:2375` | `src/envs/watchers/ha.vm.xbhl.intranet.env` |
| `MEDIA` | `media.vm.xbhl.intranet` | Internal host Docker TCP `:2375` | `src/envs/watchers/media.vm.xbhl.intranet.env` |
| `NAS` | `nas.srv.xbhl.intranet` | Read-only `home-lab/docker-socket-proxy` on TCP `:2375` | `src/envs/watchers/nas.srv.xbhl.intranet.env` |

> **Fleet Coverage Note**: `src/envs/watchers/` currently defines no watcher for `networking.vm.xbhl.intranet`.

### Notification Triggers & State Persistence

- **Discord (`src/envs/triggers/discord.env`)**: Posts update notifications via `WUD_TRIGGER_DISCORD_NOTIFICATIONS_URL`.
- **MQTT (`src/envs/triggers/mqtt.env`)**: Publishes Home Assistant MQTT discovery entities via `WUD_TRIGGER_MQTT_HA_{URL,USER,PASSWORD}` (`mqtt://${MQTT_HOSTNAME}`).
- **SMTP (`src/envs/triggers/smtp.env`)**: Sends one-shot update emails (`ONCE=true`, `THRESHOLD=all`, `FROM_NAME="What's Up Docker"`, `TO=barczynski.lukasz@gmail.com`, `TLS_VERIFY=true`).
- **State Volume**: Container state is persisted in the local Docker named volume `store` mounted at `/store`.

## Required GitLab CI/CD Variables

`.gitlab-ci.yml` includes `home-lab/automations/docker-compose-service-deployment` and overrides `setup:generate-build-artifacts` to copy `src/envs/` into `$BUILD_ARTIFACTS_DIR/envs` and inject secrets via `sed -i`.

| Variable | Scope | Purpose |
| :--- | :--- | :--- |
| `SSH_USER` | Group-inherited | SSH login user for `infrastructure.vm.xbhl.intranet` deployment |
| `SSH_PRIVATE_KEY` | Group-inherited | SSH private key for `infrastructure.vm.xbhl.intranet` deployment |
| `CLOUDFLARE_ZONE_ID` | Group-inherited | Cloudflare zone ID for `wud.intranet.xbhl.online` DNS management |
| `CLOUDFLARE_DNS_API_TOKEN` | Group-inherited | Cloudflare API token for DNS record provisioning |
| `SMTP_HOST` | Group-inherited | Injected into `WUD_TRIGGER_SMTP_MAIL_HOST` (`envs/triggers/smtp.env`) |
| `SMTP_PORT` | Group-inherited | Injected into `WUD_TRIGGER_SMTP_MAIL_PORT`; sets `WUD_TRIGGER_SMTP_MAIL_TLS_ENABLED=true` when `465`, else `false` |
| `SMTP_USERNAME` | Group-inherited | Injected into `WUD_TRIGGER_SMTP_MAIL_USER` (`envs/triggers/smtp.env`) |
| `SMTP_PASSWORD` | Group-inherited | Injected into `WUD_TRIGGER_SMTP_MAIL_PASS` (`envs/triggers/smtp.env`) |
| `SMTP_FROM` | Group-inherited | Injected into `WUD_TRIGGER_SMTP_MAIL_FROM_ADDRESS` (`envs/triggers/smtp.env`) |
| `WUD_OAUTH_CLIENT_SECRET` | Project-scoped (masked) | Injected into `WUD_AUTH_OIDC_AUTHELIA_CLIENTSECRET` (`envs/auth/authelia.env`) |
| `DISCORD_NOTIFICATIONS_CHANNEL_WEBHOOK_URL` | Project-scoped (masked) | Injected into `WUD_TRIGGER_DISCORD_NOTIFICATIONS_URL` (`envs/triggers/discord.env`) |
| `MQTT_HOSTNAME` | Project-scoped | Prefixed with `mqtt://` and injected into `WUD_TRIGGER_MQTT_HA_URL` (`envs/triggers/mqtt.env`) |
| `MQTT_USERNAME` | Project-scoped | Injected into `WUD_TRIGGER_MQTT_HA_USER` (`envs/triggers/mqtt.env`) |
| `MQTT_PASSWORD` | Project-scoped (masked) | Injected into `WUD_TRIGGER_MQTT_HA_PASSWORD` (`envs/triggers/mqtt.env`) |

*Note: `src/envs/auth/basic.env` commits static `WUD_AUTH_BASIC_API_USER=api` and `$$`-escaped APR1 `WUD_AUTH_BASIC_API_HASH` directly in Git rather than injecting via CI.*

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Standard (tracked via `wud.link.template`); watcher, trigger, and auth configuration schemas documented at https://getwud.app/.
- **Version & Flavor Constraints**: Pure SemVer tags (`^\d+\.\d+\.\d+$$`) on `ghcr.io/getwud/wud` (no `v` prefix on image or GitHub Release tags); image must retain `/bin/sh` and `wget` for the `/health` container healthcheck.
- **Intentional Choices (Do Not Propose)**: Strict opt-in label watching (`WATCHALL="false"` and `WATCHBYDEFAULT="false"` across all `src/envs/watchers/*.env`); dual native auth (`authelia.env` OIDC with `REDIRECT=true` plus `basic.env` `api` user) without Traefik `forwardAuth` middleware so `/api/containers` (`triage-updates`, Homepage) and `/health` (Gatus) remain reachable; read-only monitoring with zero `WUD_TRIGGER_DOCKER_*` auto-update triggers; remote watchers poll intranet TCP `:2375` directly (`docker-socket-proxy` on `nas.srv.xbhl.intranet` and host Docker TCP on Proxmox VMs) rather than mTLS.
- **Upgrade & CI Gotchas**: Deployment identifiers retain legacy `whats-up-docker` (`service-name`, `container-name`, `/opt/containers/whats-up-docker`, compose service key, Homepage/Gatus container refs) despite repo/domain slug `wud`; `WUD_AUTH_BASIC_API_HASH` in `src/envs/auth/basic.env` requires APR1 (`$apr1$`) format with `$$`-escaped dollar signs (`$$apr1$$...`) for Docker Compose `env_file` parsing; `.gitlab-ci.yml` overrides `setup:generate-build-artifacts` `script:` with non-fail-fast bare `${VAR}` `sed -i` replacements (prepending `mqtt://` to `MQTT_HOSTNAME` and setting `WUD_TRIGGER_SMTP_MAIL_TLS_ENABLED=true` only when `SMTP_PORT == "465"`); any added or removed `src/envs/**/*.env` file must be synced in `src/docker-compose.yml` `env_file`, and state must stay in named volume `store:/store` (`delete-existing-container-files: true`).
