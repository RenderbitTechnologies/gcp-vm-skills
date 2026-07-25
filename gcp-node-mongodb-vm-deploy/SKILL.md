---
name: gcp-node-mongodb-vm-deploy
description: >
  Deploy a Node.js + MongoDB (Mongoose) backend to a GCP Compute Engine VM, with PM2 + Caddy
  (auto-HTTPS) + GitHub Actions auto-deploy on every push to main. Use this skill whenever the
  user wants to provision a GCP VM for a Node.js/Express + MongoDB app, migrate a Mongoose-based
  backend to a persistent VM, install MongoDB Community on a GCP instance, or asks to "deploy my
  backend to GCP" for a project whose database is mongoose/MongoDB rather than Postgres/Prisma.
  Also use when the user mentions deploy scripts (setup-vm.sh, deploy.sh, Caddyfile,
  ecosystem.config.cjs, backup.sh) in a GCP + MongoDB context, when the app lives in a monorepo
  subdirectory (e.g. backend/), or when troubleshooting a MongoDB/Caddy/PM2 deploy that's already
  in progress (caddy.service failing to start, mongod auth issues, stale scp'd deploy scripts,
  lost MongoDB passwords, GitHub PAT/deploy-key confusion for private repo cloning on a VM). For
  Postgres/Prisma-based apps use gcp-node-vm-deploy instead. For a serverless, containerized deploy
  instead of a persistent VM (Docker app, scale-to-zero, no server to patch), see
  `gcp-cloudrun-firebase-deploy` instead.
---

# GCP Node.js + MongoDB VM Deploy

Provisions a GCP Compute Engine VM, bootstraps it with Node.js + MongoDB Community + Caddy + PM2,
deploys a Mongoose-based Node.js app, and wires up GitHub Actions for automated deploys on every
push to `main`.

This is the MongoDB sibling of `gcp-node-vm-deploy` (which assumes Postgres + Prisma). Every step
below reflects a **real production deploy** and the actual failures hit along the way — not just
the happy path. Read the "Hard-won lessons" callouts closely; they exist because skipping them
cost real debugging time once already.

**Stack (opinionated defaults, all overridable):**
- Machine: `e2-small` (1 vCPU / 2 GB RAM), Ubuntu 24.04 LTS
- Node.js 24.x (via NodeSource), Reverse proxy: Caddy (auto Let's Encrypt HTTPS)
- Process manager: PM2 (systemd-managed, survives reboots)
- Database: **MongoDB Community 8.0** on the same VM, auth enabled (skip if using Atlas — ask first)
- Auto-deploy: raw SSH + runner-built `.env` via GitHub Actions on push to `main`
- 2 GB swap (kernel-tuned), UFW firewall, unattended security upgrades, nightly `mongodump` backup

---

## Phase 0 — Gather information (don't skip the code audit)

Ask for anything not obvious from context:

| Variable | Example | Notes |
|---|---|---|
| `GCP_PROJECT` | `hosting-vms` | GCP project ID |
| `GCP_REGION` / `GCP_ZONE` | `us-central1` / `us-central1-a` | Pick where other VMs live |
| `VM_NAME` | `myapp-backend-vm` | Kebab-case, descriptive |
| `STATIC_IP_NAME` | `myapp-backend` | Address name in gcloud |
| `APP_NAME` | `myapp-api` | PM2 process name, log prefix |
| `APP_DIR` | `/var/www/myapp` | Repo clone root on the VM |
| `APP_SUBDIR` | `backend` | Only for monorepos — where the Node app lives inside `APP_DIR`; omit if the app is at the repo root |
| `PORT` | `3000` | Port Node.js listens on |
| `MAIN_SCRIPT` | `index.js` | Entry point passed to PM2 |
| `DOMAIN` | `api.example.com` | Public hostname (for Caddy TLS) |
| `REPO_URL` | `https://github.com/org/repo.git` | Used for the *local* push remote |
| `DB_NAME` / `DB_USER` | `myapp` / `myapp` | Mongo database + app-scoped user |
| Mongo location | local VM or Atlas | **Ask explicitly** — see below |

**Ask where MongoDB should live** — don't assume. Local-on-VM (this skill's default) is cheaper
and simpler for small apps but competes with the app for the VM's 2 GB RAM and makes backups your
responsibility. Atlas is managed but costs more and needs a `mongodb+srv://` URI instead of
`127.0.0.1`. Confirm before writing any scripts, since it changes `setup-vm.sh` and `backup.sh`
substantially.

