# 💻 Usage in Scripts

**How to update Discord status from your Ren'Py game scripts.**

---

## 🎯 Quick Reference

| Function | Purpose | Example |
|----------|---------|---------|
| `discord_set_custom()` | Any custom status | `$ discord_set_custom("Playing", "Chapter 1")` |
| `discord_set_main_menu()` | Main menu status | `$ discord_set_main_menu()` |
| `discord_set_in_game()` | Gameplay status | `$ discord_set_in_game("Chapter 1", "Alice")` |
| `discord_set_dialogue()` | Dialogue status | `$ discord_set_dialogue("Alice", "Park")` |
| `discord_set_menu()` | Menu navigation | `$ discord_set_menu("Settings")` |
| `discord_set_paused()` | Paused status | `$ discord_set_paused()` |
| `discord_set_loading()` | Loading status | `$ discord_set_loading()` |
| `discord_clear()` | Clear status | `$ discord_clear()` |

---

## 📝 Basic Usage

### Setting Custom Status

The most flexible function — use it for anything:

```python
label start:
    $ discord_set_custom("Starting adventure", "Prologue")
    
    "Welcome to my game!"
    
    $ discord_set_custom("Chapter 1", "Meeting Alice")
    
    "You enter the room..."
```

**Parameters:**
- First: `state` — main status text (bottom line in Discord)
- Second: `details` — secondary text (top line in Discord)

### Main Menu Status

Use when player is in the main menu:

```python
label main_menu:
    $ discord_set_main_menu()
    # ... menu code ...
```

### In-Game Status

For general gameplay:

```python
label chapter1:
    $ discord_set_in_game("Chapter 1")
    
    "The story begins..."
    
    $ discord_set_in_game("Chapter 1", "Alice")  # With character
    
    alice "Hello there!"
```

**Parameters:**
- `chapter` — current chapter/scene name (optional)
- `character` — current character (optional)

### Dialogue Status

When characters are speaking:

```python
label scene_park:
    $ discord_set_dialogue("Alice", "Park")
    
    alice "What a beautiful day!"
    
    $ discord_set_dialogue("Bob", "Park")
    
    bob "Indeed it is!"
```

**Parameters:**
- `character` — who is speaking (optional)
- `scene` — current scene name (optional)

### Menu Status

When player opens a menu:

```python
label preferences:
    $ discord_set_menu("Settings")
    call screen preferences
    $ discord_set_in_game()  # Return to gameplay status
```

### Paused Status

When game is paused:

```python
label game_menu:
    $ discord_set_paused()
    # ... pause menu code ...
```

### Loading Status

During loading screens:

```python
label loading_screen:
    $ discord_set_loading()
    # ... loading code ...
    $ discord_set_in_game()
```

### Clear Status

Remove Discord status entirely:

```python
label quit_game:
    $ discord_clear()
    return
```

---

## 🎮 Complete Example

Here's a full example showing typical usage:

```python
# script.rpy

label start:
    # Game starts
    $ discord_set_custom("Starting game", "Prologue")
    
    scene black
    "Welcome to My Visual Novel!"
    
    # Chapter 1 begins
    $ discord_set_in_game("Chapter 1", None)
    
    scene park
    "You arrive at the park."
    
    # Character dialogue
    $ discord_set_dialogue("Alice", "Park")
    
    alice "Hey! Over here!"
    alice "I've been waiting for you."
    
    # Another character
    $ discord_set_dialogue("Bob", "Park")
    
    bob "Sorry I'm late!"
    
    # Player choice
    menu:
        "What do you want to do?"
        
        "Talk to Alice":
            $ discord_set_dialogue("Alice", "Park")
            jump talk_alice
            
        "Talk to Bob":
            $ discord_set_dialogue("Bob", "Park")
            jump talk_bob
            
        "Open Settings":
            $ discord_set_menu("Settings")
            call screen preferences
            $ discord_set_in_game("Chapter 1")
            jump start

label talk_alice:
    $ discord_set_in_game("Chapter 1", "Alice")
    alice "So, what's on your mind?"
    # ... more dialogue ...
    return

label talk_bob:
    $ discord_set_in_game("Chapter 1", "Bob")
    bob "Let me tell you something..."
    # ... more dialogue ...
    return
```

