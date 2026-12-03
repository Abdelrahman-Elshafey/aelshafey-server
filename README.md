# aelshafey-server

The configuration of my own VPS (OVH, `15.235.241.21`) and its front door for every project under `aelshafey.com`.
The server and the domain belong to no project; each project runs as its own independent Docker stack.

```
VPS
├── ~/apps/edge             this repo: Caddy on 80/443, HTTPS + "hostname → project gateway"
├── ~/apps/urconnections    UrConnection's stack: no published ports; its gateway joins edge-urconnections
├── ~/apps/freutransfer     FreuTransfer's stack: no published ports; reaches the internet through its own
│                           Cloudflare Tunnel (outbound), so the edge is not in its path
├── ~/apps/harmonysmiles    HarmonySmiles' stack: no published ports; its gateway joins edge-harmonysmiles
└── ~/apps/<project>        every next project: behind the edge (default) or its own tunnel
```

- **[docs/PROJECTS.md](docs/PROJECTS.md)**: **every project on the server** in one place: addresses, folders, compose projects, ways in, networks, deploys, images, backups, monitoring, the names each must keep unique, the ports on the PC, and open points between projects. The only file that names them all.
- **[docs/SERVER_SETUP.md](docs/SERVER_SETUP.md)**: how the server itself is built (domain, DNS, SSH, firewall, updates, Docker, the edge), with the commands and the *why* of each step. Runbook for rebuilding it from scratch.
- **[docs/CUTOVER.md](docs/CUTOVER.md)**: the one-time move of the front door out of UrConnection, **done 2026-12-03** (kept as the record and as a pattern).

## The rule

**The edge knows only hostnames, and one gateway per hostname.** Everything project-specific (paths like `/api`, the CSP and other security headers, compression, caching) stays in the project's own gateway, so a project can change it without touching this repo. The edge adds only what belongs with HTTPS: certificates, the `http://` → `https://` redirect, HSTS, and dropping the `Server` header (the `https_defaults` snippet in [caddy/Caddyfile](caddy/Caddyfile)).

```
visitor ──https──▶ edge (this repo) ──http, inside Docker──▶ <project>-gateway:80 ──▶ the project's services
```

Each project gets **its own Docker network** (`edge-<project>`) that only the edge and that project's gateway join. Projects can't reach each other, and a gateway that trusts "private IPs" to report the visitor's address effectively trusts only the edge.

## Two ways in

Every project keeps the same rule, **no published ports**, and reaches visitors in one of two ways:

| | Behind the edge (default) | Its own Cloudflare Tunnel |
|---|---|---|
| Used by | UrConnections, HarmonySmiles | FreuTransfer (since 2026-11, chosen while UrConnections still held 80/443) |
| How | DNS `A` record → the VPS (grey cloud); the edge does HTTPS and forwards to `<project>-gateway:80` | A `cloudflared` container in the project dials **out** to Cloudflare; DNS is a proxied record Cloudflare creates for the tunnel; HTTPS ends at Cloudflare |
| This repo | a network in `compose.yml` + a site file | nothing |
| Visitor IP | `X-Forwarded-For`, 2 hops (edge + gateway) | `CF-Connecting-IP` from Cloudflare |
| If Cloudflare is down | site still up (Cloudflare only answers DNS) | site down (Cloudflare is in the request path) |
| Gives | own certificates, no third party in the request path | hidden server IP, Cloudflare's DDoS protection, no certificates to run |

Both are fine; the edge is the default because it keeps the request path on hardware you control. Moving a project from one to the other is that project's own change (its repo, its stage), plus a site file here when it joins the edge.

## Files

| File | What it is |
|---|---|
| [compose.yml](compose.yml) | One `caddy` service: the only published ports on the server (80, 443, 443/udp), certificate volumes, one network per project |
| [caddy/Caddyfile](caddy/Caddyfile) | Global options (ACME email), the `https_defaults` snippet, then `import sites/*.caddy` |
| [caddy/sites/](caddy/sites/) | One file per hostname: `import https_defaults` + `reverse_proxy <project>-gateway:80` |
| `.env` (gitignored) | `ACME_EMAIL`; template [.env.example](.env.example) |

## Day to day (on the server, in `~/apps/edge`)

Push a change first and wait for the **Validate** check on GitHub to be green ([.github/workflows/validate.yml](.github/workflows/validate.yml): `docker compose config` + `caddy validate`). Only then pull it on the server.

```bash
git pull                                                          # get the latest config
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile   # apply it, no downtime
docker compose logs -f caddy                                      # certificates, errors
docker compose ps
```

**A reload never takes the sites down.** Caddy builds the new config next to the running one and switches only if it is valid. If the new config is broken (a typo, a bad directive), `caddy reload` prints the error and the **old config keeps running**. Fix the file and reload again.

