# 🎨 Adding to Settings Menu

**How to add Discord RPC controls to your game's settings.**

---

## 🚀 Quick Method: Use Built-in Screen

If you installed `discord_rpc_settings.rpy`, you already have a ready-made settings screen!

### Add Button to Your Preferences

In your `screens.rpy`, find the preferences screen and add:

```python
textbutton "Discord RPC" action Show("discord_rpc_settings")
```

**Example placement:**
```python
screen preferences():
    # ... your existing code ...
    
    vbox:
        # ... other settings ...
        
        textbutton "Discord RPC" action Show("discord_rpc_settings")
```

That's it! Players can now access Discord RPC settings.

---

## 🔧 Custom Integration

Want to integrate Discord RPC into your existing settings? Here's how:

### Simple Toggle

Add a simple on/off toggle:

```python
screen preferences():
    vbox:
        # ... other settings ...
        
        hbox:
            text "Discord RPC:"
            textbutton "On" action SetVariable("persistent.discord_rpc_enabled", True) selected persistent.discord_rpc_enabled
            textbutton "Off" action SetVariable("persistent.discord_rpc_enabled", False) selected not persistent.discord_rpc_enabled
```

### Toggle with Status Display

Show current connection status:

```python
screen preferences():
    vbox:
        hbox:
            text "Discord RPC:"
            textbutton "On" action [SetVariable("persistent.discord_rpc_enabled", True), Function(discord_rpc.enable)] selected persistent.discord_rpc_enabled
            textbutton "Off" action [SetVariable("persistent.discord_rpc_enabled", False), Function(discord_rpc.disable)] selected not persistent.discord_rpc_enabled
        
        $ status_info = discord_rpc.get_status_info()
        text "Status: {color=[status_info['color']]}[status_info['status']]{/color}" size 14
```

### Full Settings Panel

Complete settings with all options:

```python
screen discord_settings():
    modal True
    
    frame:
        xalign 0.5
        yalign 0.5
        xsize 600
        ysize 400
        
        vbox:
            spacing 20
            
            label "Discord RPC Settings" xalign 0.5
            
            # Enable/Disable
            hbox:
                text "Discord RPC:"
                textbutton "Enabled" action SetVariable("persistent.discord_rpc_enabled", True) selected persistent.discord_rpc_enabled
                textbutton "Disabled" action SetVariable("persistent.discord_rpc_enabled", False) selected not persistent.discord_rpc_enabled
            
            # Status display
            $ status_info = discord_rpc.get_status_info()
            text "Connection: {color=[status_info['color']]}[status_info['status']]{/color}"
            
            if status_info['last_error']:
                text "Error: [status_info['last_error']]" size 12 color "#ff6666"
            
            # Control buttons
            hbox:
                spacing 10
                textbutton "Connect" action Function(discord_rpc.enable) sensitive not discord_rpc.connected
                textbutton "Disconnect" action Function(discord_rpc.disable) sensitive discord_rpc.connected
                textbutton "Reconnect" action [Function(discord_rpc.disconnect), Function(discord_rpc.connect)]
            
            # Close button
            textbutton "Close" action Hide("discord_settings") xalign 0.5
```

---

## 📝 Persistent Variables

The module uses these persistent variables:

| Variable | Type | Default | Purpose |
|----------|------|---------|---------|
| `persistent.discord_rpc_enabled` | bool | True | Enable/disable RPC |
| `persistent.discord_rpc_client_id` | str | Config value | Application ID |
| `persistent.discord_rpc_sync_startup` | bool | True | Sync on startup |

### Using in Screens

```python
# Check if enabled
if persistent.discord_rpc_enabled:
    text "Discord RPC is ON"

# Toggle
textbutton "Toggle" action ToggleVariable("persistent.discord_rpc_enabled")

# Set specific value
textbutton "Enable" action SetVariable("persistent.discord_rpc_enabled", True)
```

---

## 🎯 Common Patterns

### Settings in Main Menu

```python
screen main_menu():
    # ... your menu ...
    
    vbox:
        textbutton "Start" action Start()
        textbutton "Load" action ShowMenu("load")
        textbutton "Settings" action ShowMenu("preferences")
        textbutton "Discord RPC" action Show("discord_rpc_settings")  # Add this
        textbutton "Quit" action Quit()
```

### Settings in Game Menu

```python
screen game_menu():
    # ... your menu ...
    
    vbox:
        textbutton "Save" action ShowMenu("save")
        textbutton "Load" action ShowMenu("load")
        textbutton "Settings" action ShowMenu("preferences")
        textbutton "Discord" action Show("discord_rpc_settings")  # Add this
        textbutton "Main Menu" action MainMenu()
```

### Quick Toggle in Corner

```python
screen quick_menu():
    # ... your quick menu ...
    
    hbox:
        # ... other buttons ...
        
        # Discord toggle icon
        imagebutton:
            idle "gui/discord_icon.png"
            action Function(toggle_discord_rpc)
            tooltip "Toggle Discord RPC"
```

---

## 🔄 Applying Settings

When settings change, apply them:

```python
init python:
    def apply_discord_settings():
        """Apply Discord RPC settings from persistent"""
        if persistent.discord_rpc_enabled:
            if not discord_rpc.enabled:
                discord_rpc.enable()
        else:
            if discord_rpc.enabled:
                discord_rpc.disable()
```

Use in screen:
```python
textbutton "Apply" action Function(apply_discord_settings)
```

Or auto-apply on change:
```python
textbutton "Enable" action [
    SetVariable("persistent.discord_rpc_enabled", True),
    Function(discord_rpc.enable)
]
```

---

## 🎨 Styling Examples

### Styled Toggle

```python
style discord_toggle_button:
    background "#333333"
    hover_background "#444444"
    selected_background "#4CAF50"
    padding (10, 5)

screen discord_toggle():
    hbox:
        style_prefix "discord_toggle"
        textbutton "ON" action SetVariable("persistent.discord_rpc_enabled", True) selected persistent.discord_rpc_enabled
        textbutton "OFF" action SetVariable("persistent.discord_rpc_enabled", False) selected not persistent.discord_rpc_enabled
```

### Status Indicator

```python
screen discord_status_indicator():
    $ status = discord_rpc.get_status()
    $ color = discord_rpc.get_status_info()['color']
    
    hbox:
        spacing 5
        text "●" color color size 20  # Colored dot
        text status size 14
```

---

## ⚠️ Important Notes

### Screen Updates

Discord status doesn't auto-refresh in screens. To update:

```python
# Add a timer to refresh
screen discord_settings():
    timer 1.0 repeat True action NullAction()  # Forces screen refresh
    
    # ... rest of screen ...
```

### Error Handling

Always handle potential errors:

```python
screen discord_settings():
    if 'discord_rpc' in dir(store):
        # Discord RPC is available
        text "Status: [discord_rpc.get_status()]"
    else:
        # Discord RPC not installed
        text "Discord RPC not available"
```

---

## 📚 Related Pages

- [[Auto Tracking|Auto-Tracking]] — Automatic status updates
- [[API Functions|API-Functions]] — All available functions

---

← [[API Functions|API-Functions]] | [[Auto Tracking|Auto-Tracking]] →