---

## 🔧 Advanced Usage

### Custom Images

Specify which image to show:

```python
$ discord_set_custom("Boss Battle", "Final Chapter", large_image="battle_bg")
```

### With Timestamps

Show elapsed time from a specific point:

```python
init python:
    import time

label chapter1:
    $ chapter_start = int(time.time())
    $ drpc.set_with_timestamp("Chapter 1", "The Beginning", start_time=chapter_start)
```

### Direct API Access

For full control, use the `discord_rpc` object:

```python
$ discord_rpc.update_presence(
    state="Custom State",
    details="Custom Details",
    large_image="my_image",
    large_text="Hover text for image",
    small_image="small_icon",
    small_text="Hover text for small icon"
)
```

### Check Connection Status

Before updating, check if connected:

```python
if discord_rpc.enabled and discord_rpc.connected:
    $ discord_set_custom("My Status", "Details")
else:
    pass  # Discord not available
```

### Connect/Disconnect Discord RPC

Use these when you only want to connect or disconnect the live Discord RPC session:

```python
# Disconnect from Discord
$ discord_rpc.disconnect()

# Connect again
$ discord_rpc.connect()

# Toggle live connection
$ toggle_discord_rpc()
```

### Enable/Disable Feature

Use these when you want to change whether the module is enabled as a feature:

```python
# Disable
$ discord_rpc.disable()

# Enable
$ discord_rpc.enable()
```

For buttons inside `screen preferences()`, use a wrapper that returns `None`:

```renpy
init python:
    def set_discord_rpc_connected(connected):
        if connected:
            if not discord_rpc.enabled:
                discord_rpc.enabled = True
            discord_rpc.connect()
        else:
            discord_rpc.disconnect()
        return None
```

---

## 📍 Where to Put Status Updates

### Good Places

✅ **Label starts** — when entering a new scene/chapter
```python
label chapter2:
    $ discord_set_in_game("Chapter 2")
```

✅ **Before important dialogue** — when a key character speaks
```python
$ discord_set_dialogue("Villain", "Castle")
villain "You dare challenge me?"
```

✅ **Menu transitions** — when opening/closing menus
```python
$ discord_set_menu("Save Game")
call screen save
$ discord_set_in_game()
```

✅ **Scene changes** — when the location changes
```python
scene forest
$ discord_set_custom("Exploring", "Dark Forest")
```

### Avoid

❌ **Every single line** — too many updates
```python
# DON'T do this:
$ discord_set_custom("Line 1")
"Hello"
$ discord_set_custom("Line 2")
"World"
```

❌ **Inside loops** — can cause rate limiting
```python
# DON'T do this:
while True:
    $ discord_set_custom("Loop", str(counter))
```

---

## 🎨 Status Text Tips

### Keep It Short
Discord has character limits:
- `state`: ~128 characters
- `details`: ~128 characters

### Be Descriptive
```python
# ❌ Vague
$ discord_set_custom("Playing", "Game")

# ✅ Descriptive
$ discord_set_custom("Chapter 3: The Betrayal", "Confronting the villain")
```

### Avoid Spoilers
```python
# ❌ Spoiler
$ discord_set_custom("Alice dies", "Sad ending")

# ✅ No spoiler
$ discord_set_custom("Ending A", "Story complete")
```

---

## 🔗 Related Pages

- [[CDS Commands|CDS-Commands]] — Simpler syntax without `$`
- [[API Functions|API-Functions]] — Complete function reference
- [[Auto Tracking|Auto-Tracking]] — Automatic status updates

---

← [[Adding Images|Adding-Images]] | [[CDS Commands|CDS-Commands]] →