**Audit the actual env vars — don't trust `.env.example` blindly.** `grep -rn "process\.env\."`
across the codebase and cross-check every hit against `.env.example`. In one real deploy, the app
used `PORT` and `CLIENT_URL` in code that were **missing** from `.env.example` — trusting the
example file alone would have produced a broken CORS config and a wrong port on first boot. Add
any gaps to `.env.example` as part of this work so the documented env matches reality.

**Check for a monorepo layout.** If the Node app lives in a subdirectory (e.g. `backend/` next to
a `frontend/`), note it now — it changes PM2's `cwd`, where `.env` gets written, and whether
`express.static()`/relative file paths (like an `uploads/` dir) resolve correctly. Grep the app's
entry file for relative paths passed to `express.static()`, `multer` `dest`/`destination`, or bare
`dotenv/config` imports — all of these resolve against the process's **current working directory**,
not the repo root, so `cwd` must point at the actual app subdirectory.

**Check for a health check route.** If none exists (`grep -n "app.get('/health"` or similar comes
up empty), add a trivial one before deploying:
```js
app.get('/healthz', (req, res) => res.status(200).json({ status: 'ok' }));
```
Without this, smoke tests and uptime checks have nothing reliable to hit — a 404 on `/` doesn't
tell you whether the app or its DB connection is actually healthy.

**Check for native addons.** `bcrypt`, `sharp`, and similar packages compile native code on
`npm ci`. If present in `package.json`, the VM bootstrap needs `build-essential` and `python3`
installed *before* the first deploy, or `npm ci` fails or silently produces a broken binary.

Also ask: does the project already have `deploy/setup-vm.sh`, `deploy/deploy.sh`,
`deploy/Caddyfile`, `deploy/backup.sh`, `.github/workflows/deploy.yml`, and `ecosystem.config.cjs`?

---

## Phase 1 — Scaffold deploy files (if missing)

**Read `references/templates.md`** for the full content of each file — these are the corrected,
battle-tested versions (fixed Caddyfile syntax, no Prisma steps, `mongodump` backups). Every
template uses `{{PLACEHOLDER}}` syntax — replace all placeholders with real values, including the
env vars discovered in Phase 0's audit (don't just copy the example var list verbatim).

| File | Purpose |
|---|---|
| `ecosystem.config.cjs` | PM2 config — **set `cwd` to the app subdirectory** for monorepos |
| `deploy/setup-vm.sh` | Idempotent bootstrap: Node, MongoDB, Caddy, PM2, swap, firewall |
| `deploy/deploy.sh` | Per-deploy: git pull, `npm ci`, PM2 reload — **no migration step** |
| `deploy/Caddyfile` | Reverse proxy: TLS, gzip, upload cap, JSON access log |
| `deploy/backup.sh` | Nightly `mongodump --gzip --archive` with dual-bound retention |
| `.github/workflows/deploy.yml` | Runner builds `.env` from secrets, ships via `scp`, calls `deploy.sh SKIP_GIT=1` |

**Hard-won lesson — Mongoose has no migrations.** Don't port `deploy.sh`'s Prisma
generate/migrate step from a Postgres project. Schema lives in application code; there is nothing
to run at deploy time beyond `npm ci` and a PM2 reload. If the app seeds initial data (an admin
user, default config) on startup, that's the app's job, not the deploy script's — just make sure
it's idempotent (checks for existing data before inserting) so repeated restarts don't duplicate it.

