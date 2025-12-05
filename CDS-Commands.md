# 📜 CDS Commands

**Creator-Defined Statements — cleaner syntax for Discord status updates.**

---

## 🤔 What is CDS?

CDS (Creator-Defined Statements) lets you write Discord commands like native Ren'Py statements, without the `$` prefix or function parentheses.

**Regular Python syntax:**
```python
$ discord_set_custom("Playing", "Chapter 1")
```

**CDS syntax:**
```python
discord custom "Playing" "Chapter 1"
```

Both do the same thing, but CDS looks cleaner in your scripts!

---

## 📦 Installation

CDS requires an additional file. Copy it to your project:

```
game/
└── libs/
    └── 01-discord-rpc_ren.py    ← This file
```

**Important:** The file must be in a `libs/` subfolder and keep the `_ren.py` suffix!

---

## 📝 Available Commands

### discord custom
Set any custom status.

```renpy
discord custom "State Text" "Details Text"
```

**Examples:**
```renpy
discord custom "Starting adventure" "Prologue"
discord custom "Chapter 1" "Meeting Alice"
discord custom "Boss Battle" "Final confrontation"
```

### discord dialogue
Set dialogue/conversation status.

```renpy
discord dialogue "Character Name" "Scene Name"
```

**Examples:**
```renpy
discord dialogue "Alice" "Park"
discord dialogue "Bob" "Coffee Shop"
discord dialogue "Narrator" "Introduction"
```

### discord in_game
Set general gameplay status.

```renpy
discord in_game "Chapter/Scene" "Character"
```

**Examples:**
```renpy
discord in_game "Chapter 1" "Alice"
discord in_game "Prologue" "None"
discord in_game "Ending Route" "Everyone"
```

### discord menu
Set menu navigation status.

```renpy
discord menu "Menu Name"
```

**Examples:**
```renpy
discord menu "Settings"
discord menu "Save Game"
discord menu "Gallery"
```

### discord paused
Set paused status (no parameters).

```renpy
discord paused
```

### discord loading
Set loading status (no parameters).

```renpy
discord loading
```

### discord main_menu
Set main menu status (no parameters).

```renpy
discord main_menu
```

---

## 🎮 Complete Example

```renpy
label start:
    # Game begins
    discord custom "New Game" "Starting adventure"
    
    scene black
    "Welcome to the story..."
    
    # Chapter starts
    discord in_game "Chapter 1" "Introduction"
    
    scene park
    "You find yourself in a peaceful park."
    
    # Character speaks
    discord dialogue "Alice" "Park"
    
    alice "Hey there! Nice to meet you!"
    alice "I've been waiting for someone like you."
    
    # Another character
    discord dialogue "Bob" "Park"
    
    bob "Don't listen to her, she says that to everyone!"
    
    # Player choice
    menu:
        discord custom "Making a choice" "Important decision"
        
        "Trust Alice":
            discord dialogue "Alice" "Park"
            alice "I knew you'd understand!"
            jump alice_route
            
        "Trust Bob":
            discord dialogue "Bob" "Park"
            bob "Smart choice, friend."
            jump bob_route
            
        "Go to Settings":
            discord menu "Settings"
            call screen preferences
            discord in_game "Chapter 1" ""
            jump start

label alice_route:
    discord in_game "Alice Route" "Alice"
    "You decided to trust Alice..."
    return

label bob_route:
    discord in_game "Bob Route" "Bob"
    "You decided to trust Bob..."
    return
```

---

## ⚠️ Important Notes

### String Parameters Must Be Quoted

```renpy
# ✅ Correct - strings in quotes
discord custom "Playing" "Chapter 1"

# ❌ Wrong - missing quotes
discord custom Playing Chapter 1
```

### All Parameters Are Required

For commands that take parameters, you must provide all of them:

```renpy
# ✅ Correct - both parameters
discord dialogue "Alice" "Park"

# ❌ Wrong - missing second parameter
discord dialogue "Alice"
```

**Workaround:** Use empty string for optional info:
```renpy
discord dialogue "Alice" ""
discord in_game "Chapter 1" ""
```

### No Variables Directly

CDS doesn't support variables directly in the command:

```renpy
# ❌ Won't work
$ current_chapter = "Chapter 1"
discord custom current_chapter "Details"

# ✅ Use Python syntax instead
$ discord_set_custom(current_chapter, "Details")
```

### Case Sensitive

Commands must be lowercase:

```renpy
# ✅ Correct
discord custom "State" "Details"

# ❌ Wrong
Discord Custom "State" "Details"
DISCORD CUSTOM "State" "Details"
```

---

## 🔄 CDS vs Python Syntax

| CDS | Python | When to Use |
|-----|--------|-------------|
| `discord custom "A" "B"` | `$ discord_set_custom("A", "B")` | Static text |
| `discord dialogue "A" "B"` | `$ discord_set_dialogue("A", "B")` | Static text |
| `discord paused` | `$ discord_set_paused()` | Always works |
| N/A | `$ discord_set_custom(var, var2)` | Dynamic/variables |
| N/A | `$ discord_rpc.update_presence(...)` | Full control |

**Rule of thumb:**
- Use **CDS** for simple, static status updates
- Use **Python** when you need variables or advanced features

---

## 🛠️ Troubleshooting

### "Unknown discord subcommand"

You used an invalid command name:
```renpy
# ❌ Wrong
discord play "Game"

# ✅ Valid commands
discord custom "State" "Details"
discord dialogue "Char" "Scene"
discord in_game "Chapter" "Char"
discord menu "Menu"
discord paused
discord loading
discord main_menu
```

### "Expected string"

Missing quotes around parameters:
```renpy
# ❌ Wrong
discord custom Playing Chapter

# ✅ Correct
discord custom "Playing" "Chapter"
```

### CDS Not Working At All

1. Check that `libs/01-discord-rpc_ren.py` exists
2. Make sure it's in the `libs/` subfolder
3. Verify the file has `_ren.py` suffix
4. Restart Ren'Py completely

---

## 📚 Related Pages

- [[Usage in Scripts|Usage-In-Scripts]] — Python syntax reference
- [[API Functions|API-Functions]] — Complete function list

---

← [[Usage in Scripts|Usage-In-Scripts]] | [[API Functions|API-Functions]] →
