# 📦 Detailed Installation Guide

**Complete step-by-step installation with explanations for Ren'Py beginners.**

---

## 📋 System Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **Ren'Py** | 8.0 | 8.4+ | Older versions may work but untested |
| **Python** | 3.9 | 3.11+ | Built into Ren'Py 8.x |
| **Discord** | Any | Latest | Must be running during gameplay |
| **OS** | Win 10 / macOS 10.15 / Linux | Any modern | All platforms supported |
| **Internet** | Required | Required | Only for initial Discord setup |

---

## 🗂️ Understanding the Module Structure

ElysiumDiscordRPC has **Core** and **Optional** components:

### Core Files (Required)
These 3 files are **mandatory** for the module to work:

| File | Purpose |
|------|---------|
| `discord_rpc_ren.py` | Main module — handles Discord connection |
| `discord_rpc_api_ren.py` | API functions — easy-to-use status updates |
| `discord_rpc_config.rpy` | Configuration — all your settings |

### Optional Files
These add extra features but aren't required:

| File | Purpose | When to Use |
|------|---------|-------------|
| `discord_rpc_settings.rpy` | Built-in settings screen | If you want a ready-made UI |
| `discord_rpc_reliability_ren.py` | Enhanced error handling | For production games |
| `libs/01-discord-rpc_ren.py` | CDS commands | For cleaner script syntax |
| `discord_rpc_test.rpy` | Testing tools | During development only |

---

## 📥 Step 1: Download the Module

### Method A: GitHub Releases (Recommended for Beginners)

1. Go to: https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/releases
2. Find the latest release
3. Download one of:
   - `ElysiumDiscordRPC-core.zip` — Core files only
   - `ElysiumDiscordRPC-full.zip` — All files included
4. Extract the ZIP file

### Method B: Git Clone (For Developers)

```bash
git clone https://github.com/ElysiumDevelopment/ElysiumDiscordRPC.git
```

### Method C: Download ZIP from GitHub

1. Go to: https://github.com/ElysiumDevelopment/ElysiumDiscordRPC
2. Click green "Code" button
3. Click "Download ZIP"
4. Extract the ZIP file

---

## 📁 Step 2: Copy Files to Your Project

### Minimal Installation (Core Only)

Copy these files to your `game/` folder:

```
YourRenPyProject/
├── game/
│   ├── discord_rpc_ren.py          ← COPY
│   ├── discord_rpc_api_ren.py      ← COPY
│   ├── discord_rpc_config.rpy      ← COPY
│   ├── script.rpy                  (your files)
│   ├── options.rpy                 (your files)
│   └── screens.rpy                 (your files)
└── ...
```

### Full Installation (All Features)

```
YourRenPyProject/
├── game/
│   ├── discord_rpc_ren.py          ← COPY
│   ├── discord_rpc_api_ren.py      ← COPY
│   ├── discord_rpc_config.rpy      ← COPY
│   ├── discord_rpc_settings.rpy    ← COPY (optional)
│   ├── discord_rpc_reliability_ren.py  ← COPY (optional)
│   ├── libs/
│   │   └── 01-discord-rpc_ren.py   ← COPY (optional, for CDS)
│   ├── script.rpy
│   └── ...
└── ...
```

### ⚠️ Important Notes

1. **File names matter!** Don't rename the files.
2. **Keep the `_ren.py` suffix!** Ren'Py needs this to recognize Python files.
3. **The `libs/` folder** is optional — only needed for CDS commands.

---

## 📚 Step 3: Install pypresence Library

The module needs the `pypresence` library to communicate with Discord.

### What is pypresence?
It's a Python library that handles the Discord Rich Presence protocol. Without it, the module can't connect to Discord.

### Installation Methods

#### Method A: Using pip (Most Common)

**Windows (Command Prompt):**
```cmd
cd C:\Path\To\YourRenPyProject
pip install pypresence --target game/python-packages
```

**Windows (PowerShell):**
```powershell
cd C:\Path\To\YourRenPyProject
pip install pypresence --target game/python-packages
```

