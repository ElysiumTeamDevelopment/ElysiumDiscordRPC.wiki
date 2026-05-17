# 📖 API Functions Reference

**Complete reference for all ElysiumDiscordRPC functions.**

---

## 🎮 Simple Functions

These are the easiest to use — just call them with `$`.

### discord_set_main_menu()

Sets status to main menu.

```python
$ discord_set_main_menu()
```

**Uses template:** `discord_config.main_menu_presence`

---

### discord_set_in_game(chapter, character)

Sets gameplay status.

```python
$ discord_set_in_game()                        # Basic
$ discord_set_in_game("Chapter 1")             # With chapter
$ discord_set_in_game("Chapter 1", "Alice")    # With chapter and character
$ discord_set_in_game(character="Alice")       # Character only
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chapter` | str | No | Current chapter/scene name |
| `character` | str | No | Current character name |

---

### discord_set_dialogue(character, scene)

Sets dialogue reading status.

```python
$ discord_set_dialogue()                       # Basic
$ discord_set_dialogue("Alice")                # With character
$ discord_set_dialogue("Alice", "Park")        # With character and scene
$ discord_set_dialogue(scene="Park")           # Scene only
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `character` | str | No | Speaking character |
| `scene` | str | No | Current scene name |

---

### discord_set_menu(menu_name)

Sets menu navigation status.

```python
$ discord_set_menu()                           # "In menu: Menu"
$ discord_set_menu("Settings")                 # "In menu: Settings"
$ discord_set_menu("Save Game")                # "In menu: Save Game"
```

| Parameter | Type | Required | Default |
|-----------|------|----------|---------|
| `menu_name` | str | No | "Menu" |

---

### discord_set_paused()

Sets paused status.

```python
$ discord_set_paused()
```

**Uses template:** `discord_config.paused_presence`

---

### discord_set_loading()

Sets loading status.

```python
$ discord_set_loading()
```

---

### discord_set_custom(state, details, **kwargs)

Sets any custom status. Most flexible function.

```python
$ discord_set_custom("My Status")
$ discord_set_custom("My Status", "My Details")
$ discord_set_custom("Battle", "Boss Fight", large_image="battle_bg")
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state` | str | Yes | Main status text |
| `details` | str | No | Secondary text |
| `**kwargs` | any | No | Additional Discord RPC parameters |

**Additional kwargs:**
- `large_image` — large image key
- `large_text` — large image hover text
- `small_image` — small image key
- `small_text` — small image hover text

---

### discord_clear()

Clears Discord Rich Presence.

```python
$ discord_clear()
```

---

## 🔧 DiscordRPCAPI Class (drpc)

Advanced API with more options. Access via `drpc` object.

### drpc.set_main_menu()

Same as `discord_set_main_menu()`.

### drpc.set_in_game(chapter_name, character_name)

Same as `discord_set_in_game()`.

### drpc.set_reading_dialogue(character_name, scene_name)

Same as `discord_set_dialogue()`.

### drpc.set_in_menu(menu_name)

Same as `discord_set_menu()`.

### drpc.set_paused()

Same as `discord_set_paused()`.

### drpc.set_loading()

Same as `discord_set_loading()`.

### drpc.set_custom(state_text, details_text, **kwargs)

Same as `discord_set_custom()`.

### drpc.set_with_timestamp(state_text, details_text, start_time)

Sets status with elapsed time display.

```python
import time
$ drpc.set_with_timestamp("Playing", "Chapter 1")
$ drpc.set_with_timestamp("Playing", "Chapter 1", int(time.time()))
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `state_text` | str | Yes | Main status text |
| `details_text` | str | No | Secondary text |
| `start_time` | int | No | Unix timestamp (defaults to now) |

### drpc.clear()

Same as `discord_clear()`.

---

## ⚙️ Core DiscordRPC Class

Full control over Discord connection. Access via `discord_rpc` object.

### discord_rpc.enable()

Enables Discord RPC as a feature and connects.

```python
$ discord_rpc.enable()
```

**Returns:** `True` if successful, `False` if error

**Screen note:** `enable()` returns a bool. In Ren'Py screen button actions, wrap it in your own function that returns `None`, so menu flow is not affected.

---

### discord_rpc.disable()

Disables Discord RPC as a feature and disconnects.

```python
$ discord_rpc.disable()
```

---

### discord_rpc.connect(sync_startup)

Connects to Discord without changing the persistent enabled preference.

```python
$ discord_rpc.connect()                    # Use config settings
$ discord_rpc.connect(sync_startup=True)   # Force synchronous
$ discord_rpc.connect(sync_startup=False)  # Force asynchronous
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sync_startup` | bool | No | Connection mode |

---

### discord_rpc.disconnect()