**Hard-won lesson — Caddyfile single-line blocks silently break.** Caddy's parser rejects a
directive block with content after the opening `{` on the same line:
```caddyfile
request_body { max_size 20MB }
```
fails with `Error: adapting config using caddyfile: Unexpected next token after '{' on same line`.
This is easy to introduce when compressing a template "for tidiness." Always write blocks
multi-line, even short ones:
```caddyfile
request_body {
    max_size 20MB
}
```
`caddy validate --config /etc/caddy/Caddyfile` catches this before it ever reaches `systemctl`.

After writing all files:
```bash
git add deploy/ .github/ ecosystem.config.cjs backend/.env.example  # adjust paths for monorepo
git commit -m "chore: add gcp vm deploy infrastructure for mongodb backend"
git push origin main
```
If the push is rejected with `refusing to allow an OAuth App to create or update workflow ... without
'workflow' scope`, the local git/gh token lacks the `workflow` scope required for any file under
`.github/workflows/`. Fix with `gh auth refresh -h github.com -s workflow`, then push again — this
needs an interactive browser step the user must run themselves.

---

## Phase 2 — Provision the VM

**Hard-won lesson — always pass `--project` explicitly, never rely on `gcloud`'s active default.**
`gcloud config get-value project` can silently point at a different project than the one intended
for this deploy (common on accounts with many GCP projects). Before creating anything:
```bash
gcloud projects describe {{GCP_PROJECT}} --format="table(projectId,name,lifecycleState)"
```
If this fails, the project doesn't exist or isn't accessible to the authenticated account — stop
and confirm with the user rather than guessing. Every `gcloud compute` command below passes
`--project={{GCP_PROJECT}}` explicitly for the same reason.

### 2a. Reserve a static external IP
```bash
gcloud compute addresses create {{STATIC_IP_NAME}} \
  --project={{GCP_PROJECT}} --region={{GCP_REGION}}

gcloud compute addresses describe {{STATIC_IP_NAME}} \
  --project={{GCP_PROJECT}} --region={{GCP_REGION}} \
  --format="value(address)"
```

### 2b. Create the VM
```bash
gcloud compute instances create {{VM_NAME}} \
  --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} \
  --machine-type=e2-small \
  --image-family=ubuntu-2404-lts-amd64 --image-project=ubuntu-os-cloud \
  --boot-disk-size=20GB --boot-disk-type=pd-standard \
  --tags=http-server,https-server --address={{STATIC_IP_NAME}}
```

**Hard-won lesson — check firewall rules before creating them.** On shared/org GCP projects,
`default-allow-http`/`default-allow-https` (or equivalents) often already exist project-wide from
other VMs. Blindly creating them errors on rerun; check first:
```bash
gcloud compute firewall-rules describe default-allow-http  --project={{GCP_PROJECT}} >/dev/null 2>&1 \
  || gcloud compute firewall-rules create default-allow-http  --project={{GCP_PROJECT}} --direction=INGRESS --action=ALLOW --rules=tcp:80  --target-tags=http-server
gcloud compute firewall-rules describe default-allow-https --project={{GCP_PROJECT}} >/dev/null 2>&1 \
  || gcloud compute firewall-rules create default-allow-https --project={{GCP_PROJECT}} --direction=INGRESS --action=ALLOW --rules=tcp:443 --target-tags=https-server
```

---

## Phase 3 — Bootstrap the VM

A freshly created VM's SSH daemon isn't always ready instantly. Poll with a short bounded retry
rather than a blind long sleep:
```bash
for i in $(seq 1 10); do
  gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} \
    --command="echo ready" 2>&1 | grep -q ready && break
  sleep 10
done
```

