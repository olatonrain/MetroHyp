# Moltbot Installation Guide (MetroHyp Server)

**Server IP:** `194.163.188.217`  
**User:** `root`  
**OS:** Ubuntu 24.04 (HestiaCP installed)  
**App:** Moltbot (OpenClaw)

---

## 1. Prerequisites (Completed)
- **RAM:** 4GB+ Required (Verified).
- **Docker:** Installed & Service Running.
- **Git:** Installed.

## 2. Critical "Gotchas" & Fixes
We encountered and resolved several server-specific issues during installation. **If reinstalling, remember these:**

### A. Permission Errors (`EACCES`)
The Docker container (running as user `node` / UID 1000) cannot write to host directories created by `root`.
**Fix:** Force ownership of the data directory to UID 1000 and open permissions.
```bash
mkdir -p /root/.openclaw/workspace
chown -R 1000:1000 /root/.openclaw
chmod -R 777 /root/.openclaw
```

### B. Docker Build Cache Corruption
If the build fails with "snapshot does not exist", the builder cache is corrupted.
**Fix:**
```bash
systemctl restart docker
docker builder prune --all --force
```

### C. Firewall (HestiaCP)
HestiaCP blocks all non-standard ports by default. You **MUST** open ports `18789` (Gateway) and `18790` (Bridge).
**Fix:**
```bash
/usr/local/hestia/bin/v-add-firewall-rule ALLOW 0.0.0.0/0 18789,18790 TCP MOLTBOT
```

---

## 3. Standard Installation Commands

1. **Clone Repo:**
   ```bash
   git clone https://github.com/moltbot/moltbot.git
   cd moltbot
   ```

2. **Run Config Wizard:**
   ```bash
   ./docker-setup.sh
   # Follow prompts to enter OpenAI/Anthropic keys
   ```

3. **Verify Status:**
   ```bash
   docker compose ps
   # Check logs
   docker compose logs -f openclaw-gateway
   ```

4. **Install Native CLI Helper (STRONGLY RECOMMENDED):**
   This allows you to run `openclaw [command]` directly on the server without typing long `docker compose` strings.
   ```bash
   # Create the wrapper
   cat > /usr/local/bin/openclaw << 'EOF'
   #!/bin/bash
   # Pass through commands to Docker CLI and inject default connection info
   URL="ws://openclaw-gateway:18789"
   TOKEN=$(grep OPENCLAW_GATEWAY_TOKEN /root/moltbot/.env | cut -d'=' -f2)
   docker compose -f /root/moltbot/docker-compose.yml run --rm openclaw-cli "$@" --url "$URL" --token "$TOKEN"
   EOF
   chmod +x /usr/local/bin/openclaw
   ```

5. **CRITICAL: Sync Gateway Tokens:**
   Sometimes the `.env` token and the internal app config mismatch. Fix it immediately:
   ```bash
   TOKEN=$(grep OPENCLAW_GATEWAY_TOKEN /root/moltbot/.env | cut -d'=' -f2)
   sed -i "s/\"token\": \".*\"/\"token\": \"$TOKEN\"/" /root/.openclaw/openclaw.json
   docker compose restart openclaw-gateway
   ```

---

## 4. Connecting Channels (CLI)

Since the dashboard is optional, use the CLI inside Docker to manage bots.

### Telegram
1. Get Token from `@BotFather`.
2. Run:
   ```bash
   docker compose run --rm openclaw-cli providers add --provider telegram --token "YOUR_TOKEN_HERE"
   ```

### Pairing (Security/Handshake)
New users are ignored until paired.

**Method 1: Telegram (Easiest)**
1. Send a message to your bot.
2. Check logs for the **Pairing Code** (`docker compose logs -f openclaw-gateway`).
3. Approve yourself:
   ```bash
   openclaw pairing approve telegram <PAIRING_CODE>
   ```

**Method 2: Manual Pairing Hack (For Dashboard/CLI)**
If the dashboard says "Unauthorized" or "Pairing Required" even with the correct token, force authorization manually on the server:
```bash
# Approves any pending browser/CLI requests
python3 -c "
import json, os
p_path, pr_path = '/root/.openclaw/devices/pending.json', '/root/.openclaw/devices/paired.json'
if os.path.exists(p_path):
    with open(p_path, 'r') as f: p = json.load(f)
    if not p: exit()
    with open(pr_path, 'r') as f: pr = json.load(f) if os.path.exists(pr_path) else {}
    for k, v in p.items():
        pr[v['deviceId']] = {**v, 'approvedAtMs': 1769971278846}
    with open(pr_path, 'w') as f: json.dump(pr, f, indent=2)
    with open(p_path, 'w') as f: json.dump({}, f, indent=2)
    print('Manual pair successful.')
"
docker compose restart openclaw-gateway
```

---

## 5. Dashboard Access (Safe Mode)
The Gateway requires a "Secure Context" (Localhost or HTTPS).

1. **Start SSH Tunnel on your LOCAL machine:**
   ```bash
   ssh -L 18789:localhost:18789 root@194.163.188.217 -N
   ```
2. **Open the Dashboard Link:**
   ```
   http://localhost:18789/?token=YOUR_TOKEN_HERE
   ```
   *Note: Using the IP directly (http://194...) will result in a connection mismatch/error.*

---

## 6. Token Management

### A. View Current Token
The Master Admin Token is static and stored in your config file. It **does not change** automatically.
```bash
cat /root/moltbot/.env | grep TOKEN
```

### B. Generate a New Token
If you need to rotate your token for security:
```bash
# 1. Generate new token and update config
cd /root/moltbot
NEW_TOKEN=$(openssl rand -hex 32)
sed -i "s/^OPENCLAW_GATEWAY_TOKEN=.*/OPENCLAW_GATEWAY_TOKEN=$NEW_TOKEN/" .env

# 2. Restart to apply
docker compose restart
echo "New Token: $NEW_TOKEN"
```
