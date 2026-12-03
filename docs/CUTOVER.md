# Cutover: the front door moves out of UrConnections (December 2026)

> **Done 2026-12-03.** Release `bce7c56` (UrConnection PR #43) deployed with the old Caddy still serving; switch at about 13:10 UTC, a few seconds of downtime. Checked: `/api/health` through the edge, HTTP/2 200, CSP from the gateway, HSTS from the edge, no `Server` header, `http://` → 308, the **same** certificate (Let's Encrypt YE2, until 2027-01-17: copied, not re-issued), sign-in, the client IP stored for a new session = the owner's real IP, FreuTransfer `/health` unchanged. Before it: the server was updated and rebooted, and every container of both projects came back by itself.
> **Still open:** from about 2026-12-10 the "Afterwards" cleanup below; around 2026-12-20 the edge's first own renewal (Caddy's renewal window opens 2026-12-17): `docker compose logs caddy | grep -i "certificate obtained"`.

**Before:** UrConnections' `compose.prod.yml` ran the Caddy that owned ports 80/443 for the whole server (service `caddy`, certificates in the volume `urconnections-prod_caddy_data`).
**After:** this repo's edge owns 80/443; UrConnections publishes no ports, and its `gateway` joins `edge-urconnections`.
**Downtime:** a few seconds (step 7). The new UrConnections version deploys with **no** downtime, because the old `caddy` container keeps running until it is stopped by hand.

Read it to the end, rollback included, before starting.

## Why the old Caddy keeps serving during the deploy

When a service disappears from a compose file, `docker compose up` doesn't remove its container: it becomes an **orphan** (compose prints "Found orphan containers") and keeps running. So after the release deploy, the old `caddy` still holds 80/443 and still proxies to `api` and `web` (same network, same service names), and the deploy's smoke test passes through it. Its Caddyfile is also still the old one: a single-file mount keeps the old file until the container restarts. The switch is then one short manual step: stop the old container, start the edge.

## Before the day

- [ ] This repo on GitHub, **public** (it holds no secrets: the ACME email is in the gitignored `.env`), so the server can clone it over https without a key.
- [ ] UrConnections' Stage 18 PR merged into `dev`. Do **not** release (dev → main) yet: the release is step 4, and steps 4 to 7 must happen together (next section).
- [ ] FreuTransfer is not affected: it publishes no ports and reaches the internet through its own Cloudflare Tunnel, so it never passes through 80/443. Don't run its deploy during the cutover anyway (one change at a time). Its health now, to compare after: `curl -s https://freutransfer.aelshafey.com/health`
- [ ] On the server, the volume name (expected `urconnections-prod_caddy_data`):
  ```bash
  docker volume ls | grep caddy
  ```

## The cutover (one SSH session)

> **Keep steps 4 → 7 to a few minutes, in one sitting.** Between the release deploy and the switch, the old `caddy` serves the site only because it still has the old Caddyfile in memory. If it restarts for any reason (a crash, a reboot, a Docker package update from unattended-upgrades restarting all containers), it reads the *new* Caddyfile: plain HTTP on `:80`, no certificates, **HTTPS down**. If that happens, don't debug it: do step 7 at once (the edge is the fix).

**1. Backup, and note the commit to roll back to.**
```bash
cd ~/apps/urconnections
dc exec backup sh /backup.sh once
git rev-parse HEAD | tee ~/pre-edge-commit.txt
```