**Hard-won lesson — `scp --recurse` into an existing destination nests instead of overwriting.**
If `/tmp/deploy-scripts` already exists on the VM from a previous copy, running
`gcloud compute scp --recurse deploy/ VM:/tmp/deploy-scripts` again does **not** overwrite the
top-level files — it creates `/tmp/deploy-scripts/deploy/` as a nested subdirectory, silently
leaving the stale top-level files in place. `setup-vm.sh` then installs the **old** Caddyfile (or
whatever else you just fixed) with no error. This caused a real debugging detour: a Caddyfile fix
was pushed, re-copied, and the VM kept failing with the *original* bug because the fix landed one
directory too deep. Always clear the destination first, every single re-copy during iteration:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command="rm -rf /tmp/deploy-scripts"
gcloud compute scp --recurse deploy/ {{VM_NAME}}:/tmp/deploy-scripts --project={{GCP_PROJECT}} --zone={{GCP_ZONE}}
```

**Hard-won lesson — redirect bootstrap output to a log file, don't trust the streamed terminal.**
`apt-get install` output from Node/MongoDB/Caddy/build-essential is long enough that terminal
tooling truncates it in the middle, hiding the actual error. Log to a file and grep it instead of
scrolling:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} \
  --command="sudo bash /tmp/deploy-scripts/setup-vm.sh > /tmp/setup.log 2>&1; echo EXIT_CODE=\$?; tail -30 /tmp/setup.log"
```
If `EXIT_CODE` is nonzero, don't just re-read the tail — the real error is often earlier in the
file:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} \
  --command="grep -n -i -E 'error|^E:|fail|Errno|not found|denied' /tmp/setup.log | tail -30"
```
Use a generous Bash timeout (10 minutes) for this call — package installs genuinely take that long.

**Capture the generated MongoDB password immediately — it prints exactly once.** `setup-vm.sh`
(see `references/templates.md`) writes it to both the log *and* a dedicated root-only file
(`/root/.mongo-app-credentials`) specifically so a truncated terminal or an overwritten log
(`>` instead of `>>` on a re-run) can't destroy the only copy — this is a fix born from actually
losing a generated password mid-deploy. Read it back explicitly and save it somewhere durable
before moving on:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command="sudo cat /root/.mongo-app-credentials"
```

---

## Phase 4 — SSH keys: two distinct pairs, don't conflate them

This phase involves **two separate SSH key pairs** serving opposite directions of trust. Mixing
them up (or trying to reuse one for both) causes confusing auth failures:

1. **GitHub Actions → VM.** Lets CI SSH *into* the VM to trigger a deploy. Public key goes into
   the `deploy` user's `authorized_keys` on the VM; private key becomes the `VM_SSH_KEY` GitHub
   secret.
2. **VM → GitHub.** Lets the VM's `deploy` user `git clone`/`fetch` the (likely private) repo.
   Public key is registered as a **GitHub Deploy Key** on the repo; private key lives on the VM.

### 4a. GitHub Actions → VM key
```bash
ssh-keygen -t ed25519 -C "github-actions@{{VM_NAME}}" -f /tmp/gha-deploy-key -N ""
PUB_KEY=$(cat /tmp/gha-deploy-key.pub)
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} \
  --command="echo '${PUB_KEY}' | sudo tee -a /home/deploy/.ssh/authorized_keys && sudo chmod 600 /home/deploy/.ssh/authorized_keys"
```
Note: on shared/org GCP projects, a freshly created Linux user may already have a project-wide SSH
key auto-injected by the GCE guest agent (a line commented `# Added by Google`). That's expected
pre-existing behavior for shared hosting projects, not something this bootstrap caused — it just
means other project members with that registered key already have access to this account. Worth
mentioning to the user, not worth "fixing."

### 4b. VM → GitHub repo access: use a Deploy Key, not a PAT

**Hard-won lesson — GitHub does not allow programmatic PAT creation.** If the user asks for "a
PAT" so the VM can clone a private repo, say so plainly: classic and fine-grained personal access
tokens can only be minted through the GitHub web UI, by deliberate design, to prevent exactly this
kind of automated credential minting. There is no `gh` command or API call that creates one.

