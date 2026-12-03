# Server setup — aelshafey.com VPS

> **Runbook and learning notes.** Every step done on the server, with the exact commands and *why* each one exists.
> Use it to understand the setup, and to rebuild the server from scratch (OVH can reinstall the VPS at any time).
> The server and the domain belong to no project. Steps 0–7 were first done in October 2026 while deploying UrConnections (its Stage 14) and lived in that repo until the front door moved here in December 2026 ([CUTOVER.md](CUTOVER.md)). How each project deploys itself onto this server is in that project's own repo.

## 0. The big picture

```
Visitor opens https://<project>.aelshafey.com
   │
   ▼ 1. DNS (Cloudflare): "which IP has this name?"  →  15.235.241.21
   ▼ 2. Internet → the VPS at OVH
   ▼ 3. Firewall (ufw): port 443 allowed?  yes
   ▼ 4. Docker → the edge Caddy (HTTPS, this repo)                         §8
   ▼ 5.        → network edge-<project> → <project>-gateway:80 → that project's services

The admin (you):  your PC ──SSH, key only──▶ ubuntu@15.235.241.21
```

| Folder on the server | What runs there |
|---|---|
| `~/apps/edge` | This repo: the only container with published ports (80, 443) |
| `~/apps/urconnections` | UrConnections (repo `UrConnection`), deployed by its own CI, behind the edge |
| `~/apps/freutransfer` | FreuTransfer (repo `FreuTransfer`), deployed by its own CI; reaches the internet through its own Cloudflare Tunnel (outbound, no ports), so the edge isn't in its path (README, "Two ways in") |
| `~/apps/<project>` | Each next project, with its own stack, network and deploy |

