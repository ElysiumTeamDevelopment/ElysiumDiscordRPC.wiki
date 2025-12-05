# ❓ Frequently Asked Questions

**Quick answers to common questions about ElysiumDiscordRPC.**

---

## General Questions

### What is Discord Rich Presence?

Discord Rich Presence is a feature that lets games show detailed status information in Discord. Instead of just "Playing Game", your friends see what chapter you're on, which character you're talking to, and more.

### Is this free?

Yes! Both the module and Discord's Rich Presence feature are completely free.

### Does this work on all platforms?

Yes — Windows, macOS, and Linux are all supported.

### Does the player need to do anything?

No. If they have Discord running, it works automatically. Players can disable it in your game's settings if you add that option.

### Can players without Discord use my game?

Yes! If Discord isn't running, the module simply does nothing. It won't cause errors or affect gameplay.

---

## Installation Questions

### Which files do I actually need?

**Minimum required (3 files):**
- `discord_rpc_ren.py`
- `discord_rpc_api_ren.py`
- `discord_rpc_config.rpy`

**Plus the library:**
- `python-packages/pypresence/`

### Why `_ren.py` instead of just `.py`?

Ren'Py 8.x requires Python files to have the `_ren.py` suffix to be recognized and loaded properly. This is a Ren'Py convention.

### Can I rename the files?

**No.** The files must keep their original names for the module to work correctly.

### Where exactly do files go?

```
YourGame/
└── game/
    ├── discord_rpc_ren.py
    ├── discord_rpc_api_ren.py
    ├── discord_rpc_config.rpy
    └── python-packages/
        └── pypresence/
```

### Do I need to install pypresence globally?

No. Install it directly into your game's `python-packages` folder:
```bash
pip install pypresence --target game/python-packages
```

---

## Configuration Questions

### Where do I get the Application ID?

1. Go to https://discord.com/developers/applications
2. Create a new application (or select existing)
3. Copy the "APPLICATION ID" from General Information

### Can I change the game name shown in Discord?

Yes! Edit `discord_rpc_config.rpy`:
```python
define discord_config.game_name = "Your Game Name"
```

### How do I add images?

1. Upload images to Discord Developer Portal → Rich Presence → Art Assets
2. Note the image names Discord assigns
3. Add them to your config:
   ```python
   define discord_config.large_images = {
       "game_icon": "your_uploaded_image_name",
   }
   ```

See [[Adding Images|Adding-Images]] for details.

### Can I have different images for different chapters?

Yes! Upload multiple images and switch between them:
```python
define discord_config.large_images = {
    "chapter1": "forest_bg",
    "chapter2": "city_bg",
    "chapter3": "castle_bg",
}

# In your script:
$ discord_set_custom("Chapter 1", "The Forest", large_image="chapter1")
$ discord_set_custom("Chapter 2", "The City", large_image="chapter2")
```

### Why can't I see my own buttons?

Discord doesn't show Rich Presence buttons on your own profile. This is a Discord limitation, not a bug. Ask a friend to check your status to verify buttons work.

---

## Usage Questions

### When should I update the Discord status?

Good times to update:
- When entering a new chapter/scene
- When a major character starts speaking
- When opening/closing menus
- When the game state changes significantly

Avoid updating:
- Every single line of dialogue
- Inside loops
- More than once per second

### What's the difference between CDS and Python syntax?

**CDS (Creator-Defined Statements):**
```renpy
discord custom "Playing" "Chapter 1"
```

**Python syntax:**
```python
$ discord_set_custom("Playing", "Chapter 1")
```

Both do the same thing. CDS looks cleaner but doesn't support variables. Use Python when you need dynamic values.

### Can I use variables in status text?

Yes, but only with Python syntax:
```python
$ current_chapter = "Chapter 1"
$ discord_set_custom(current_chapter, "Playing")
```

CDS doesn't support variables directly.

### How do I show elapsed time?

```python
import time
$ drpc.set_with_timestamp("Playing", "Chapter 1", int(time.time()))
```

Discord will show "XX:XX elapsed" automatically.

### Can I add clickable buttons?

Yes, up to 2 buttons:
```python
define discord_config.buttons = [
    {"label": "Play Game", "url": "https://your-site.com"},
    {"label": "Discord", "url": "https://discord.gg/your-server"}
]
```

---

## Troubleshooting Questions

### Why isn't the status showing?

Check these in order:
1. Is Discord running?
2. Is the module enabled? (`discord_rpc.enabled`)
3. Is it connected? (`discord_rpc.connected`)
4. Is the Application ID correct?

### Why do I see "pypresence not available"?

The pypresence library isn't installed. Run:
```bash
pip install pypresence --target game/python-packages
```

### Why is the status stuck on "Connecting"?

- Discord might not be running
- Firewall might be blocking the connection
- Try restarting Discord
- Try increasing the timeout in config

### Why aren't my images showing?

- Images can take up to 15 minutes to propagate
- Restart Discord to speed this up
- Verify the image name matches exactly
- Check the image is uploaded in Discord Developer Portal

### The game crashes on startup!

- Check for syntax errors in the config file
- Verify all files are copied correctly
- Try temporarily disabling the module by renaming files

### How do I completely disable Discord RPC?

**For players:** Add a toggle in settings (see [[Settings Menu|Settings-Menu]])

**For testing:** Rename the module files to `.disabled`

**In code:**
```python
$ discord_rpc.disable()
```

---

## Advanced Questions

### Can I track which route players are on?

Yes! Update the status when they make route-determining choices:
```python
menu:
    "Choose Alice":
        $ discord_set_custom("Alice Route", "Chapter 2")
        jump alice_route
    "Choose Bob":
        $ discord_set_custom("Bob Route", "Chapter 2")
        jump bob_route
```

### Can I show party/multiplayer info?

Discord supports party display, but it's designed for multiplayer games. For visual novels, you could creatively use it to show progress:
```python
$ discord_rpc.update_presence(
    state="Playing",
    party_size=[3, 10]  # Shows "3 of 10" (e.g., chapter 3 of 10)
)
```

### Can I have multiple Discord applications?

Yes, but only one can be active at a time. Each game should have its own Application ID.

### Does this affect game performance?

Minimal impact. The module uses background threads for Discord communication, so it doesn't block your game.

### Can I use this in commercial games?

Yes! The module is MIT licensed — use it freely in any project, commercial or not.

### How do I update the module?

1. Download the new version
2. Replace the existing files
3. Keep your `discord_rpc_config.rpy` (or merge changes)

---

## Still Have Questions?

- Check [[Common Errors|Common-Errors]] for specific error solutions
- Search [GitHub Issues](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/issues)
- Ask in the [Ren'Py Discord](https://discord.gg/renpy)
- Create a [new issue](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/issues/new)

---

← [[Common Errors|Common-Errors]] | [[Home]] →
