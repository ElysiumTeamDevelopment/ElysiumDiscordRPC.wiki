# ⚙️ Advanced Configuration

**All configuration options for ElysiumDiscordRPC.**

---

## 📁 Configuration File Structure

`discord_rpc_config.rpy` is organized into sections:

1. Required Settings
2. Image Assets
3. Status Templates
4. Connection Settings
5. Queue Settings
6. Logging Settings
7. Auto-Tracking Settings
8. Buttons
9. Timestamps
10. Fallbacks

---

## 🔧 Complete Configuration Reference

### Required Settings

```python
# Your Discord Application ID (REQUIRED)
define discord_config.application_id = "1234567890123456789"

# Game name shown in Discord (uses config.name if None)
define discord_config.game_name = "My Game"
```

---

### Image Assets

```python
# Large images (main display, 512x512 recommended)
define discord_config.large_images = {
    "game_icon": "main_icon",
    "menu": "menu_background",
    "gameplay": "gameplay_icon",
    "chapter1": "chapter1_bg",
    "chapter2": "chapter2_bg",
    "ending": "ending_scene",
}

# Small images (corner icon)
define discord_config.small_images = {
    "playing": "play_button",
    "paused": "pause_button",
    "menu": "menu_icon",
    "reading": "book_icon",
    "choice": "choice_icon",
}
```

---

### Status Templates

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
    "large_text": None,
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
    "large_text": None,
    "small_image": "paused",
    "small_text": "Paused"
}
```

#### Dialogue
```python
define discord_config.dialogue_presence = {
    "state": "Reading dialogue",
    "details": None,
    "large_image": "gameplay",
    "large_text": None,
    "small_image": "reading",
    "small_text": "Dialogue"
}
```

---

### Connection Settings

```python
define discord_config.connection = {
    # Synchronous connection on startup (blocks until connected)
    "startup_sync_enabled": True,
    
    # Maximum seconds to wait for startup connection
    "startup_timeout": 5.0,
    
    # Maximum reconnection attempts
    "max_retries": 3,
    
    # Seconds between retry attempts
    "retry_delay": 5.0,
    
    # Maximum seconds for any connection attempt
    "connection_timeout": 30.0,
    
    # Maximum seconds for presence update
    "update_timeout": 10.0,
    
    # Seconds between health checks (reliability module)
    "health_check_interval": 60.0,
}
```

#### Connection Modes

**Synchronous (startup_sync_enabled: True):**
- Game waits for Discord connection on startup
- Guarantees connection before gameplay
- Adds startup delay (up to startup_timeout)

**Asynchronous (startup_sync_enabled: False):**
- Game starts immediately
- Connection happens in background
- First status updates may be queued

---

### Queue Settings

```python
define discord_config.queue = {
    # Max updates queued while connecting
    "max_pending_updates": 10,
    
    # Max updates in reliability queue
    "max_reliability_queue": 100,
}
```

---

### Logging Settings

```python
define discord_config.logging = {
    "log_connections": True,      # Log connection events
    "log_updates": True,          # Log presence updates
    "log_errors": True,           # Log errors
    "log_status_changes": True,   # Log status changes
    "log_reliability": False,     # Verbose reliability logs
}
```

**Tip:** Set all to `False` for production builds to reduce console output.

---

### Auto-Tracking Settings

```python
define discord_config.auto_tracking = {
    "enabled": True,              # Master switch
    "track_labels": True,         # Track label changes
    "track_characters": True,     # Track character dialogue
    "track_menus": True,          # Track menu navigation
}
```

#### Label Patterns

```python
define discord_config.label_patterns = {
    "chapter_": "Chapter {chapter}",
    "scene_": "Scene {scene}",
    "menu_": "Menu {menu}",
    "ending_": "Ending {ending}",
}
```

#### Character Names

```python
define discord_config.character_names = {
    "e": "Eileen",
    "narrator": "Narrator",
    "alice": "Alice",
    "bob": "Bob",
}
```

---

### Buttons

```python
define discord_config.buttons = [
    {
        "label": "Play Game",           # Button text (max 32 chars)
        "url": "https://example.com"    # Must be https://
    },
    {
        "label": "Join Discord",
        "url": "https://discord.gg/server"
    }
]
```

**Limits:**
- Maximum 2 buttons
- Label: max 32 characters
- URL: must be valid https://

---

### Timestamp Settings

```python
define discord_config.timestamps = {
    "show_start_time": True,      # Show time since game start
    "show_session_time": False,   # Show time since session start
    "show_chapter_time": False,   # Show time since chapter start
}
```

---

### Fallback Settings

```python
define discord_config.fallbacks = {
    "default_state": "Playing",
    "default_details": "Visual Novel",
    "default_large_image": "game_icon",
    "default_small_image": "playing",
}
```

Used when specific values aren't provided.

---

## 🛠️ Helper Functions

### get_discord_config(key, default)

Get nested config values:

```python
$ timeout = get_discord_config('connection.startup_timeout', 5.0)
$ max_retries = get_discord_config('connection.max_retries', 3)
$ app_id = get_discord_config('application_id')
```

### get_game_name()

Get configured game name:

```python
$ name = get_game_name()
# Returns discord_config.game_name or config.name
```

### get_presence_template(template_name)

Get filled template:

```python
$ template = get_presence_template('main_menu_presence')
# Returns dict with game_name filled in for None values
```

### resolve_image_asset(key, type)

Resolve image key to Discord asset name:

```python
$ asset = resolve_image_asset('game_icon', 'large')
# Returns the Discord asset name from large_images
```

### format_label_name(label)

Format label using patterns:

```python
$ formatted = format_label_name('chapter_1')
# Returns "Chapter 1"
```

### get_character_display_name(character)

Get display name for character:

```python
$ name = get_character_display_name(alice)
# Returns "Alice" from character_names mapping
```

---

## 📝 Configuration Examples

### Minimal Production Config

```python
init offset = -970