**But never leave a config that failed to reload on the server.** The broken file is still on disk, and the next restart (a reboot, a Docker update, `docker compose restart`) loads it: Caddy can't start and **every site is down**. Fix it at once, or go back: `git checkout <last good commit> -- caddy/` and reload.

Check a change before applying it:
```bash
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

The `caddy` folder is mounted as a folder, not file by file, so `git pull` + reload is enough. (A single-file mount would keep showing the container the old file after `git pull`: see "single-file mounts" in the setup doc.)

## Adding a project

1. **Memory first.** The VPS has 4 GB. `docker stats --no-stream` shows what each container uses; leave room for the new stack (each Postgres alone is ~50–100 MB).
2. **DNS**: Cloudflare → `aelshafey.com` → DNS → an `A` record `<name>` → `15.235.241.21`, proxy off (grey cloud). Check: `nslookup <name>.aelshafey.com 1.1.1.1`. **Before step 5's reload**: the reload makes Caddy ask for the certificate at once, and without the record that try fails (NXDOMAIN) and may hang (see step 6).
3. **Network**, once, on the server: `docker network create edge-<project>`.
4. **The project's stack** publishes **no** ports. Its gateway (a Caddy or nginx listening on plain HTTP :80) joins two networks: the project's own default network, and `edge-<project>` (declared `external: true`) with a unique alias `<project>-gateway`. The alias must be unique on the whole server: the edge is on every project's network, and two gateways both called `gateway` would be ambiguous to it. Nothing else of the project joins `edge-<project>`. If the project needs the visitor's IP: its gateway trusts the edge (`trusted_proxies static private_ranges` in Caddy) and its app counts **2** proxy hops (edge + gateway).
5. **This repo**: add the network to `compose.yml` (under the service's `networks:` and under the top-level `networks:` with `external: true`), and a site file `caddy/sites/<project>.caddy`:
   ```
   <name>.aelshafey.com {
   	import https_defaults
   	reverse_proxy <project>-gateway:80
   }
   ```
   Commit, push, then on the server:
   ```bash
   cd ~/apps/edge && git pull
   docker network connect edge-<project> edge-caddy-1                  # join the new network live, no restart
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile   # serve the new hostname
   ```
   Why the extra `network connect`: a running container can't pick up a new network from a reload, and `docker compose up -d` recreates Caddy (a second or two of downtime for every site). Connecting live serves the new site at once; writing it in `compose.yml` keeps the file true, so a reboot or a later recreate attaches the network by itself. Because `compose.yml` changed, the next `docker compose up -d` **will** recreate Caddy once: run it at a quiet moment (or leave it, the live connection already works).
6. **Check**: `curl -sI https://<name>.aelshafey.com/` → `HTTP/2 200` (or the app's answer), `strict-transport-security` present, `server` absent. The first request may take a few seconds while Caddy gets the certificate. If HTTPS fails the handshake: `docker logs edge-caddy-1 2>&1 | grep -i <name> | tail`; for NXDOMAIN, or a `trying to solve challenge` with no result after it, check the DNS, then `docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --force` (a plain reload of an unchanged config does nothing; `--force` starts a new attempt; graceful, the other sites keep serving). Happened when HarmonySmiles joined (2026-12-03).

## Server-wide cleanup (by hand, now and then)

No project's deploy may clean up anything that isn't its own: the server is shared, and a global `docker image prune -a` in one project's deploy would delete other projects' rollback images. Each deploy removes only its own older images. What's left (old base images after updates, dangling layers) is cleaned here, by hand, when `df -h /` shows the disk filling:
```bash
docker system df                 # what uses the disk
docker image prune               # dangling images only (no tag, no container): safe for every project
docker image prune -a --filter "until=720h"   # also unused tagged images older than 30 days: rollbacks then download again
```
Never `docker system prune` or `docker network prune` (next section).

## When the edge won't start

The edge joins every network listed in `compose.yml`, and Docker refuses to start a container whose network is missing. One missing network = **every site down**, not just that project's.
- **Never** run `docker network prune` or `docker system prune` on this server: with a stack stopped, they would delete its `edge-<project>` network.
- Recovery: `docker compose logs caddy` / `docker compose up -d` names the missing network. Create it again (`docker network create edge-<project>`), then `docker compose up -d --force-recreate` (a container still points at the old network's id, so it must be recreated). Then restart that project's gateway, so it joins the new network too.

## Removing a project

Delete its site file and reload; remove its network from `compose.yml`; then `docker network disconnect edge-<project> edge-caddy-1` and, once its stack is down, `docker network rm edge-<project>`.