**Mac/Linux (Terminal):**
```bash
cd /path/to/YourRenPyProject
pip install pypresence --target game/python-packages
```

#### Method B: Using uv (Faster)

If you have [uv](https://github.com/astral-sh/uv) installed:
```bash
cd /path/to/YourRenPyProject
uv pip install pypresence --target game/python-packages
```

#### Method C: Using pip3 (If pip doesn't work)

```bash
pip3 install pypresence --target game/python-packages
```

#### Method D: Manual Installation

1. Download pypresence from [PyPI](https://pypi.org/project/pypresence/#files)
2. Extract the archive
3. Copy the `pypresence` folder to `game/python-packages/`

### Verify Installation

After installation, check that this folder exists:
```
game/python-packages/pypresence/__init__.py
```

If it does, you're good!

---

## 🔧 Step 4: Create Discord Application

You need a Discord Application to get an **Application ID**.

### 4.1 Go to Discord Developer Portal

Open: https://discord.com/developers/applications

Log in with your Discord account.

### 4.2 Create New Application

1. Click **"New Application"** button (top right)
2. Enter your **game's name**
3. Accept the Terms of Service
4. Click **"Create"**

### 4.3 Copy Application ID

1. You're now on the "General Information" page
2. Find **"APPLICATION ID"**
3. Click the **"Copy"** button next to it

**Example Application ID:** `1156789012345678901`

### 4.4 (Optional) Add Images

To show custom images in Discord:

1. Go to **"Rich Presence"** in the left menu
2. Click **"Art Assets"**
3. Click **"Add Image(s)"**
4. Upload your images (512x512px recommended)
5. Give each image a **name** (you'll use this in config)

**More details:** [[Adding Images|Adding-Images]]

---

## ⚙️ Step 5: Configure the Module

Open `game/discord_rpc_config.rpy` in a text editor.

### Required Settings

Find and update these lines:

```python
# REQUIRED: Your Discord Application ID
define discord_config.application_id = "YOUR_ID_HERE"

# RECOMMENDED: Your game's name
define discord_config.game_name = "Your Game Name"
```

**Example:**
```python
define discord_config.application_id = "1156789012345678901"
define discord_config.game_name = "My Visual Novel"
```

### Save the File

Make sure to save after editing!

---

## ✅ Step 6: Verify Installation

### 6.1 Launch Your Game

1. Make sure **Discord is running**
2. Open your project in Ren'Py
3. Click **"Launch Project"**

### 6.2 Check Console Output

In the Ren'Py console, you should see:
```
✅ Discord RPC Configuration is valid
```

If you see errors, check [[Common Errors|Common-Errors]].

### 6.3 Check Discord

Look at your Discord profile — you should see:
- Your game name
- "In main menu" status
- Elapsed time

### 6.4 Test Status Update

In the Ren'Py console (Shift+O), type:
```python
discord_set_custom("Test Status", "Testing")
```

Your Discord status should update!

---

## 🎉 Installation Complete!

You've successfully installed ElysiumDiscordRPC!

---

## 📚 Next Steps

1. **[[Basic Configuration|Basic-Configuration]]** — Customize your setup
2. **[[Usage in Scripts|Usage-In-Scripts]]** — Add status updates to your game
3. **[[Adding Images|Adding-Images]]** — Add custom images

---

## ❓ Troubleshooting

### "ModuleNotFoundError: No module named 'pypresence'"
- pypresence not installed correctly
- Re-run the pip install command
- Check the folder structure

### "Discord RPC Configuration ERRORS"
- Application ID is wrong or missing
- Make sure it's a string with quotes: `"1234567890123456789"`

### "Discord not found"
- Discord isn't running
- Start Discord before launching the game

### Game won't start
- Check for syntax errors in .rpy files
- Make sure all files are copied correctly

**More help:** [[Common Errors|Common-Errors]]

---

← [[Quick Start|Quick-Start]] | [[Discord App Setup|Discord-App-Setup]] →