Every detail per project (deploys, images, backups, monitoring, unique names, the PC's ports): **[PROJECTS.md](PROJECTS.md)**.

| Piece | Choice | Why |
|---|---|---|
| Domain | `aelshafey.com`, bought at **Cloudflare Registrar** | Sold at cost (renewal = first-year price). One personal domain for every portfolio project: each project gets a subdomain, so CV links never change. |
| DNS | Cloudflare DNS. Behind the edge: one `A` record per project (`urconnections` → `15.235.241.21`, …), **DNS only (grey cloud)**. Through a tunnel: the proxied record Cloudflare creates for it (`freutransfer`) | Simplest start: visitors reach the server directly, the edge Caddy gets its own certificates, and the apps see real client IPs (rate limits). The orange-cloud proxy is a later step (see §10). |
| Server | **OVHcloud VPS-1**: 2 vCore, 4 GB RAM, 40 GB NVMe, unlimited traffic, IPv4 + daily backup + anti-DDoS included | ~$4.50/month. Hetzner's cheap plans were out of stock (Oct 2026). UrConnections' stack needs ~150 MB RAM; check `docker stats --no-stream` before adding a project, since memory is the first limit. |
| OS | **Ubuntu 26.04 LTS** | LTS = about 5 years of security updates. Docker supports it officially. |

---

## 1. Domain and DNS

**Concepts**
- **Registrar**: the company you rent a domain name from, per year. **TLD**: the ending (`.com`). Check the *renewal* price, not the first-year promo.
- **DNS**: the internet's phone book, turning names into IP addresses. An **A record** maps a name to an IPv4 address (an **AAAA record** to IPv6).
- **Subdomain**: `urconnections.aelshafey.com` is a free, unlimited "child" of the domain, created by adding a DNS record.
- **Proxy (orange cloud) vs DNS only (grey cloud)**: proxied, visitors connect to Cloudflare, which forwards to the server. DNS only, visitors connect straight to the server.

**Done**
- Cloudflare → `aelshafey.com` → DNS → Records → Add record: Type `A`, Name `urconnections`, IPv4 `15.235.241.21`, Proxy **off**.
- The "Proxying is required for most security and performance features" banner can be ignored for now.

**Check**
```powershell
nslookup urconnections.aelshafey.com 1.1.1.1   # must answer 15.235.241.21 (Cloudflare IPs would mean the proxy is on)
```

---

## 2. SSH key (on the Windows PC)

**Concepts**
- An SSH key is a **pair**: the **private key** (`id_ed25519`) never leaves the PC; the **public key** (`id_ed25519.pub`) is copied to every server. The server sends a challenge that only the private key can answer, so no secret crosses the network.
- **Ed25519**: the modern key type (short, fast, recommended).
- **Passphrase**: encrypts the private key file, so a stolen copy is useless.
- **ssh-agent**: keeps the unlocked key in memory, so the passphrase is typed once per Windows session.

**Done**
```powershell
ssh-keygen -t ed25519 -C "aelshafey-vps"            # Enter for the default path, then a passphrase
ssh-keygen -p -f $env:USERPROFILE\.ssh\id_ed25519   # (adds/changes the passphrase of an existing key)
```
ssh-agent (once, PowerShell **as Administrator**; it is disabled by default on Windows 10):
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```
Then in a normal PowerShell: `ssh-add $env:USERPROFILE\.ssh\id_ed25519` → `Identity added`.

> Windows has two SSH clients: `C:\Windows\System32\OpenSSH\ssh.exe` (PowerShell) and Git Bash's own. Only the Windows one talks to the Windows ssh-agent.

---

## 3. First login and the public key

**Concepts**
- **`known_hosts`** (on the PC): the first connection asks "Are you sure you want to continue connecting?". Answering `yes` saves the **server's** key. If it ever changes, SSH warns loudly: someone may be impersonating the server (man-in-the-middle). After an OVH *reinstall* the key changes legitimately; remove the old entry with `ssh-keygen -R 15.235.241.21`.
- **`authorized_keys`** (on the server, `/home/ubuntu/.ssh/`): the list of public keys allowed to log in.
- **Permissions**: SSH ignores `authorized_keys` if others could change it. Folder `700` (`drwx------`), file `600` (`-rw-------`).

**Done**
1. First login with the password from OVH's email: `ssh ubuntu@15.235.241.21`.
2. On the server, write the public key (the text of `id_ed25519.pub`):
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   echo 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIITJ5Br+fLJB+Qh2kOqBXGUbntKLxeubi6tJKaA3PCZf aelshafey-vps' > ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   cat -A ~/.ssh/authorized_keys   # one line, ending in "aelshafey-vps$", nothing before "ssh-ed25519"
   ```

> **Trap found: the BOM.** The usual Windows one-liner `type id_ed25519.pub | ssh ubuntu@IP "cat >> ~/.ssh/authorized_keys"` failed. Windows PowerShell 5.1 added a **BOM** (invisible bytes, shown by `cat -A` as `M-oM-;M-?`) at the start and a Windows line ending (`^M`) at the end, so SSH could not recognise the key type and ignored the line. Writing the line *on the server* with `echo` avoids it. Lesson: invisible encoding differences (BOM, `\r\n` vs `\n`) break Linux config files.

**Check** (from the PC, never asks for a password):
```powershell
ssh -o BatchMode=yes ubuntu@15.235.241.21 "echo KEY-LOGIN-OK"
ssh -v ... 2>&1 | findstr /i "accepts"     # "Server accepts key" = the server knows the key
```

---

## 4. Securing SSH

**Why:** on its first day the server's log already showed **35 failed logins** from bots guessing passwords. Every public server gets them.

**What OVH ships:** password login **on** (`/etc/ssh/sshd_config.d/50-cloud-init.conf` says `PasswordAuthentication yes`), root login with a key, X11 forwarding on, 6 tries per connection.

**How sshd reads its config:** `/etc/ssh/sshd_config` includes `sshd_config.d/*.conf` in **alphabetical order**, and for each setting **the first value read wins**. So a file named `10-…` overrides `50-cloud-init.conf`, even if cloud-init rewrites its own file.

**Done** — `/etc/ssh/sshd_config.d/10-hardening.conf`:
```
PasswordAuthentication no        # keys only
KbdInteractiveAuthentication no  # closes the other password prompt
PermitRootLogin no               # log in as ubuntu, use sudo
X11Forwarding no                 # no graphical apps over SSH
MaxAuthTries 3                   # disconnect after 3 failures (was 6)
AllowUsers ubuntu                # nobody else may log in over SSH
```
```bash
sudo sshd -t                 # syntax check first: a broken config could lock everyone out
sudo systemctl reload ssh    # reload keeps open sessions alive
sudo sshd -T | grep -Ei '^(passwordauthentication|permitrootlogin|allowusers|maxauthtries|x11forwarding) '
```

**Check** (all from the PC, each a *new* connection):
```powershell
ssh -o BatchMode=yes ubuntu@15.235.241.21 true                                              # works
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password ubuntu@15.235.241.21    # Permission denied (publickey)
ssh root@15.235.241.21                                                                       # Permission denied (publickey)
```

**Emergency exit:** OVH Control Panel → the VPS → **KVM** console works without SSH (lost key, broken config).

> The `ubuntu` user may run `sudo` without a password (OVH default). Acceptable because only the key can log in as `ubuntu`.

---

## 5. Firewall (ufw)

**Concepts**
- A **port** is a numbered door on the server; a program listens behind it (SSH on 22, HTTPS on 443). **TCP** is for normal connections; **UDP** is used by HTTP/3 (QUIC).
- **Default deny**: every incoming connection is refused unless a rule allows it. Outgoing traffic (updates, Docker pulls, email) stays allowed.

**Done** (SSH is allowed *before* enabling, or the firewall would lock us out):
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp  comment "SSH"
sudo ufw allow 80/tcp  comment "HTTP (edge Caddy: certificates + redirect)"
sudo ufw allow 443/tcp comment "HTTPS"
sudo ufw allow 443/udp comment "HTTP/3"
sudo ufw --force enable
sudo ufw status verbose
```

| Port | Why open |
|---|---|
| 22/tcp | SSH (admin) |
| 80/tcp | Let's Encrypt checks the domain over HTTP before issuing the certificate; Caddy also redirects `http://` → `https://` |
| 443/tcp | The website (HTTPS) |
| 443/udp | HTTP/3 (the edge's `compose.yml` publishes it) |

> **Docker bypasses ufw.** Ports published by Docker (`ports:` in compose) get their own firewall rules and are reachable even without a ufw rule. That is why **only the edge** (this repo's `compose.yml`) publishes ports, 80 and 443; every project's databases, APIs and storage stay on that project's private Docker network. Never add `ports:` to a project's services on the server (to reach one for debugging, bind to `127.0.0.1:` and use an SSH tunnel).

---

## 6. System updates

Already set up by OVH's image: `unattended-upgrades` installs **security updates daily** (`/etc/apt/apt.conf.d/20auto-upgrades`).

It does **not reboot**. Kernel updates only apply after a reboot. Check now and then:
```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required   # "*** System restart required ***"
sudo reboot                                                       # containers come back by themselves (restart: unless-stopped)
```

---

## 7. Docker

**Concepts**
- **apt repository**: a server that `apt` downloads packages from. Docker's own repository is newer than Ubuntu's `docker.io` package, and the daily updates keep it patched.
- **GPG signing key**: `apt` installs a package only if Docker signed it, so a tampered package is rejected.
- **The `docker` group is root-equivalent**: a container can mount any host folder (`-v /:/host`). Whoever can run `docker` can do anything on the server.

**Done** (following [Docker's install guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/)):
```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Log limits — `/etc/docker/daemon.json` (by default Docker keeps container logs forever and they can fill the disk):
```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```
```bash
sudo systemctl restart docker
sudo usermod -aG docker ubuntu     # docker without sudo; active from the next login
docker run --rm hello-world        # "Hello from Docker!"
```
Installed: Docker 29.9.1, Compose v5.6.0. The limit applies to containers created after the change.

> **Trap found: single-file mounts keep the old file.** A file mounted on its own (`./Caddyfile:/etc/caddy/Caddyfile`) is tied to the file's *inode*, and `git pull` doesn't edit files in place: it writes a new file and renames it over the old one. The container keeps seeing the old version, and `docker compose up` doesn't recreate it (its settings didn't change). Even `caddy reload` reloaded the *old* file. Two fixes: restart the service after a pull that changed the file, or mount the **folder** that contains it (a folder mount follows the new file). The edge mounts its `caddy/` folder for exactly this reason. Check what a container really sees: `docker compose exec <service> cat <path>`.

---

## 8. The edge (December 2026)

**Concepts**
- **Reverse proxy**: a server that receives the visitor's request and forwards it to another server behind it, then passes the answer back. The visitor only ever talks to the proxy.
- **TLS termination**: the proxy decrypts HTTPS and talks plain HTTP to the servers behind it. The plain part never leaves the machine (it runs between containers on a private Docker network).
- **Why one front door**: only one program can listen on port 443. While UrConnections' own Caddy held 80/443, no other project could have a site. The edge is a Caddy that belongs to no project and routes by **hostname** (the name in the address bar, sent with every request), so each project gets its own subdomain on the same IP.
- **External network**: a Docker network created by hand (`docker network create`) instead of by a compose file. Compose stacks that declare it `external: true` join it but never create or delete it, so `docker compose down` in one stack can't break another.
- **One network per project** (`edge-urconnections`, …): only the edge and that project's gateway join it. On a shared network every project's gateway could reach every other one; with one network each, a hacked project reaches only the edge. Cost: adding a project means one more network in `compose.yml` (see the README, "Adding a project").
- **Network alias**: an extra DNS name a container has on one network. Docker's built-in DNS answers `urconnections-gateway` with the gateway's address. The edge is on every project's network, so aliases must be unique across the server (`<project>-gateway`, never just `gateway`).

**Done**
```bash
docker network create edge-urconnections                       # once per project
cd ~/apps && git clone https://github.com/Abdelrahman-Elshafey/aelshafey-server.git edge
cd edge
umask 077 && cp .env.example .env && nano .env                 # ACME_EMAIL=<your address>
docker compose up -d
```
The first move from UrConnections' own Caddy to the edge (keeping its certificates) is described step by step in [CUTOVER.md](CUTOVER.md).

**Certificates.** For every hostname in `caddy/sites/`, Caddy asks **Let's Encrypt** for a certificate. Let's Encrypt checks over **port 80** that the name really leads to this server (the **ACME HTTP-01 challenge**), from several places in the world at once, then issues it. Renewal is automatic, about 30 days before expiry. If port 80 is closed or DNS points elsewhere, this step fails. Certificates and the ACME account live in the `edge_caddy_data` volume: never delete it, or every certificate has to be issued again. Let's Encrypt has [rate limits](https://letsencrypt.org/docs/rate-limits/) (a few failed checks per hostname per hour, 5 identical certificates per week): when issuing fails, read the log and fix the cause instead of restarting in a loop. Read: [Let's Encrypt — How it works](https://letsencrypt.org/how-it-works/).
```bash
docker compose logs caddy 2>&1 | grep -E "certificate obtained|could not get certificate"
```

**HSTS** comes from the edge (the `https_defaults` snippet every site imports): `Strict-Transport-Security: max-age=31536000`. After one HTTPS visit the browser refuses plain HTTP to that host for a year, so a later visit can't be downgraded by someone on the network. No `includeSubDomains`/`preload`: they would bind every other subdomain of `aelshafey.com`, and preload is hard to undo.

**Check** (from any computer):
```bash
curl -sI https://urconnections.aelshafey.com/ | grep -iE "^HTTP|strict-transport|^server"   # HTTP/2 200, HSTS, no "server:" line
curl -sI http://urconnections.aelshafey.com/ | head -1                                     # 308 → https://
curl -vI https://urconnections.aelshafey.com/ 2>&1 | grep -E "issuer|expire date"          # Let's Encrypt, a date in the future
```

---

## 9. Client IPs through two proxies

A project's rate limits count requests **per visitor IP**, so the app must learn the visitor's real address although it only ever talks to its gateway. Each proxy reports what it saw in the `X-Forwarded-For` header, and each must know whom to believe:

```
visitor 203.0.113.7 ──▶ edge ──▶ gateway ──▶ app
X-Forwarded-For:        "203.0.113.7"          "203.0.113.7, <edge IP>"
```

1. **The edge trusts nobody.** It throws away any `X-Forwarded-For` the visitor sent (anyone can type a fake one) and writes the address the connection really came from.
2. **The gateway trusts the edge**: Caddy's global option `servers { trusted_proxies static private_ranges }`. Without it, the gateway would also throw the header away and write the *edge's* address, so every visitor would look the same to the app. With it, the gateway keeps the edge's value and appends the edge's address. "Private ranges" is safe here because the only private addresses that can reach the gateway are the edge (on `edge-<project>`) and the project's own containers.
3. **The app counts 2 proxy hops from the right** (Express: `app.set("trust proxy", 2)`): the gateway it is connected to, then the edge. It takes the address the edge wrote, and ignores anything further left that a visitor could have forged.

**Verify** after every change to this chain: log `req.ip` once from your own connection and compare it with your real IP (e.g. `curl -s https://ifconfig.me`).

---

## 10. Later: Cloudflare proxy (orange cloud)

Gives caching, stronger DDoS protection and hides the server IP. Before turning it on for a hostname:
- Cloudflare SSL/TLS mode **Full (strict)** (Cloudflare ↔ server stays encrypted and verified).
- The apps would see Cloudflare's IP instead of the visitor's: one more proxy hop. The edge would have to trust Cloudflare's ranges (`trusted_proxies` with Cloudflare's published list) and each app would count one more hop, or the per-IP rate limits stop working.

---

## Learning resources

| Topic | Resource |
|---|---|
| Shell, SSH, command-line tools | [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/) |
| Linux practice as a game | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) |
| Linux reference (free book) | [The Linux Command Line](https://linuxcommand.org/tlcl.php) |
| DNS, HTTPS/TLS, CDN, DDoS | [Cloudflare Learning Center](https://www.cloudflare.com/learning/) |
| Networking and Linux as comics | [Julia Evans' zines](https://wizardzines.com/) |
| Server setup tutorials (any provider) | [DigitalOcean Community Tutorials](https://www.digitalocean.com/community/tutorials): "Initial Server Setup with Ubuntu", "SSH Essentials", "UFW Essentials" |
| Docker | [Docker: Get started](https://docs.docker.com/get-started/) |
| Certificates | [Let's Encrypt — How it works](https://letsencrypt.org/how-it-works/) |
| What to learn next | [roadmap.sh — Backend](https://roadmap.sh/backend), [roadmap.sh — DevOps](https://roadmap.sh/devops) |

**Where this sits:** everything above is **basic backend / full-stack knowledge** (Linux, SSH, DNS, ports, HTTPS, Docker, deploying). DevOps adds CI/CD, monitoring, backups and automation (Ansible, Terraform). Cloud engineering adds a provider's services (AWS/GCP/Azure, IAM, VPCs, Kubernetes).

**How to make it stick:** read a concept, then look at it on the server; rebuild the server once from this file without help (OVH → Reinstall); write each concept in 2–3 sentences of your own; break something on purpose and fix it (e.g. close port 80 and watch a certificate renewal fail).
