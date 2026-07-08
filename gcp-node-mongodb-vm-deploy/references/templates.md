# Deploy File Templates (MongoDB variant)

All templates use `{{PLACEHOLDER}}` syntax. Find-and-replace every placeholder with real values
before writing the file. Placeholders are the same variables collected in Phase 0 of SKILL.md.

These differ from the Postgres/Prisma templates in three ways: MongoDB install/user/auth setup
replaces the Postgres block, `deploy.sh` has no migration step, and `backup.sh` uses
`mongodump`/`mongorestore`. The Caddyfile fix (multi-line blocks) applies to both variants but is
included here since it was discovered while building this skill.

---

## ecosystem.config.cjs

For a monorepo (app in a subdirectory), set `cwd` explicitly — PM2 does not infer it from `script`,
and the app's relative paths (dotenv lookup, `express.static()`, upload directories) all resolve
against `cwd`, not the repo root.

```js
module.exports = {
  apps: [
    {
      name: '{{APP_NAME}}',
      script: '{{MAIN_SCRIPT}}',
      cwd: '{{APP_DIR}}/{{APP_SUBDIR}}',   // omit this line entirely if the app is at the repo root
      instances: 1,
      exec_mode: 'fork',
      env: { NODE_ENV: 'production' },
      error_file: '{{LOG_DIR}}/error.log',
      out_file:   '{{LOG_DIR}}/out.log',
      merge_logs: true,
      time: true,
      max_memory_restart: '500M',
    },
  ],
};
```

---

## deploy/setup-vm.sh