define discord_config.application_id = "1234567890123456789"
define discord_config.game_name = "My Visual Novel"

define discord_config.large_images = {
    "game_icon": "logo",
}

define discord_config.connection = {
    "startup_sync_enabled": False,  # Fast startup
    "max_retries": 2,
}

define discord_config.logging = {
    "log_connections": False,
    "log_updates": False,
    "log_errors": True,
    "log_status_changes": False,
    "log_reliability": False,
}
```

### Full Featured Config

```python
init offset = -970

# === REQUIRED ===
define discord_config.application_id = "1234567890123456789"
define discord_config.game_name = "Epic Visual Novel"

# === IMAGES ===
define discord_config.large_images = {
    "game_icon": "main_logo",
    "menu": "title_screen",
    "chapter1": "forest",
    "chapter2": "city",
    "chapter3": "castle",
    "ending_good": "sunset",
    "ending_bad": "storm",
}

define discord_config.small_images = {
    "playing": "play",
    "paused": "pause",
    "reading": "book",
    "choice": "question",
}

# === TEMPLATES ===
define discord_config.main_menu_presence = {
    "state": "In Main Menu",
    "details": None,
    "large_image": "game_icon",
    "large_text": None,
    "small_image": None,
    "small_text": None
}

define discord_config.gameplay_presence = {
    "state": "Playing",
    "details": None,
    "large_image": "game_icon",
    "large_text": None,
    "small_image": "playing",
    "small_text": "In Game"
}

# === CONNECTION ===
define discord_config.connection = {
    "startup_sync_enabled": True,
    "startup_timeout": 5.0,
    "max_retries": 3,
    "retry_delay": 5.0,
    "connection_timeout": 30.0,
    "update_timeout": 10.0,
    "health_check_interval": 60.0,
}

# === AUTO-TRACKING ===
define discord_config.auto_tracking = {
    "enabled": True,
    "track_labels": True,
    "track_characters": True,
    "track_menus": True,
}

define discord_config.label_patterns = {
    "chapter_": "Chapter {chapter}",
    "scene_": "{scene}",
    "ending_": "Ending: {ending}",
}

define discord_config.character_names = {
    "protagonist": "Hero",
    "love_interest": "Alice",
    "rival": "Bob",
    "narrator": "Narrator",
}

# === BUTTONS ===
define discord_config.buttons = [
    {"label": "Get the Game", "url": "https://mygame.com"},
    {"label": "Discord Server", "url": "https://discord.gg/mygame"}
]

# === LOGGING (disable for release) ===
define discord_config.logging = {
    "log_connections": True,
    "log_updates": False,
    "log_errors": True,
    "log_status_changes": False,
    "log_reliability": False,
}
```

---

## ✅ Configuration Validation

The module validates config on startup:

```
✅ Discord RPC Configuration is valid
```

Or shows errors:

```
Discord RPC Configuration ERRORS:
  ❌ discord_config.application_id must be set

Discord RPC Configuration WARNINGS:
  ⚠️ discord_config.large_images['game_icon'] should be set
```

### Manual Validation

```python
$ validate_discord_config()
```

---

## 📚 Related Pages

- [[Basic Configuration|Basic-Configuration]] — Essential settings
- [[Adding Images|Adding-Images]] — Image setup guide
- [[Auto Tracking|Auto-Tracking]] — Automatic status updates

---

← [[Basic Configuration|Basic-Configuration]] | [[Adding Images|Adding-Images]] →