Disconnects from Discord without changing the persistent enabled preference.

```python
$ discord_rpc.disconnect()
```

---

### discord_rpc.get_status()

Gets current connection status string.

```python
$ status = discord_rpc.get_status()
# Returns: "Connected", "Connecting", "Disconnected", "Error", etc.
```

**Possible values:**
| Status | Meaning |
|--------|---------|
| `"Disabled"` | RPC is disabled |
| `"Connecting"` | Connection in progress |
| `"Connected"` | Successfully connected |
| `"Reconnecting"` | Attempting reconnection |
| `"Error"` | Connection error |
| `"Timeout"` | Connection timed out |
| `"Disconnected"` | Not connected |

---

### discord_rpc.get_status_info()

Gets detailed status information.

```python
$ info = discord_rpc.get_status_info()
```

**Returns dict:**
```python
{
    'status': 'Connected',      # Status string
    'enabled': True,            # Is RPC enabled
    'connected': True,          # Is connected to Discord
    'retry_count': 0,           # Connection retry attempts
    'last_error': None,         # Last error message
    'color': '#00ff00'          # Status color for UI
}
```

---

### discord_rpc.update_presence(**kwargs)

Directly updates Discord Rich Presence.

```python
$ discord_rpc.update_presence(
    state="Playing",
    details="My Game",
    large_image="game_icon",
    large_text="Game Name",
    small_image="playing",
    small_text="In Game",
    start=1234567890,
    buttons=[{"label": "Play", "url": "https://example.com"}]
)
```

**All parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `state` | str | Bottom line text |
| `details` | str | Top line text |
| `large_image` | str | Large image key |
| `large_text` | str | Large image hover text |
| `small_image` | str | Small image key |
| `small_text` | str | Small image hover text |
| `start` | int | Start timestamp (elapsed time) |
| `end` | int | End timestamp (countdown) |
| `party_id` | str | Party identifier |
| `party_size` | list | [current, max] party size |
| `buttons` | list | Up to 2 buttons |

---

### discord_rpc.clear_presence()

Clears the Rich Presence display.

```python
$ discord_rpc.clear_presence()
```

---

### discord_rpc.add_status_callback(callback)

Adds a callback for status changes.

```python
init python:
    def my_callback(old_status, new_status):
        print(f"Status changed: {old_status} -> {new_status}")

$ discord_rpc.add_status_callback(my_callback)
```

---

### discord_rpc.remove_status_callback(callback)

Removes a status callback.

```python
$ discord_rpc.remove_status_callback(my_callback)
```

---

## 🛠️ Helper Functions

### get_discord_config(key, default)

Gets configuration value.

```python
$ timeout = get_discord_config('connection.startup_timeout', 5.0)
$ app_id = get_discord_config('application_id')
```

---

### get_game_name()

Gets configured game name.

```python
$ name = get_game_name()
```

---

### get_presence_template(template_name)

Gets a presence template with game name filled in.

```python
$ template = get_presence_template('main_menu_presence')
$ discord_rpc.update_presence(**template)
```

---

### toggle_discord_rpc()

Toggles live Discord RPC connection on/off.

```python
$ toggle_discord_rpc()
```

---

### set_discord_rpc_connected(connected, notify=True)

Connects or disconnects live Discord RPC without changing `persistent.discord_rpc_enabled`.

Use this in `screen preferences()` buttons:

```renpy
textbutton _("On") action Function(set_discord_rpc_connected, True)
textbutton _("Off") action Function(set_discord_rpc_connected, False)
```

Returns `None`, so it is safe for menu actions.

---

## 🛡️ Reliability Functions

Available when `discord_rpc_reliability_ren.py` is installed.

### discord_safe_update(**kwargs)

Safe update with error handling.

```python
$ discord_safe_update(state="Safe Status", details="Test")
```

### discord_safe_connect()

Safe connection with error handling.

```python
$ discord_safe_connect()
```

### get_discord_error_info()

Gets error information.

```python
$ error_info = get_discord_error_info()
# Returns: {'last_error': '...', 'retry_count': 2, 'max_retries': 3}
```

---

## 📊 Properties

### discord_rpc.enabled

Whether RPC is enabled.

```python
if discord_rpc.enabled:
    # RPC is enabled
```

### discord_rpc.connected

Whether connected to Discord.

```python
if discord_rpc.connected:
    # Connected to Discord
```

### discord_rpc.client_id

Current Application ID.

```python
$ print(discord_rpc.client_id)
```

### discord_rpc.last_error

Last error message.

```python
if discord_rpc.last_error:
    $ print(f"Error: {discord_rpc.last_error}")
```

---

← [[CDS Commands|CDS-Commands]] | [[Settings Menu|Settings-Menu]] →
