# Projects on this server

> **The one place that names every project.** Each project's own repo describes only itself and links here for the rest, so the projects never have to know about each other.
> Update this file whenever a project joins, leaves, or changes something in the tables below (a name, a port, a bucket, a way in).
> **Current as of 2026-12-03** (after the edge cutover; HarmonySmiles' Stage 0b stack built, not yet deployed).

## 1. Who is where

| | **edge** (this repo) | **UrConnections** | **FreuTransfer** | **HarmonySmiles** |
|---|---|---|---|---|
| Status | live since 2026-12-03 | live (v2 since 2026-10-27) | live (since 2026-11) | **not deployed yet**: its Stage 0b stack is built (repo `compose.prod.yml`); the server steps are next |
| Repo | `aelshafey-server` | `UrConnection` | `FreuTransfer` | `HarmonySmiles` |
| Address | (all hostnames below) | https://urconnections.aelshafey.com | https://freutransfer.aelshafey.com | https://harmonysmiles.aelshafey.com (once deployed) |
| Folder on the server | `~/apps/edge` | `~/apps/urconnections` | `~/apps/freutransfer` | `~/apps/harmonysmiles` |
| Compose project | `edge` | `urconnections-prod` | `freutransfer-prod` | `harmonysmiles-prod` |
| Way in | owns 80/443 | **behind the edge** | **its own Cloudflare Tunnel** (outbound) | **behind the edge** |
| DNS (Cloudflare) | — | `A urconnections → 15.235.241.21`, grey cloud | proxied record created by the tunnel | `A harmonysmiles → 15.235.241.21`, grey cloud (to create) |
| Published ports | **80, 443, 443/udp** (the only ones) | none | none | none (rule) |
| Network to the edge | joins every `edge-<project>` | `edge-urconnections`, alias `urconnections-gateway` | — | `edge-harmonysmiles`, alias `harmonysmiles-gateway` |
| Gateway (inside the project) | — | Caddy `gateway` :80 (`Caddyfile`: routes, CSP, headers) | nginx `web` :8080 (routing + headers) | Caddy `gateway` :80 (`docker/gateway/Caddyfile`: `/api/*`, static `frontend/`, CSP, headers) |
| HTTPS / certificates | Let's Encrypt, volume `edge_caddy_data` | by the edge | by Cloudflare | by the edge |
| Visitor IP reaches the app as | — | `X-Forwarded-For`, **2 hops** (`trust proxy` 2) | `CF-Connecting-IP` | `X-Forwarded-For`, **2 hops** (`TRUST_PROXY_HOPS=2`; live check pending) |

## 2. Deploys, images, backups, monitoring

| | UrConnections | FreuTransfer | edge | HarmonySmiles |
|---|---|---|---|---|
| Release | PR `dev` → `main` | PR `dev` → `main` | push to `main` (Validate check), then `git pull` + reload by hand | PR `dev` → `main` |
| Deploy | GitHub Actions, **automatic** (environment `staging`) | GitHub Actions, **waits for the owner's approval** (environment `production`) | by hand | **by hand** on the server: `sh scripts/deploy.sh <commit>` (no Actions deploy yet) |
| Server script | `scripts/deploy.sh` (forced command of its deploy key) | `scripts/deploy.sh` (forced command of its deploy key) | — | `scripts/deploy.sh` (run by hand; no deploy key) |
| Deploy key line in `~/.ssh/authorized_keys` | `command="sh /home/ubuntu/apps/urconnections/scripts/deploy.sh",restrict … github-actions-deploy@urconnections` | `command="sh /home/ubuntu/apps/freutransfer/scripts/deploy.sh",restrict … freutransfer-deploy` | — | — |
| Deploy lock | `/tmp/urconnections-deploy.lock` | `/tmp/freutransfer-deploy.lock` | — | `/tmp/harmonysmiles-deploy.lock` |
| Images (GHCR, tag = commit) | `ghcr.io/abdelrahman-elshafey/urconnections-{api,web}` | `ghcr.io/abdelrahman-elshafey/freutransfer-{api,migrate,web}` | `caddy:2.11-alpine` (Docker Hub) | built **on the server**: local `harmonysmiles-api:<commit>` (no GHCR) |
| Old-image cleanup | its own images only (keeps current + previous commit) | its own images only | — | its own images only (keeps current + previous commit) |
| Database | Postgres 18 (`postgres:18-alpine`), volume `urconnections-prod_pgdata` | Postgres 18.6, volume `freutransfer-prod_pgdata` | — | Postgres 18 (`postgres:18-alpine`), volume `harmonysmiles-prod_pgdata`; the API uses its own role `harmonysmiles_app` |
| Files | Garage (avatars), volume `urconnections-prod_garage` | — | — | — |
| Local backups | `backup` service: dump at start + every 24 h, 14 days, volume `urconnections-prod_backups` | `backup` service: every 24 h, 14 days, volume `freutransfer-prod_backups` | — (config is in git; certificates re-issue if lost) | `backup` service: dump at start + every 24 h, 14 days, volume `harmonysmiles-prod_backups` |
| Off-site (Cloudflare R2) | bucket `urconnections-backups` (dumps + `storage/` avatars), every 6 h, 30 days | bucket `freutransfer-backups`, every 6 h, 30 days | — | bucket `harmonysmiles-backups`, every 6 h, 30 days (bucket to create) |
| R2 keys | scoped to its own bucket | scoped to its own bucket | — | scoped to its own bucket |
| Monitoring | UptimeRobot on `/api/health` every 5 min | GitHub workflow **Monitor**, daily 07:00 UTC (site, data, backup age) | the projects' monitors go through it | planned: UptimeRobot on `/api/health/db` |
| Health URL | `/api/health` → `{"ok":true,"db":"up"}` | `/health` → `{"status":"ok"}` | — | `/api/health` → `{"status":"ok"}`, `/api/health/db` → `{"status":"ok","db":"up"}` |
| Rollback | re-run an older Deploy run (or `sh scripts/deploy.sh <commit>`) | re-run an older run | `git checkout <commit> -- caddy/` + reload | `sh scripts/deploy.sh <older commit>` |

## 3. Names every project must keep unique

Docker and the server have one namespace for all projects. A clash here is how one project breaks another:

| Thing | Pattern | Taken |
|---|---|---|
| Compose project (`name:`) | `<project>-prod` | `edge`, `urconnections-prod`, `freutransfer-prod`, `harmonysmiles-prod` |
| Folder | `~/apps/<project>` | `edge`, `urconnections`, `freutransfer`, `harmonysmiles` |
| Edge network + gateway alias | `edge-<project>` + `<project>-gateway` | `edge-urconnections` + `urconnections-gateway`, `edge-harmonysmiles` + `harmonysmiles-gateway` |
| Deploy lock | `/tmp/<project>-deploy.lock` | urconnections, freutransfer, harmonysmiles |
| Images | `<project>-<part>` | `urconnections-*`, `freutransfer-*` (GHCR); `harmonysmiles-api` (built on the server) |
| R2 bucket + key | `<project>-backups`, key scoped to it | `urconnections-backups`, `freutransfer-backups`, `harmonysmiles-backups` |
| Subdomain | `<project>.aelshafey.com` | urconnections, freutransfer, harmonysmiles |

**Rules every project follows** (the edge README has the how-to):
- **No published ports.** Only the edge has `ports:`. Docker bypasses ufw, so a published port is open to the internet.
- **Nothing global in a deploy.** A deploy touches only its own compose project: no `docker system/image/network prune`, no `docker compose down` of anything else, no edits to shared files (`/etc/docker/daemon.json`, `authorized_keys` lines of other projects). Server-wide cleanup is done by hand (edge README).
- **Own backups.** Each project has its own `backup` + `offsite` services and its own R2 bucket and key. Never add one project's database to another project's backup job.
- **Visitor IP.** Behind the edge: trust the edge from private ranges in the gateway and count **2** hops in the app. Through a tunnel: read `CF-Connecting-IP`.
- **Logs** are capped server-wide by `/etc/docker/daemon.json` (10 MB × 3 per container, setup doc §7); a project may set its own `logging:` too (FreuTransfer does).

## 4. On the owner's PC (development)

All projects run on one Windows PC, so their local ports must not clash either. Port 5432 is a native Windows PostgreSQL service.

| Port (127.0.0.1) | Used by |
|---|---|
| 5432 | native PostgreSQL (Windows service), no project |
| 5433 | UrConnections dev Postgres |
| 5434 | FreuTransfer dev Postgres |
| 5435 | HarmonySmiles dev Postgres (moved from 5434 on 2026-12-03) |
| 1025 / 8025 | UrConnections Mailpit (SMTP / inbox) |
| 3900 / 3902 | UrConnections Garage (S3 API / website) |
| 3000 | the dev API of UrConnections, FreuTransfer and HarmonySmiles (one at a time) |
| 5173 / 4173 | Vite dev / preview (UrConnections uses `strictPort`; FreuTransfer's Vite uses the default too) |
| 8080 | FreuTransfer `compose.local.yml` |
| 80 / 443 | UrConnections `npm run prod:up` (its local edge) |
| 8443 | HarmonySmiles production stack on the PC (its `local-edge`, https://localhost:8443) |

Note: UrConnections' `npm run stop:dev` stops **any** Node process on 3000/5173/4173, including another project's dev server.

## 5. Open points between projects

| # | Point | Where to fix |
|---|---|---|
| 1 | FreuTransfer's current docs still say UrConnections' Caddy owns 80/443 (`CLAUDE.md`, `docs/deploy.md`) and point to "UrConnections' runbook" for `daemon.json`. ADR 0004 stays as the record of why the tunnel was chosen. | FreuTransfer docs: the edge owns 80/443; the server runbook is this repo. |
| 2 | Dev API port 3000 (and Vite 5173) shared by all projects. Fine one project at a time. | Only if running two at once becomes normal: give each its own ports. |
