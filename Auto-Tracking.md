# 🤖 Automatic Tracking

**Let the module automatically update Discord status based on game events.**

---

## 📋 Overview

Instead of manually calling `discord_set_*()` everywhere, you can configure automatic tracking to update Discord status when:

- Labels change (entering new scenes)
- Characters speak
- Menus open

---

## ⚙️ Configuration

### Enable Auto-Tracking

In `discord_rpc_config.rpy`:

```python
define discord_config.auto_tracking = {
    "enabled": True,              # Master switch
    "track_labels": True,         # Track label changes
    "track_characters": True,     # Track character dialogue
    "track_menus": True,          # Track menu navigation
}
```

---

## 🏷️ Label Tracking

Automatically update status when entering labels.

### Label Patterns

Define patterns to format label names nicely:

```python
define discord_config.label_patterns = {
    "chapter_": "Chapter {chapter}",     # chapter_1 → "Chapter 1"
    "scene_": "Scene: {scene}",          # scene_park → "Scene: Park"
    "menu_": "Menu: {menu}",             # menu_settings → "Menu: Settings"
    "ending_": "Ending: {ending}",       # ending_good → "Ending: Good"
    "route_": "Route: {route}",          # route_alice → "Route: Alice"
}
```

### How It Works

1. Player enters label `chapter_1`
2. Module matches pattern `chapter_`
3. Extracts `1` as the chapter value
4. Formats as "Chapter 1"
5. Updates Discord status

### Example Labels

| Label Name | Pattern | Discord Status |
|------------|---------|----------------|
| `chapter_1` | `chapter_` | "Chapter 1" |
| `chapter_2_part_a` | `chapter_` | "Chapter 2 Part A" |
| `scene_park` | `scene_` | "Scene: Park" |
| `ending_good` | `ending_` | "Ending: Good" |
| `random_label` | (none) | "Random Label" |

### Custom Patterns

Add your own patterns:

```python
define discord_config.label_patterns = {
    # Standard patterns
    "chapter_": "Chapter {chapter}",
    
    # Custom patterns for your game
    "day_": "Day {day}",                 # day_1 → "Day 1"
    "night_": "Night {night}",           # night_3 → "Night 3"
    "battle_": "Battle: {battle}",       # battle_boss → "Battle: Boss"
    "flashback_": "Flashback: {flashback}",
}
```

---

## 👤 Character Tracking

Automatically update status when characters speak.

### Character Name Mapping

Map character variable names to display names:

```python
define discord_config.character_names = {
    "e": "Eileen",                # Character 'e' → "Eileen"
    "narrator": "Narrator",
    "alice": "Alice",
    "bob": "Bob",
    "mc": "Player",
    "???": "Unknown",
}
```

### How It Works

1. Character `alice` speaks
2. Module looks up `alice` in `character_names`
3. Finds "Alice"
4. Updates status to "Talking to Alice"

### Example

```python
# In script.rpy
define alice = Character("Alice")
define bob = Character("Bob")

label start:
    alice "Hello!"      # Status: "Talking to Alice"
    bob "Hi there!"     # Status: "Talking to Bob"
```

### Enabling Character Tracking

Character tracking requires uncommenting code in `discord_rpc_api_ren.py`.

Find this section and uncomment it:

```python
# init python:
#     original_say = renpy.say
#
#     def wrapped_say(who, what, *args, **kwargs):
#         if who and hasattr(who, 'name'):
#             discord_auto_tracker.on_character_speak(who.name)
#         elif who:
#             discord_auto_tracker.on_character_speak(str(who))
#         return original_say(who, what, *args, **kwargs)
#
#     renpy.say = wrapped_say
```

**⚠️ Warning:** Test thoroughly! This modifies Ren'Py's say function.

---

## 📱 Menu Tracking

Automatically update status when entering game menus.

### How It Works

When player opens:
- Save menu → "In Menu: Save"
- Load menu → "In Menu: Load"
- Preferences → "In Menu: Settings"

### Manual Menu Tracking

If automatic tracking doesn't work for your menus, add manual calls:

```python
screen save():
    on "show" action Function(discord_set_menu, "Save Game")
    on "hide" action Function(discord_set_in_game)
    # ... rest of screen
```

---

## 🔧 Auto-Tracker API

### DiscordRPCAutoTracker Class

Access via `discord_auto_tracker`:

```python
# Manually trigger label tracking
$ discord_auto_tracker.on_label_start("chapter_1")

# Manually trigger character tracking
$ discord_auto_tracker.on_character_speak("Alice")

# Manually trigger menu tracking
$ discord_auto_tracker.on_menu_enter()
$ discord_auto_tracker.on_menu_exit()
```

### Properties

```python
# Current tracked label
$ print(discord_auto_tracker.current_label)

# Current tracked character
$ print(discord_auto_tracker.current_character)

# Is in menu?
$ print(discord_auto_tracker.in_menu)

# Game start timestamp
$ print(discord_auto_tracker.game_start_time)
```

---

## 📝 Complete Example

### Configuration

```python
# discord_rpc_config.rpy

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
    "alice": "Alice",
    "bob": "Bob",
    "narrator": "Narrator",
}
```

### Script

```python
# script.rpy

define alice = Character("Alice")
define bob = Character("Bob")

label start:
    # Auto-tracked: "Start" (formatted from label name)
    
    "Welcome to the game!"
    
    jump chapter_1

label chapter_1:
    # Auto-tracked: "Chapter 1"
    
    scene park
    
    alice "Hello!"
    # Auto-tracked: "Talking to Alice"
    
    bob "Hi!"
    # Auto-tracked: "Talking to Bob"
    
    menu:
        "What to do?"
        
        "Continue":
            jump chapter_2
            
        "Settings":
            # Auto-tracked: "In Menu: Preferences"
            call screen preferences
            jump chapter_1

label chapter_2:
    # Auto-tracked: "Chapter 2"
    "The story continues..."
```

---

## ⚠️ Important Notes

### Performance

Auto-tracking adds overhead to every label jump and dialogue line. For most games this is negligible, but if you notice performance issues:

1. Disable character tracking (most expensive)
2. Reduce label pattern complexity
3. Use manual tracking for critical sections

### Conflicts

Auto-tracking may conflict with manual `discord_set_*()` calls. The last update wins.

**Recommendation:** Choose one approach:
- Use auto-tracking for everything, OR
- Use manual tracking for everything

Mixing can cause confusing status updates.

### Testing

Always test auto-tracking thoroughly:
1. Play through your game
2. Watch Discord status at each point
3. Verify status makes sense
4. Check for unexpected updates

---

## 🔄 Disabling Auto-Tracking

### Globally

```python
define discord_config.auto_tracking = {
    "enabled": False,
}
```

### Per-Feature

```python
define discord_config.auto_tracking = {
    "enabled": True,
    "track_labels": True,
    "track_characters": False,    # Disable character tracking
    "track_menus": True,
}
```

### Temporarily in Code

```python
# Disable tracking for a section
$ discord_config.auto_tracking["enabled"] = False

# ... code without tracking ...

# Re-enable
$ discord_config.auto_tracking["enabled"] = True
```

---

## 📚 Related Pages

- [[Usage in Scripts|Usage-In-Scripts]] — Manual status updates
- [[Basic Configuration|Basic-Configuration]] — Configuration basics
- [[Advanced Configuration|Advanced-Configuration]] — All options

---

← [[Settings Menu|Settings-Menu]] | [[Common Errors|Common-Errors]] →