```bash
#!/usr/bin/env bash
# One-shot VM bootstrap. Idempotent: safe to re-run. Requires Ubuntu 24.04 LTS.
# Usage: sudo bash deploy/setup-vm.sh
set -euo pipefail

DEPLOY_USER="${DEPLOY_USER:-deploy}"
APP_DIR="${APP_DIR:-{{APP_DIR}}}"
LOG_DIR="${LOG_DIR:-{{LOG_DIR}}}"
DB_NAME="${DB_NAME:-{{DB_NAME}}}"
DB_USER="${DB_USER:-{{DB_USER}}}"
NODE_MAJOR="${NODE_MAJOR:-24}"

[[ $EUID -ne 0 ]] && { echo "Run as root (sudo)." >&2; exit 1; }
apt-get update -y
# build-essential + python3: only needed if the app has native addons (bcrypt, sharp, etc).
# Cheap to always install; skip if you know the app has none.
apt-get install -y curl ca-certificates gnupg lsb-release ufw git build-essential python3

# Node.js via NodeSource
if ! command -v node >/dev/null || [[ "$(node -v | sed 's/v//' | cut -d. -f1)" != "${NODE_MAJOR}" ]]; then
  install -d -m 0755 /etc/apt/keyrings
  curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key \
    | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
  chmod 0644 /etc/apt/keyrings/nodesource.gpg
  echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_MAJOR}.x nodistro main" \
    > /etc/apt/sources.list.d/nodesource.list
  apt-get update -y && apt-get install -y nodejs
fi

# MongoDB 8.0 Community (skip this entire block if using Atlas instead of a local DB)
if ! command -v mongod >/dev/null; then
  curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc \
    | gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg
  echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/8.0 multiverse" \
    > /etc/apt/sources.list.d/mongodb-org-8.0.list
  apt-get update -y && apt-get install -y mongodb-org
fi
systemctl enable --now mongod

# Caddy
if ! command -v caddy >/dev/null; then
  apt-get install -y debian-keyring debian-archive-keyring apt-transport-https
  curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
    | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
  curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
    | tee /etc/apt/sources.list.d/caddy-stable.list
  apt-get update -y && apt-get install -y caddy
fi
npm install -g pm2

# deploy user + directories.
# Do NOT pre-create ${APP_DIR}: `git clone` creates it, and any uploads/ dir ships inside the repo.
id "${DEPLOY_USER}" >/dev/null 2>&1 || useradd --create-home --shell /bin/bash "${DEPLOY_USER}"
install -d -m 0700 -o "${DEPLOY_USER}" -g "${DEPLOY_USER}" "/home/${DEPLOY_USER}/.ssh"
touch "/home/${DEPLOY_USER}/.ssh/authorized_keys"
chown "${DEPLOY_USER}:${DEPLOY_USER}" "/home/${DEPLOY_USER}/.ssh/authorized_keys"
chmod 0600 "/home/${DEPLOY_USER}/.ssh/authorized_keys"
install -d -o "${DEPLOY_USER}" -g "${DEPLOY_USER}" /var/www "${LOG_DIR}"

# MongoDB app user + enable auth.
# Create the user while auth is still disabled (full access), then turn auth on.
# Idempotent: keyed on whether authorization is already enabled in mongod.conf.
#
# CRITICAL: this password prints exactly once and is easy to lose (truncated terminal output,
# or a re-run's log file overwriting the only copy). Write it to BOTH the general log (append,
# never overwrite) AND a dedicated root-only credentials file, so there are two independent
# chances to recover it. This exact failure — losing the password mid-deploy — happened once
# already; don't repeat it.
if ! grep -q 'authorization: enabled' /etc/mongod.conf; then
  DB_PASS="$(openssl rand -hex 24)"
  mongosh --quiet --eval "db.getSiblingDB('${DB_NAME}').createUser({user:'${DB_USER}',pwd:'${DB_PASS}',roles:[{role:'readWrite',db:'${DB_NAME}'}]})"
  printf '\nsecurity:\n  authorization: enabled\n' >> /etc/mongod.conf
  systemctl restart mongod
  MONGO_URI_LINE="mongodb://${DB_USER}:${DB_PASS}@127.0.0.1:27017/${DB_NAME}?authSource=${DB_NAME}"
  {
    echo "Generated $(date -Iseconds): MongoDB user ${DB_USER}"
    echo "DB_PASS=${DB_PASS}"
    echo "MONGO_URI=${MONGO_URI_LINE}"
  } | tee -a /root/.mongo-app-credentials
  chmod 600 /root/.mongo-app-credentials
  echo "    -> Mongo credentials also saved to /root/.mongo-app-credentials"
fi

# 2 GB swap + kernel tuning
if [ ! -f /swapfile ]; then
  fallocate -l 2G /swapfile && chmod 600 /swapfile
  mkswap /swapfile && swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi
grep -q 'vm.swappiness' /etc/sysctl.conf \
  && sed -i 's/^vm.swappiness=.*/vm.swappiness=10/' /etc/sysctl.conf \
  || echo 'vm.swappiness=10' >> /etc/sysctl.conf
grep -q 'vm.vfs_cache_pressure' /etc/sysctl.conf \
  && sed -i 's/^vm.vfs_cache_pressure=.*/vm.vfs_cache_pressure=50/' /etc/sysctl.conf \
  || echo 'vm.vfs_cache_pressure=50' >> /etc/sysctl.conf
sysctl -w vm.swappiness=10 >/dev/null && sysctl -w vm.vfs_cache_pressure=50 >/dev/null

# Unattended security upgrades with auto-reboot for kernel patches
apt-get install -y unattended-upgrades apt-listchanges
cat > /etc/apt/apt.conf.d/50unattended-upgrades << 'UUEOF'
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-WithUsers "false";
Unattended-Upgrade::Automatic-Reboot-Time "03:30";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
// Unattended-Upgrade::Mail "admin@example.com";
Unattended-Upgrade::SyslogEnable "true";
UUEOF
cat > /etc/apt/apt.conf.d/20auto-upgrades << 'AUEOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
AUEOF
systemctl enable --now apt-daily.timer apt-daily-upgrade.timer

# UFW firewall + Caddy + PM2 boot
ufw allow OpenSSH && ufw allow 80/tcp && ufw allow 443/tcp && ufw --force enable
install -m 0644 "$(dirname "$0")/Caddyfile" /etc/caddy/Caddyfile
systemctl reload caddy || systemctl restart caddy
env PATH="$PATH:/usr/bin" pm2 startup systemd -u "${DEPLOY_USER}" --hp "/home/${DEPLOY_USER}"

echo "✅  Bootstrap complete. Next: add GitHub Actions public key + repo deploy key, clone repo, write .env, run deploy.sh"
```

