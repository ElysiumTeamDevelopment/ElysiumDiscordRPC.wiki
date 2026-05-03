# ⚡ Quick Start Guide

**Get Discord Rich Presence working in your Ren'Py game in 10 minutes!**

---

## 📋 Before You Start

Make sure you have:
- ✅ A Ren'Py 8.4+ project
- ✅ Discord installed and running
- ✅ A Discord account
- ✅ Internet connection

---

## Step 1: Download the Module

### Option A: Download Release (Recommended)
1. Go to [Releases page](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/releases)
2. Download `ElysiumDiscordRPC-vX.X.X.zip`
3. Extract the archive

### Option B: Clone Repository
```bash
git clone https://github.com/ElysiumDevelopment/ElysiumDiscordRPC.git
```

---

## Step 2: Copy Files to Your Project

Copy these **3 required files** to your `game/` folder:

```
YourRenPyProject/
└── game/
    ├── discord_rpc_ren.py          ← Copy this
    ├── discord_rpc_api_ren.py      ← Copy this
    ├── discord_rpc_config.rpy      ← Copy this
    ├── script.rpy                  (your existing files)
    └── ...
```

**That's it for the core files!**

---

## Step 3: Install pypresence Library

Open **Command Prompt** (Windows) or **Terminal** (Mac/Linux) in your project folder.

### Windows:
```cmd
cd C:\Path\To\YourRenPyProject
pip install pypresence --target game/python-packages
```

### Mac/Linux:
```bash
cd /path/to/YourRenPyProject
pip install pypresence --target game/python-packages
```

### Using uv (if you have it):
```bash
uv pip install pypresence --target game/python-packages
```

**After installation, your folder should look like:**
```
YourRenPyProject/
└── game/
    ├── python-packages/
    │   └── pypresence/          ← This folder should exist
    │       ├── __init__.py
    │       └── ...
    ├── discord_rpc_ren.py
    ├── discord_rpc_api_ren.py
    └── discord_rpc_config.rpy
```

---

## Step 4: Create Discord Application

1. **Go to Discord Developer Portal:**
   https://discord.com/developers/applications

2. **Click "New Application"**
   
   ![New Application Button](https://i.imgur.com/placeholder.png)

3. **Enter your game's name** and click "Create"

4. **Copy the Application ID:**
   - Look for "APPLICATION ID" on the General Information page
   - Click "Copy" button next to it
   
   ![Application ID Location](https://i.imgur.com/placeholder.png)

**⚠️ Keep this ID safe — you'll need it in the next step!**

---

## Step 5: Configure the Module

Open `game/discord_rpc_config.rpy` in any text editor.

Find these lines near the top:
```python
define discord_config.application_id = "1234567890123456789"
define discord_config.game_name = None
```

Replace with your values:
```python
define discord_config.application_id = "YOUR_APPLICATION_ID_HERE"
define discord_config.game_name = "Your Game Name"
```

**Example:**
```python
define discord_config.application_id = "1156789012345678901"
define discord_config.game_name = "My Visual Novel"
```

**Save the file!**

---

## Step 6: Test It!

1. **Make sure Discord is running**
2. **Launch your Ren'Py project**
3. **Check Discord** — you should see your game status!

### What you should see in Discord:
- Your game name
- "In main menu" status
- Time elapsed

### What you should see in Ren'Py console:
```
✅ Discord RPC Configuration is valid
```

---

## 🎉 Congratulations!

You've successfully installed ElysiumDiscordRPC!

---

## What's Next?

### Add Status Updates to Your Script

Open your `script.rpy` and add status updates:

```python
label start:
    # Set status when game starts
    $ discord_set_custom("Starting adventure", "Prologue")
    
    "Welcome to my game!"
    
    # Update status during dialogue
    $ discord_set_dialogue("Alice", "Living Room")
    
    alice "Hello! Nice to meet you!"
    
    # Update status for chapters
    $ discord_set_in_game("Chapter 1", "Alice")
    
    "The story continues..."
```

### Learn More
- [[Basic Configuration|Basic-Configuration]] — customize your setup
- [[Usage in Scripts|Usage-In-Scripts]] — all the ways to update status
- [[Settings Menu|Settings-Menu]] — add connect/disconnect buttons to preferences
- [[Adding Images|Adding-Images]] — add custom images to Discord

---

## ❌ Something Not Working?

### "pypresence not available"
→ Library not installed correctly. Re-run the pip install command.

### "Discord RPC Configuration ERRORS"
→ Check your Application ID is correct (17-19 digits).

### No status in Discord
→ Make sure Discord is running before launching the game.

**More help:** [[Common Errors|Common-Errors]]

---

← [[Home]] | [[Detailed Installation|Installation]] →
