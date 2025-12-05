# ⚙️ Basic Configuration

**Essential settings to get your Discord Rich Presence working.**

---

## 📁 Configuration File

All settings are in one file: `game/discord_rpc_config.rpy`

Open it in any text editor (VS Code, Notepad++, or even regular Notepad).

---

## 🔴 Required Settings

These two settings are **mandatory**:

### Application ID

```python
define discord_config.application_id = "YOUR_APPLICATION_ID"
```

**What it is:** Your unique Discord Application identifier.

**How to get it:** See [[Discord App Setup|Discord-App-Setup]]

**Example:**
```python
define discord_config.application_id = "1156789012345678901"
```

**Common mistakes:**
```python
# ❌ WRONG - no quotes
define discord_config.application_id = 1156789012345678901

# ❌ WRONG - placeholder not replaced
define discord_config.application_id = "1234567890123456789"

# ✅ CORRECT
define discord_config.application_id = "1156789012345678901"
```

### Game Name

```python
define discord_config.game_name = "Your Game Name"
```

**What it is:** The name shown in Discord status.

**Example:**
```python
define discord_config.game_name = "My Visual Novel"
```

**If not set:** Uses `config.name` from your `options.rpy` file.

---

## 🟡 Recommended Settings

### Large Images

Define which images to show in Discord:

```python
define discord_config.large_images = {
    "game_icon": "your_uploaded_image_name",
    "menu": "menu_background",
    "gameplay": "gameplay_scene",
}
```

**How it works:**
- Left side (`"game_icon"`) = key used in your code
- Right side (`"your_uploaded_image_name"`) = exact name from Discord Developer Portal

**Example with real names:**
```python
define discord_config.large_images = {
    "game_icon": "main_logo",      # Uploaded as "main_logo" in Discord
    "menu": "title_screen",        # Uploaded as "title_screen" in Discord
    "gameplay": "game_bg",         # Uploaded as "game_bg" in Discord
}
```

### Small Images

Smaller icons shown in the corner:

```python
define discord_config.small_images = {
    "playing": "play_icon",
    "paused": "pause_icon",
    "menu": "menu_icon",
    "reading": "book_icon",
}
```

---

## 🟢 Optional Settings

### Status Templates

Pre-defined statuses for common game states:

#### Main Menu
```python
define discord_config.main_menu_presence = {
    "state": "In Main Menu",
    "details": None,              # Auto-fills with game_name
    "large_image": "game_icon",
    "large_text": None,           # Auto-fills with game_name
    "small_image": "menu",
    "small_text": "Main Menu"
}
```

#### Gameplay
```python
define discord_config.gameplay_presence = {
    "state": "Playing",
    "details": None,
    "large_image": "gameplay",
    "small_image": "playing",
    "small_text": "In Game"
}
```

#### Paused
```python
define discord_config.paused_presence = {
    "state": "Paused",
    "details": None,
    "large_image": "gameplay",
    "small_image": "paused",
    "small_text": "Paused"
}
```

### Connection Settings

Control how the module connects to Discord:

```python
define discord_config.connection = {
    "startup_sync_enabled": True,    # Wait for connection on game start
    "startup_timeout": 5.0,          # Max seconds to wait
    "max_retries": 3,                # Retry attempts on failure
    "retry_delay": 5.0,              # Seconds between retries
}
```

**Tip:** Set `startup_sync_enabled` to `False` for faster game startup (connection happens in background).

### Buttons

Add clickable buttons to your Discord status:

```python
define discord_config.buttons = [
    {
        "label": "Play Game",
        "url": "https://your-website.com"
    },
    {
        "label": "Join Discord",
        "url": "https://discord.gg/your-server"
    }
]
```

**Rules:**
- Maximum 2 buttons
- Must have valid HTTPS URLs
- You can't see buttons on your own profile

---

## 📝 Minimal Working Configuration

Here's the absolute minimum to get started:

```python
# discord_rpc_config.rpy - Minimal Configuration

init offset = -970

# === REQUIRED ===
define discord_config.application_id = "YOUR_ID_HERE"
define discord_config.game_name = "Your Game Name"

# === BASIC IMAGES ===
define discord_config.large_images = {
    "game_icon": "main_icon",
}

define discord_config.small_images = {
    "playing": "play_button",
}

# === MAIN MENU STATUS ===
define discord_config.main_menu_presence = {
    "state": "In Main Menu",
    "details": None,
    "large_image": "game_icon",
    "large_text": None,
    "small_image": None,
    "small_text": None
}

# === GAMEPLAY STATUS ===
define discord_config.gameplay_presence = {
    "state": "Playing",
    "details": None,
    "large_image": "game_icon",
    "large_text": None,
    "small_image": "playing",
    "small_text": "In Game"
}
```

---

## ✅ Verify Your Configuration

After saving the config file, launch your game.

### Success Message
```
✅ Discord RPC Configuration is valid
```

### Error Messages

**Missing Application ID:**
```
Discord RPC Configuration ERRORS:
  ❌ discord_config.application_id must be set to your Discord Application ID
```
→ Set your Application ID

**Invalid Application ID:**
```
Discord RPC Configuration WARNINGS:
  ⚠️ discord_config.application_id should be a 17-19 digit number
```
→ Check your Application ID format

**Missing Image:**
```
Discord RPC Configuration WARNINGS:
  ⚠️ discord_config.large_images['game_icon'] should be set
```
→ Add a `game_icon` entry to `large_images`

---

## 🔧 Testing Your Config

In the Ren'Py console (Shift+O), try:

```python
# Check if config loaded
print(discord_config.application_id)
print(discord_config.game_name)

# Check connection status
print(discord_rpc.get_status())

# Test a status update
discord_set_custom("Test", "Configuration")
```

---

## 📚 Next Steps

- [[Adding Images|Adding-Images]] — Upload custom images to Discord
- [[Advanced Configuration|Advanced-Configuration]] — All configuration options
- [[Usage in Scripts|Usage-In-Scripts]] — Use Discord RPC in your game

---

← [[Discord App Setup|Discord-App-Setup]] | [[Advanced Configuration|Advanced-Configuration]] →