**If Mongo is on Atlas instead of local:** delete the entire "MongoDB 8.0 Community" and "MongoDB
app user + enable auth" blocks above. `MONGO_URI` becomes an Atlas `mongodb+srv://` connection
string supplied directly as a secret — nothing to generate or store on the VM.

---

## deploy/deploy.sh

No migration step — Mongoose has no schema migrations. If the app seeds startup data (an initial
admin user, default config), that happens inside the app itself on boot, not here; just make sure
that seeding logic is idempotent.

```bash
#!/usr/bin/env bash
# Per-deploy script. Runs on the VM as the deploy user.
# Triggered by .github/workflows/deploy.yml or invoked manually.
# Set SKIP_GIT=1 when the caller has already done git reset (e.g. the CI workflow).
set -euo pipefail

APP_DIR="${APP_DIR:-{{APP_DIR}}}"
BRANCH="${BRANCH:-main}"
SKIP_GIT="${SKIP_GIT:-0}"

cd "${APP_DIR}"

if [[ "$SKIP_GIT" != "1" ]]; then
  echo "==> Fetching latest code"
  git fetch --prune origin
  git reset --hard "origin/${BRANCH}"
fi

echo "==> Installing production dependencies"
cd "${APP_DIR}/{{APP_SUBDIR}}"   # drop this cd if the app is at the repo root
npm ci --omit=dev

echo "==> Reloading PM2"
if pm2 describe {{APP_NAME}} >/dev/null 2>&1; then
  pm2 reload "${APP_DIR}/ecosystem.config.cjs" --update-env
else
  pm2 start "${APP_DIR}/ecosystem.config.cjs"
  pm2 save
fi

echo "==> Deploy complete"
pm2 status {{APP_NAME}}
```

---

## deploy/Caddyfile

Every block is written multi-line, including the single-subdirective `request_body` block —
Caddy's parser rejects `request_body { max_size 20MB }` on one line with
`Unexpected next token after '{' on same line`. Validate with `caddy validate` before restarting.

```
{{DOMAIN}} {
    reverse_proxy localhost:{{PORT}}
    encode gzip
    request_body {
        max_size 20MB
    }
    log {
        output file /var/log/caddy/{{APP_NAME}}.log {
            roll_size 50MB
            roll_keep 7
        }
        format json
    }
}
```

