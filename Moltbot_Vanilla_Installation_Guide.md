# Moltbot Installation Guide (Standard/Vanilla Server)

**Target OS:** Ubuntu 22.04 / 24.04 (No Control Panel)  
**App:** Moltbot (OpenClaw)

---

## 1. Prerequisites
- **RAM:** 4GB+ Required (Verified). Do not attempt on 1GB/2GB instances.
- **Root Access:** `sudo` or `root` user.

## 2. Server Preparation

### A. Install Docker & Git
```bash
apt-get update && apt-get upgrade -y
apt-get install -y git curl

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

### B. Firewall Setup (UFW)
Unlock the Gateway ports so external services (webhooks) can reach Moltbot.
```bash
ufw allow 22/tcp       # SSH (Don't lock yourself out!)
ufw allow 80/tcp       # HTTP
ufw allow 443/tcp      # HTTPS
ufw allow 18789/tcp    # Moltbot Gateway
ufw allow 18790/tcp    # Moltbot Bridge
ufw enable
```

---

## 3. Installation Steps

### A. Clone Repository
```bash
cd /root
git clone https://github.com/moltbot/moltbot.git
cd moltbot
```

### B. PROACTIVE FIX: Create Data Dirs & Permissions
Moltbot runs inside Docker as a non-root user (`node`, UID 1000). To prevent `EACCES: permission denied` errors during setup:

```bash
# 1. Create the persistent data directory on the host
mkdir -p /root/.openclaw/workspace

# 2. Assign ownership to UID 1000 (Node user)
chown -R 1000:1000 /root/.openclaw

# 3. Open permissions (fall back safety)
chmod -R 777 /root/.openclaw
```

### C. Run Setup Wizard
```bash
./docker-setup.sh
```
*Follow the on-screen prompts to enter your OpenAI/Anthropic/Gemini API keys.*

### D. Install Native CLI Helper (STRONGLY RECOMMENDED)
Avoid typing long `docker compose` commands.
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

### E. CRITICAL: Sync Gateway Tokens
Ensure the app config matches the environment settings immediately after setup.
```bash
TOKEN=$(grep OPENCLAW_GATEWAY_TOKEN /root/moltbot/.env | cut -d'=' -f2)
sed -i "s/\"token\": \".*\"/\"token\": \"$TOKEN\"/" /root/.openclaw/openclaw.json
docker compose restart openclaw-gateway
```

---

## 4. Post-Installation Configuration

### A. Connect Telegram (Via CLI)
1.  Create a bot with `@BotFather` on Telegram.
2.  Run this command inside the container:
    ```bash
    docker compose run --rm openclaw-cli providers add --provider telegram --token "123456:ABC-YourTokenHere"
    ```

### B. Pairing (Security/Handshake)
New users are ignored until paired.

**Method 1: Telegram (Easiest)**
1. Send a message to your bot.
2. Check logs for the **Pairing Code** (`docker compose logs -f openclaw-gateway`).
3. Approve yourself:
   ```bash
   openclaw pairing approve telegram <PAIRING_CODE>
   ```

**Method 2: Manual Pairing Hack (For Dashboard/CLI)**
If the dashboard says "Unauthorized" even with the correct token:
```bash
# Force authorization manually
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
   ssh -L 18789:localhost:18789 root@YOUR_SERVER_IP -N
   ```
2. **Open the Dashboard Link:**
   ```
   http://localhost:18789/?token=YOUR_TOKEN_HERE
   ```

---

## 5. Troubleshooting

**"Snapshot does not exist" / Build Fails**
If `docker build` crashes with weird snapshot errors, reset the builder:
```bash
systemctl restart docker
docker builder prune --all --force
```

**"Permission Denied" on Startup**
Admin was reset? Re-apply permissions:
```bash
chown -R 1000:1000 /root/.openclaw
chmod -R 777 /root/.openclaw
restart docker
```
