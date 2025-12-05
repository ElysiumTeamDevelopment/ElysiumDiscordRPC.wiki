# 🎮 ElysiumDiscordRPC - Complete Guide

**Discord Rich Presence for Ren'Py games — from installation to advanced usage**

> 📌 **Ren'Py Version:** 8.4+  
> 📌 **Difficulty:** Beginner-friendly  
> 📌 **Installation Time:** ~15 minutes

---

## 🤔 What is this?

**ElysiumDiscordRPC** is a module that shows your game status in Discord. When a player launches your visual novel, their Discord friends see:

- 🎮 Your game's name
- 📍 Current chapter/scene
- 👤 Which character they're talking to
- 🖼️ A nice image of your game
- ⏱️ How long they've been playing

**Example of how it looks in Discord:**

```
┌─────────────────────────────────┐
│  🎮 Playing My Awesome Game    │
│  ─────────────────────────────  │
│  [IMAGE]      Chapter 2        │
│               Talking to Alice  │
│               ⏱️ 01:23:45       │
│                                 │
│  [Play Game] [Developer Site]  │
└─────────────────────────────────┘
```

---

## 📚 Wiki Contents

### 🚀 Getting Started
1. **[[Quick Start|Quick-Start]]** — 10-minute setup (for the impatient)
2. **[[Detailed Installation|Installation]]** — step-by-step guide with screenshots
3. **[[Creating Discord Application|Discord-App-Setup]]** — how to get Application ID

### ⚙️ Configuration
4. **[[Basic Configuration|Basic-Configuration]]** — minimal setup
5. **[[Advanced Configuration|Advanced-Configuration]]** — all module features
6. **[[Adding Images|Adding-Images]]** — how to upload images to Discord

### 💻 Using in Your Game
7. **[[Usage in Scripts|Usage-In-Scripts]]** — how to update status in game
8. **[[CDS Commands|CDS-Commands]]** — simple syntax without Python
9. **[[API Functions|API-Functions]]** — complete function reference

### 🎨 Integration
10. **[[Adding to Settings Menu|Settings-Menu]]** — enable/disable button
11. **[[Automatic Tracking|Auto-Tracking]]** — automatic status updates

### 🔧 Troubleshooting
12. **[[Common Errors|Common-Errors]]** — solutions to typical problems
13. **[[FAQ|FAQ]]** — frequently asked questions

---

## ⚡ Super Quick Start (5 minutes)

If you just want to try it out — here are the minimum steps:

### Step 1: Download Files
Download the [latest release](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/releases) and extract it.

### Step 2: Copy to Project
Copy these files to your project's `game/` folder:
- `discord_rpc_ren.py`
- `discord_rpc_api_ren.py`
- `discord_rpc_config.rpy`

### Step 3: Install Library
Open command prompt in your project folder and run:
```bash
pip install pypresence --target game/python-packages
```

### Step 4: Get Application ID
1. Go to https://discord.com/developers/applications
2. Click "New Application"
3. Enter your game's name
4. Copy the **Application ID**

### Step 5: Configure
Open `game/discord_rpc_config.rpy` and replace:
```python
define discord_config.application_id = "PASTE_YOUR_ID_HERE"
define discord_config.game_name = "Your Game Name"
```

### Step 6: Done!
Launch your game — Discord status should appear!

---

## 📋 Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Ren'Py** | 8.0 | 8.4+ |
| **Python** | 3.9 | 3.11+ |
| **Discord** | Installed | Latest version |
| **OS** | Windows 10 / macOS 10.15 / Linux | Any modern |

---

## 📦 What's Included

| File | Description | Required? |
|------|-------------|-----------|
| `discord_rpc_ren.py` | Main module | ✅ Yes |
| `discord_rpc_api_ren.py` | API functions | ✅ Yes |
| `discord_rpc_config.rpy` | Configuration | ✅ Yes |
| `discord_rpc_settings.rpy` | Settings screen | ❌ No |
| `discord_rpc_reliability_ren.py` | Reliability features | ❌ No |
| `libs/01-discord-rpc_ren.py` | CDS commands | ❌ No |

---

## 🆘 Need Help?

- 📖 Read the **[[FAQ|FAQ]]**
- 🐛 Create an [Issue on GitHub](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/issues)
- 💬 Ask in the [Ren'Py Discord community](https://discord.gg/renpy)

---

## 📄 License

MIT License — use freely in any projects, commercial and non-commercial.

---

**Next step:** [[Quick Start|Quick-Start]] →