(Remove the `request_body` block entirely if the app doesn't accept file uploads.)

---

## deploy/backup.sh

```bash
#!/usr/bin/env bash
# Nightly MongoDB backup. Add to root crontab:
#   0 2 * * *  {{APP_DIR}}/deploy/backup.sh >> {{LOG_DIR}}/backup.log 2>&1
# Retention is dual-bounded: age limit (14d) AND count limit (10) — whichever is stricter.
# Restore with: mongorestore --uri="$MONGO_URI" --gzip --archive=<file> --drop
set -euo pipefail

ENV_FILE="${ENV_FILE:-{{APP_DIR}}/{{APP_SUBDIR}}/.env}"
BACKUP_DIR="${BACKUP_DIR:-/var/backups/{{APP_NAME}}}"
RETENTION_DAYS="${RETENTION_DAYS:-14}"
RETENTION_COUNT="${RETENTION_COUNT:-10}"
# GCS_BUCKET="${GCS_BUCKET:-gs://{{APP_NAME}}-backups}"

MONGO_URI="$(grep -E '^MONGO_URI=' "$ENV_FILE" | cut -d= -f2-)"
[[ -z "$MONGO_URI" ]] && { echo "MONGO_URI not found in ${ENV_FILE}" >&2; exit 1; }

install -d -m 0750 "$BACKUP_DIR"
TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
OUTFILE="${BACKUP_DIR}/{{DB_NAME}}-${TIMESTAMP}.archive.gz"

echo "[$(date -Iseconds)] Dumping to ${OUTFILE}"
mongodump --uri="$MONGO_URI" --gzip --archive="$OUTFILE"
chmod 0640 "$OUTFILE"
# gsutil cp "$OUTFILE" "${GCS_BUCKET}/"  # uncomment once GCS bucket is provisioned

echo "[$(date -Iseconds)] Pruning backups older than ${RETENTION_DAYS} days"
find "$BACKUP_DIR" -name '{{DB_NAME}}-*.archive.gz' -mtime "+${RETENTION_DAYS}" -delete

echo "[$(date -Iseconds)] Pruning excess backups beyond last ${RETENTION_COUNT}"
find "$BACKUP_DIR" -name '{{DB_NAME}}-*.archive.gz' -printf '%T@ %p\0' \
  | sort -z -rn \
  | awk -v keep="$RETENTION_COUNT" 'BEGIN{RS=ORS="\0"} NR>keep{print $2}' \
  | xargs -0 -r rm -v

echo "[$(date -Iseconds)] Backup complete"
```

---

## .github/workflows/deploy.yml

The env block in the heredoc must match the Phase 0 audit exactly — every var the app actually
reads via `process.env`, not a guessed list. The example below shows a typical MongoDB app's vars;
add/remove lines to match what was actually found.

```yaml
name: Deploy to GCP VM

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-production
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      # GitHub substitutes ${{ secrets.* }} before the shell runs — even inside
      # a single-quoted heredoc — so the file gets real values every deploy.
      - name: Build .env and deploy to VM
        env:
          SSH_PRIVATE_KEY: ${{ secrets.VM_SSH_KEY }}
          VM_HOST:         ${{ secrets.VM_HOST }}
          VM_USER:         ${{ secrets.VM_USER }}
          VM_PORT:         ${{ secrets.VM_SSH_PORT }}
        run: |
          # Prepare SSH key
          mkdir -p ~/.ssh
          printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/id_deploy
          chmod 600 ~/.ssh/id_deploy
          ssh-keyscan -p "${VM_PORT:-22}" "$VM_HOST" >> ~/.ssh/known_hosts 2>/dev/null

          # Build .env with real secret values on the runner
          cat > /tmp/vm.env << 'ENVEOF'
          PORT=${{ secrets.PORT }}
          NODE_ENV=${{ secrets.NODE_ENV }}
          MONGO_URI=${{ secrets.MONGO_URI }}
          JWT_SECRET=${{ secrets.JWT_SECRET }}
          CLIENT_URL=${{ secrets.CLIENT_URL }}
          ENVEOF
          # Add every other secret the Phase 0 audit found (e.g. ADMIN_MAIL, ADMIN_PASSWORD, EMAIL_USER)

          SSH="ssh -i ~/.ssh/id_deploy -p ${VM_PORT:-22} $VM_USER@$VM_HOST"
          SCP="scp -i ~/.ssh/id_deploy -P ${VM_PORT:-22}"

          # Sequence: git reset → copy .env → deploy (SKIP_GIT=1 because git already done)
          $SSH "cd {{APP_DIR}} && git fetch --prune origin && git reset --hard origin/main"
          $SCP /tmp/vm.env "$VM_USER@$VM_HOST:{{APP_DIR}}/{{APP_SUBDIR}}/.env"
          $SSH "chmod 600 {{APP_DIR}}/{{APP_SUBDIR}}/.env && SKIP_GIT=1 bash {{APP_DIR}}/deploy/deploy.sh"
```

Note: pushing this file for the first time requires the `workflow` OAuth scope on the pushing
token/credential — see the Phase 1 note in SKILL.md if the push is rejected.