The correct — and actually better — alternative for this exact use case is a **GitHub Deploy Key**:
a read-only SSH key scoped to exactly one repository. `gh` *can* create this:
```bash
ssh-keygen -t ed25519 -C "{{VM_NAME}}-deploy-key" -f /tmp/repo-deploy-key -N ""
gh repo deploy-key add /tmp/repo-deploy-key.pub --repo {{GITHUB_REPO}} --title "{{VM_NAME}} (read-only clone)"
```
Present this as the default plan; only fall back to walking the user through manual PAT creation
in the GitHub UI if they specifically want a PAT anyway (e.g. because they need write access too,
which a read-only Deploy Key can't provide).

Install the private key on the VM and clone:
```bash
gcloud compute scp /tmp/repo-deploy-key {{VM_NAME}}:/tmp/repo-deploy-key --project={{GCP_PROJECT}} --zone={{GCP_ZONE}}
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command="
set -e
sudo install -m 600 -o deploy -g deploy /tmp/repo-deploy-key /home/deploy/.ssh/id_ed25519_repo
rm -f /tmp/repo-deploy-key
sudo -u deploy bash -c 'ssh-keyscan -t ed25519 github.com >> /home/deploy/.ssh/known_hosts'
sudo -u deploy git -c core.sshCommand='ssh -i /home/deploy/.ssh/id_ed25519_repo -o IdentitiesOnly=yes' \
  clone git@github.com:{{GITHUB_REPO}}.git {{APP_DIR}}
"
```

**Hard-won lesson — `sudo -u user cmd >> file` does not redirect as `user`.** Shell redirection is
set up by the *outer* shell (your own login user) before `sudo` even execs the command, so
appending to a file inside another user's `700` home directory fails with "Permission denied" even
though the command itself runs as the target user. Always wrap the entire pipeline, redirection
included, inside `sudo -u deploy bash -c '...'` — as shown above for `ssh-keyscan`.

**Hard-won lesson — a one-off `-c core.sshCommand=` override doesn't persist.** The clone above
works because of the inline `-c` flag, but `deploy.sh` and the CI workflow both run plain
`git fetch` / `git reset --hard` with no such override — they'll fail to authenticate unless the
identity is pinned in the repo's local git config right after cloning:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command="
sudo -u deploy git -C {{APP_DIR}} config --local core.sshCommand 'ssh -i /home/deploy/.ssh/id_ed25519_repo -o IdentitiesOnly=yes'
sudo -u deploy git -C {{APP_DIR}} fetch --prune origin   # sanity check it works without -c now
"
```

---

## Phase 5 — Write the initial `.env`

Write it to wherever the app actually looks for it — **the app's subdirectory** for a monorepo,
not the repo root (`dotenv` and any relative `uploads/`-style paths resolve against the process's
CWD, which PM2 will also set via `cwd` in `ecosystem.config.cjs`). Use the env var list from the
Phase 0 audit, not a generic guess:
```bash
gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command="sudo tee {{APP_DIR}}/{{APP_SUBDIR}}/.env > /dev/null << 'ENVEOF'
PORT={{PORT}}
NODE_ENV=production
MONGO_URI=mongodb://{{DB_USER}}:{{DB_PASS}}@127.0.0.1:27017/{{DB_NAME}}?authSource={{DB_NAME}}
# ...every other var discovered in the Phase 0 grep audit...
ENVEOF
sudo chown deploy:deploy {{APP_DIR}}/{{APP_SUBDIR}}/.env && sudo chmod 600 {{APP_DIR}}/{{APP_SUBDIR}}/.env"
```
The quoted heredoc delimiter (`'ENVEOF'`) matters — it stops the shell from expanding any `$`
characters that might appear inside generated secrets.

---

## Phase 6 — First deploy + smoke test + backup cron

```bash
SSH="gcloud compute ssh {{VM_NAME}} --project={{GCP_PROJECT}} --zone={{GCP_ZONE}} --command"
$SSH "sudo -u deploy bash {{APP_DIR}}/deploy/deploy.sh 2>&1"
```

**Verify more than just an HTTP 200.** A `/healthz` 200 only proves the HTTP server bound to the
port — it says nothing about whether the database connection or startup seeding actually
succeeded. Check the PM2 logs for the app's own success markers too:
```bash
$SSH "curl -s -w '\nHTTP_STATUS:%{http_code}\n' http://localhost:{{PORT}}/healthz"
$SSH "sudo -u deploy pm2 logs {{APP_NAME}} --lines 40 --nostream"
```
Look for whatever the app logs on a successful DB connect / startup seed — real failures here
(bad `MONGO_URI`, auth rejected) show up in these logs long before they'd ever surface as an HTTP
error.

**If the app depends on a native addon (bcrypt, sharp, etc.), verify it actually loads** — an
`npm warn allow-scripts` warning during `npm ci` looks alarming but is often harmless noise if a
prebuilt binary satisfied the dependency anyway. The real test:
```bash
$SSH "sudo -u deploy bash -c 'cd {{APP_DIR}}/{{APP_SUBDIR}} && node -e \"require(\\\"bcrypt\\\"); console.log(\\\"OK\\\")\"'"
```

Nightly backup cron:
```bash
$SSH "(crontab -l 2>/dev/null; echo '0 2 * * * {{APP_DIR}}/deploy/backup.sh >> {{LOG_DIR}}/backup.log 2>&1') | crontab -"
```
Run it once by hand to confirm it actually produces a file before trusting the cron schedule
(note the backup directory is `0750 root:root` — `ls` without `sudo` correctly fails, that's not a
bug):
```bash
$SSH "sudo {{APP_DIR}}/deploy/backup.sh && sudo ls -la /var/backups/{{APP_NAME}}/"
```

---

## Phase 7 — Wire up GitHub Actions

Every env var the app needs must become a secret, driven by the Phase 0 audit — not a fixed
Postgres-shaped list:
```bash
PRIVATE_KEY=$(cat /tmp/gha-deploy-key)
gh secret set VM_HOST     --repo {{GITHUB_REPO}} --body "{{STATIC_IP}}"
gh secret set VM_USER     --repo {{GITHUB_REPO}} --body "deploy"
gh secret set VM_SSH_KEY  --repo {{GITHUB_REPO}} --body "${PRIVATE_KEY}"
gh secret set VM_SSH_PORT --repo {{GITHUB_REPO}} --body "22"
gh secret set PORT        --repo {{GITHUB_REPO}} --body "{{PORT}}"
gh secret set NODE_ENV    --repo {{GITHUB_REPO}} --body "production"
gh secret set MONGO_URI   --repo {{GITHUB_REPO}} --body "mongodb://{{DB_USER}}:{{DB_PASS}}@127.0.0.1:27017/{{DB_NAME}}?authSource={{DB_NAME}}"
# ...one gh secret set per var discovered in Phase 0...
rm -f /tmp/gha-deploy-key /tmp/gha-deploy-key.pub /tmp/repo-deploy-key.pub
```

---

## Phase 8 — Verify automated deployments

```bash
gh workflow run "Deploy to GCP VM" --repo {{GITHUB_REPO}} --ref main
gh run watch $(gh run list --repo {{GITHUB_REPO}} --workflow="Deploy to GCP VM" --limit 1 --json databaseId -q '.[0].databaseId') --repo {{GITHUB_REPO}} --exit-status
```
After it goes green, re-check PM2's restart counter, not just its status — a nonzero `↺` count
confirms the CI run actually triggered a reload rather than the deploy being a silent no-op:
```bash
$SSH "sudo -u deploy pm2 status {{APP_NAME}}"
```

---

## Phase 9 — DNS, TLS, and remaining manual steps

Always tell the user:

1. **DNS** — add an `A` record: `{{DOMAIN}}` → `{{STATIC_IP}}`. Caddy cannot issue a TLS cert
   until this resolves; it does so **automatically** the moment it does, no manual cert step needed.
2. **Verify DNS actually propagated**, not just that the record was added — check more than one
   public resolver, since results can differ during propagation:
   ```bash
   dig +short {{DOMAIN}} @8.8.8.8
   dig +short {{DOMAIN}} @1.1.1.1
   ```
3. **Verify HTTPS + cert issuance**, don't just assume Caddy did its job:
   ```bash
   curl -s -w '\nHTTP_STATUS:%{http_code}\n' https://{{DOMAIN}}/healthz
   echo | openssl s_client -connect {{DOMAIN}}:443 -servername {{DOMAIN}} 2>/dev/null | openssl x509 -noout -issuer -subject -dates
   ```
4. **CORS / frontend URL** — update the relevant secret (e.g. `CLIENT_URL`); the next push picks
   it up automatically.
5. **Other secrets** — any env var discovered in Phase 0 that wasn't in the original `.env.example`
   must still be added as a GitHub secret and reflected in the `deploy.yml` heredoc.
6. **GCS backups** — when ready to graduate from local-only backups, uncomment the `gsutil` block
   in `backup.sh` and provision a service account + bucket.

---

## Troubleshooting

**`caddy.service` fails to start / journal shows `Unexpected next token after '{' on same line`**
→ A Caddyfile directive block has content after the opening `{` on the same line. Expand it to
multi-line form (see Phase 1). Validate with `sudo caddy validate --config /etc/caddy/Caddyfile`
before restarting the service, not after.

**Re-copied deploy scripts don't seem to take effect** → `/tmp/deploy-scripts` already existed on
the VM, so `scp --recurse` nested instead of overwriting. `rm -rf` the remote directory before
every re-copy (see Phase 3).

**`mongod` fails to start after manually editing `mongod.conf`, journal shows
`Unrecognized option: security`** → A dangling empty `security:` key was left behind (e.g. a `sed`
that removed only the child `authorization: enabled` line but left the parent key with no
children). MongoDB's strict config parser rejects an empty/unknown top-level key. Remove the
entire block cleanly — parent and children together — rather than editing line-by-line.

**Lost the generated MongoDB password** → If this happens on a VM with no real data yet, it's
recoverable and safe: comment out `security.authorization: enabled` in `/etc/mongod.conf`, restart
`mongod`, drop and recreate the app user via `mongosh` with a new password, restore the security
block, restart again, and verify with
`mongosh -u {{DB_USER}} -p '<new-pass>' --authenticationDatabase {{DB_NAME}} --eval 'db.runCommand({ping:1})'`.
**Never** do this on a VM holding real production data without a fresh backup first — this recovery
path works by briefly disabling all authentication.

**`git fetch`/`git reset` fails with an auth error inside `deploy.sh`, even though the initial
clone worked** → The SSH identity override used for the initial clone (`-c core.sshCommand=...`)
wasn't persisted. Set it in the repo's local git config right after cloning (see Phase 4b).

**SSH `Permission denied (publickey)`** — first identify *which* of the two key pairs (see Phase 4)
is failing, since the fix differs:
- *GitHub Actions can't reach the VM*: verify the public key is in `/home/deploy/.ssh/authorized_keys`
  (`700`/`600` perms), and that the `VM_SSH_KEY` secret holds the **private** key, not `.pub`.
- *The VM can't clone/fetch from GitHub*: verify the Deploy Key is registered on the repo
  (`gh repo deploy-key list --repo {{GITHUB_REPO}}`), the private key is at the path referenced by
  `core.sshCommand`, and `known_hosts` actually contains `github.com` for the `deploy` user
  (not for your own login user — a common mix-up given the redirection gotcha in Phase 4b).
