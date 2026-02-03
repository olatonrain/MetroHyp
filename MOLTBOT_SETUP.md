# 🤖 Moltbot: The "Zero-Cost" Autonomous Agent Configuration

**Moltbot** is a self-hosted autonomous AI agent built on the OpenClaw gateway. This configuration implements a **Cost-Optimized Cascade Strategy** that maximizes proper usage of Free Tier models (OpenRouter, Groq) while maintaining a high-intelligence fallback (DeepSeek) for critical reliability.

## 🧠 The "80/10/10" Architecture

We treat AI compute like a utility with failover redundency.

1.  **Tier 1 (The Workhorse - 80%)**: **OpenRouter Free Tier**
    *   **Models**: `z-ai/glm-4.5-air:free` (131k context), `deepseek-r1`, `qwen-2.5-coder`.
    *   **Logic**: Fast, huge context, $0 cost. Handles standard coding, chat, and automation.
2.  **Tier 2 (The Backup - 10%)**: **Groq Free Tier**
    *   **Models**: `llama-3.3-70b-versatile`, `mixtral-8x7b`.
    *   **Logic**: If OpenRouter is slow or down, we failover to Groq's blindingly fast hardware.
3.  **Tier 3 (The Circuit Breaker - 10%)**: **DeepSeek V3 (Paid)**
    *   **Models**: `deepseek/deepseek-chat`.
    *   **Logic**: If *everything* free fails (Rate Limits, 429s), the "Circuit Breaker" triggers and locks the agent to the paid API. This ensures the agent never "dies" mid-task.

---

## 🛠️ Configuration (`openclaw.json`)

This is the core config file. Replace `YOUR_KEY` with your actual API keys.

```json
{
  "auth": {
    "profiles": {
      "openrouter:default": { "provider": "openrouter", "mode": "api_key" },
      "groq:default": { "provider": "groq", "mode": "api_key" },
      "deepseek:default": { "provider": "deepseek", "mode": "api_key" }
    }
  },
  "models": {
    "providers": {
      "openrouter": {
        "baseUrl": "https://openrouter.ai/api/v1",
        "apiKey": "sk-or-v1-YOUR-OPENROUTER-KEY",
        "models": [
          { "id": "z-ai/glm-4.5-air:free", "name": "GLM 4.5 Air (Free)" },
          { "id": "tng/deepseek-r1t2-chimera:free", "name": "DeepSeek R1 (Free)" }
        ]
      },
      "deepseek": {
        "baseUrl": "https://api.deepseek.com/v1",
        "apiKey": "sk-YOUR-DEEPSEEK-KEY",
        "models": [
          { "id": "deepseek-chat", "name": "DeepSeek V3 (Paid)" }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "openrouter/z-ai/glm-4.5-air:free"
      },
      "thinkingDefault": "off"
    }
  }
}
```

---

## 🛡️ The "Circuit Breaker" System

Managing free tier limits requires active monitoring. We run a background service that watches the agent's logs.

### 1. The Watchdog (`monitor_keys.sh`)
Runs on the VPS. Greps the Docker logs for specific error codes (`429`, `Free tier limit`).

```bash
#!/bin/bash
while true; do
  # Check logs for Rate Limit or Auth errors
  if docker logs --tail 200 moltbot-gateway 2>&1 | grep -qE "429|Quota exceeded|401|free-models-per-day"; then
    echo "⚠️ Error detected! Triggering Circuit Breaker..."
    python3 /root/moltbot/rotate_keys.py
    # Sleep to prevent rapid flapping
    sleep 300
  fi
  sleep 30
done
```

### 2. The Switch (`rotate_keys.py`)
When triggered, this script does **not** try to guess the next free key. Instead, it prioritizes **availability**.

```python
import json, subprocess
CONFIG_FILE = "/root/.openclaw/openclaw.json"

def activate_circuit_breaker():
    data = json.load(open(CONFIG_FILE))
    
    # FORCE switch to Paid Tier
    print("🔌 Circuit Breaker Active: Switching to DeepSeek Paid")
    data["agents"]["defaults"]["model"]["primary"] = "deepseek/deepseek-chat"
    
    json.dump(data, open(CONFIG_FILE, "w"), indent=2)
    
    # Restart the Agent to apply changes
    subprocess.run(["docker", "compose", "restart", "openclaw-gateway"])

if __name__ == "__main__":
    activate_circuit_breaker()
```

---

## 🚀 Deployment

1.  **Clone & Install**:
    ```bash
    git clone https://github.com/your-repo/moltbot.git
    cd moltbot
    docker compose up -d
    ```

2.  **Add Keys**:
    Configured your keys in `openclaw.json`.

3.  **Start Watchdog**:
    ```bash
    nohup ./monitor_keys.sh &
    ```

Enjoy your (mostly) free autonomous agent!
