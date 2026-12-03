# aelshafey-server

The configuration of my own VPS (OVH, `15.235.241.21`) and its front door for every project under `aelshafey.com`.
The server and the domain belong to no project; each project runs as its own independent Docker stack.

```
VPS
├── ~/apps/edge             this repo: Caddy on 80/443, HTTPS + "hostname → project gateway"
├── ~/apps/urconnections    UrConnection's stack: no published ports; its gateway joins edge-urconnections
└── ~/apps/<project>        every next project, same pattern
```

- **[docs/SERVER_SETUP.md](docs/SERVER_SETUP.md)**: how the server itself is built (domain, DNS, SSH, firewall, updates, Docker, the edge), with the commands and the *why* of each step. Runbook for rebuilding it from scratch.
- **[docs/CUTOVER.md](docs/CUTOVER.md)**: the one-time move of the front door out of UrConnection (December 2026), with its rollback plan.

## The rule

**The edge knows only hostnames, and one gateway per hostname.** Everything project-specific (paths like `/api`, the CSP and other security headers, compression, caching) stays in the project's own gateway, so a project can change it without touching this repo. The edge adds only what belongs with HTTPS: certificates, the `http://` → `https://` redirect, HSTS, and dropping the `Server` header (the `https_defaults` snippet in [caddy/Caddyfile](caddy/Caddyfile)).

```
visitor ──https──▶ edge (this repo) ──http, inside Docker──▶ <project>-gateway:80 ──▶ the project's services
```

Each project gets **its own Docker network** (`edge-<project>`) that only the edge and that project's gateway join. Projects can't reach each other, and a gateway that trusts "private IPs" to report the visitor's address effectively trusts only the edge.

## Files

| File | What it is |
|---|---|
| [compose.yml](compose.yml) | One `caddy` service: the only published ports on the server (80, 443, 443/udp), certificate volumes, one network per project |
| [caddy/Caddyfile](caddy/Caddyfile) | Global options (ACME email), the `https_defaults` snippet, then `import sites/*.caddy` |
| [caddy/sites/](caddy/sites/) | One file per hostname: `import https_defaults` + `reverse_proxy <project>-gateway:80` |
| `.env` (gitignored) | `ACME_EMAIL`; template [.env.example](.env.example) |

## Day to day (on the server, in `~/apps/edge`)

```bash
git pull                                                          # get the latest config
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile   # apply it, no downtime
docker compose logs -f caddy                                      # certificates, errors
docker compose ps
```

**A reload never takes the sites down.** Caddy builds the new config next to the running one and switches only if it is valid. If the new config is broken (a typo, a bad directive), `caddy reload` prints the error and the **old config keeps running**. Fix the file and reload again. (A full `docker compose restart` with a broken config would leave Caddy unable to start, so always try a reload first.)

Check a change before applying it:
```bash
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

The `caddy` folder is mounted as a folder, not file by file, so `git pull` + reload is enough. (A single-file mount would keep showing the container the old file after `git pull`: see "single-file mounts" in the setup doc.)

## Adding a project

1. **Memory first.** The VPS has 4 GB. `docker stats --no-stream` shows what each container uses; leave room for the new stack (each Postgres alone is ~50–100 MB).
2. **DNS**: Cloudflare → `aelshafey.com` → DNS → an `A` record `<name>` → `15.235.241.21`, proxy off (grey cloud). Check: `nslookup <name>.aelshafey.com 1.1.1.1`.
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
   Why the extra `network connect`: a running container can't pick up a new network from a reload, and `docker compose up -d` would recreate Caddy (a second or two of downtime for every site). Connecting live and also writing it in `compose.yml` means the next planned `up -d` simply finds everything as the file says.
6. **Check**: `curl -sI https://<name>.aelshafey.com/` → `HTTP/2 200` (or the app's answer), `strict-transport-security` present, `server` absent. The first request may take a few seconds while Caddy gets the certificate.

## Removing a project

Delete its site file and reload; remove its network from `compose.yml`; then `docker network disconnect edge-<project> edge-caddy-1` and, once its stack is down, `docker network rm edge-<project>`.