**2. The edge, created but not started** (80/443 are still taken). `docker compose create` makes the container and its volumes (with compose's labels) without starting anything.
```bash
docker network create edge-urconnections
cd ~/apps && git clone https://github.com/Abdelrahman-Elshafey/aelshafey-server.git edge
cd edge
umask 077 && cp .env.example .env && nano .env      # ACME_EMAIL=<your address>
docker compose create
```

**3. Copy the certificates** instead of issuing new ones (Let's Encrypt has rate limits, and a copy keeps the ACME account). Copy, never move: the old volume is the rollback.
```bash
docker run --rm -v urconnections-prod_caddy_data:/from:ro -v edge_caddy_data:/to alpine   sh -c 'cp -a /from/. /to/ && rm -rf /to/caddy/locks'   # locks belong to the running old Caddy, not to the copy
docker run --rm -v edge_caddy_data:/d alpine find /d/caddy/certificates -name '*.crt'
# → .../urconnections.aelshafey.com/urconnections.aelshafey.com.crt
```

**4. Release UrConnections**: on GitHub, the PR dev → main, merge. The Deploy workflow runs `scripts/deploy.sh` (it would also create `edge-urconnections` if step 2 had been skipped): the new `gateway` starts (no ports, on `edge-urconnections`), the old `caddy` keeps serving, and the smoke test passes through it. Wait for the run to be green.
```bash
cd ~/apps/urconnections && dc ps        # gateway running; `docker ps` still shows urconnections-prod-caddy-1 with 80/443
```
If the deploy fails, nothing has switched yet: the old version keeps running. Read the log, fix, re-run.

**5. Check the gateway from inside, before switching** (through the edge's network, the way the edge will reach it):
```bash
docker run --rm --network edge-urconnections curlimages/curl -s http://urconnections-gateway/api/health
# → {"ok":true,"db":"up"}
```

**6. Check the edge's config:**
```bash
cd ~/apps/edge && docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
# → Valid configuration
```

**7. Switch** (the few seconds of downtime):
```bash
docker stop urconnections-prod-caddy-1 && (cd ~/apps/edge && docker compose up -d)
```

**8. Check** (from your PC unless noted):
- [ ] `curl https://urconnections.aelshafey.com/api/health` → `{"ok":true,"db":"up"}`
- [ ] `curl -vI https://urconnections.aelshafey.com/ 2>&1 | grep -E "issuer|expire date"` → Let's Encrypt, the same expiry date as before (copied, not re-issued)
- [ ] `curl -sI https://urconnections.aelshafey.com/ | grep -iE "strict-transport|content-security|^server"` → HSTS (from the edge), CSP (from the gateway), no `server:` line
- [ ] `curl -sI http://urconnections.aelshafey.com/ | head -1` → `308`
- [ ] In the browser: sign in (the session cookie), open the profile with an avatar (`/media`), change something and save
- [ ] **The client IP.** Your real IP: `curl -s https://ifconfig.me`. On the server, the IP stored for the session you just opened must be the same:
  ```bash
  dc exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -tAc "select ip, created_at from sessions order by created_at desc limit 3"' </dev/null
  ```
  An address like `172.x.x.x` means a proxy's address got through: the gateway doesn't trust the edge, or the API counts the wrong number of hops (UrConnections `docs/SERVER_SETUP.md` §5).
- [ ] On the server: `docker ps --format '{{.Names}}\t{{.Ports}}'`: only `edge-caddy-1` publishes ports
- [ ] On the server: `cd ~/apps/edge && docker compose logs caddy | grep -iE "error|certificate obtained"`: no errors, and no new certificate obtained
- [ ] Backups still run: `dc exec backup ls -t /backups | head -2` (today's dump from step 1)
- [ ] FreuTransfer unchanged: `curl -s https://freutransfer.aelshafey.com/health` answers as before, and on the server `docker ps --filter name=freutransfer` shows all its containers up

## Rollback (if a check in step 8 fails and can't be fixed in minutes)

`docker start urconnections-prod-caddy-1` is **not** a rollback: a container re-reads its bind mounts when it starts, so the old container would load the *new* Caddyfile (plain HTTP on `:80`, no certificates). Redeploy the previous commit instead; its compose file still has the old `caddy` service:
```bash
cd ~/apps/edge && docker compose down                                         # frees 80/443
sh ~/apps/urconnections/scripts/deploy.sh "$(cat ~/pre-edge-commit.txt)"      # the old caddy comes back with its own certificates
```
(The same as re-running the previous green Deploy run on GitHub, without waiting for GitHub.) About a minute of downtime. The new `gateway` stays behind as a harmless orphan with no ports. `main` still contains Stage 18, so the next push to `main` would deploy it again: revert the release on `main`, or fix forward first.

## Afterwards (after a week without problems)

The old container and volumes are the rollback; remove them only once you are sure:
```bash
docker rm urconnections-prod-caddy-1                                           # also silences compose's orphan warning
docker volume rm urconnections-prod_caddy_data urconnections-prod_caddy_config
rm ~/pre-edge-commit.txt
```
In UrConnections' `.env.prod`, `SITE_ADDRESS`, `HTTP_PORT` and `HTTPS_PORT` are no longer used on the server (the rollback above needs `SITE_ADDRESS`, so delete it only now).
