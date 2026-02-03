# 🎥 YouTube Script: "How I Built an 'Unlimited' Free AI Agent (That Never Crashes)"

**Video Title**: Build a Self-Healing AI Agent for $0/Month (Moltbot Setup Guide)
**Target Audience**: Developers, automation enthusiasts, AI tinkerers.

---

## [0:00] Intro: The Problem with AI Agents
**(Visual: Screen showing an OpenAI bill for $50+ or an agent crashing with "Rate Limit Exceeded")**

**Host**: "If you've ever tried to run an autonomous AI agent like OpenClaw or AutoGPT 24/7, you know the pain. Either you wake up to a massive API bill, or you wake up to a broken bot because you hit a free tier rate limit."

**(Visual: Moltbot logo/Dashbord showing "Cost: $0.00" and "Status: Online")**

**Host**: "Today, I'm showing you the exact architecture I built for 'Moltbot'. It uses a 'Cascade Strategy'. It runs on high-performance FREE models from OpenRouter and Groq 90% of the time... but here's the secret sauce: I built a **Circuit Breaker**."

**Host**: "If the free tier fails? Boom. It instantly auto-switches to a paid fallback so it never stops working. Let's build it."

---

## [1:30] Prerequisites
**(Visual: Bulleted list on screen)**

**Host**: "You'll need three things:"
1.  "A VPS or local machine with Docker installed."
2.  "Free accounts on OpenRouter and Groq."
3.  "A paid DeepSeek or OpenAI account (with just $5 credit for emergencies)."

---

## [2:15] Step 1: Unfortunately, The Config
**(Visual: Screen recording of `openclaw.json`)**

**Host**: "First, we configure our models. But we don't just dump them in. We create a priority list."

*   "Priority 1: `glm-4.5-air` on OpenRouter. 128k context, totally free."
*   "Priority 2: `llama-3.3-70b` on Groq. Fast as lightning."
*   "Priority 3: `deepseek-v3`. Cheap, smart, but paid."

**Host**: "Copy the config from the description below. Just plug your keys in."

---

## [4:00] Step 2: The "Circuit Breaker" Script
**(Visual: VS Code showing the Python script)**

**Host**: "This is the magic. Most agents just crash when they hit a 429 error. We're going to write a watchdog script."

**Host**: "It's a simple Python script called `monitor_keys.sh`. It sits in the background and watches the Docker logs like a hawk."

**(Visual: Zoom in on the code)**
> `if "429" in logs: switch_to_deepseek()`

**Host**: "The moment it sees 'Rate Limit Exceeded', it edits the config file *for you* and restarts the bot on the paid tier. No manual intervention."

---

## [6:30] Step 3: Launching It
**(Visual: Terminal window)**

**Host**: "Let's fire it up."

```bash
docker compose up -d
nohup ./monitor_keys.sh &
```

**(Visual: Agent responding to a "Hello" message)**

**Host**: "It's alive! And right now, it's costing me zero dollars."

---

## [7:45] The Stress Test (Demo)
**(Visual: Host rapidly sending requests to the bot)**

**Host**: "Now, let's force a failure. I'm going to spam requests until OpenRouter cuts me off."

**(Visual: Fast forward. Suddenly, terminal text: `⚠️ Error detected! Triggering Circuit Breaker...`)**

**Host**: "There it is! The watchdog saw the error. The bot restarted..."

**(Visual: Bot replies: "I am back online using DeepSeek V3.")**

**Host**: "And it switched to DeepSeek automatically. The agent survived."

---

## [9:00] Outro
**Host**: "That is how you build an invincible, cheap AI agent. The code is on my GitHub—link in description. Go fork it, break it, and let me know what you build."

**Host**: "Don't forget to like and subscribe for more AI engineering tutorials. See ya."
