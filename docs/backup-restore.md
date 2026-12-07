# Pangolin Backup & Disaster Recovery Guide

When rebuilding a server from scratch or migrating to a new VPS, follow this guide to restore all your existing Pangolin users, organizations, targets, and tunnels.

---

## 1. What Needs to be Backed Up?

Four items are required for a complete restore:
1. `config/db/` (SQLite database files with users, organizations, and tunnel definitions)
2. `config/key` (Gerbil WireGuard private key)
3. `config/config.yml` (Contains `server.secret` for existing sessions/tokens)
4. `config/traefik/dynamic_config.yml` (Contains `crowdsecLapiKey`; or re-register the bouncer after restore)

---

## 2. Backup Procedure

From inside `/opt/pangolin`:
```bash
# Create an encrypted archive of database, keys, and secrets
tar -czf - config/db/ config/key config/config.yml config/traefik/dynamic_config.yml | gpg -c --cipher-algo AES256 -o pangolin-backup-$(date +%F).tar.gz.gpg
```

Save this `.tar.gz.gpg` file securely off-site (e.g. S3 or encrypted local storage).

---

## 3. Restore Procedure on a Fresh VPS

### Step 1: Deploy Fresh Stack
Deploy the stack as documented in the main README:
```bash
export PANGOLIN_DOMAIN="pangolin.yourdomain.com"
export PANGOLIN_BASE_DOMAIN="yourdomain.com"
export LETSENCRYPT_EMAIL="admin@yourdomain.com"

./deploy.sh
```

### Step 2: Stop Services & Restore Files
```bash
# 1. Stop Pangolin and Gerbil
docker compose stop pangolin gerbil

# 2. Extract your encrypted backup into config/
gpg -d pangolin-backup-YYYY-MM-DD.tar.gz.gpg | tar -xzvf -

# 3. Start services
docker compose start pangolin gerbil
```

All connected clients, WireGuard tunnels, and user sessions will immediately reconnect without re-configuration.
