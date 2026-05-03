# 🎨 Adding to Settings Menu

**How to add Discord RPC controls to your game's settings.**

---

## 🚀 Quick Method: Use Built-in Screen

If you installed `discord_rpc_settings.rpy`, you already have a ready-made settings screen.

In your `screens.rpy`, add a button to your navigation or preferences screen:

```renpy
textbutton "Discord RPC" action Show("discord_rpc_settings")
```

Example:

```renpy
screen navigation():
    vbox:
        textbutton _("Start") action Start()
        textbutton _("Load") action ShowMenu("load")
        textbutton _("Preferences") action ShowMenu("preferences")
        textbutton _("Discord RPC") action Show("discord_rpc_settings")
        textbutton _("Quit") action Quit()
```

---

## 🔌 Inline Connect / Disconnect Buttons

Use this when you want small Discord RPC controls directly inside the normal `preferences` screen.

**Important:** these buttons connect or disconnect the live Discord IPC connection. They do not permanently disable the feature in player preferences.

### 1. Add helper functions

Put this near the `preferences` screen in `screens.rpy`, or in any `init python:` block loaded after the Discord RPC module:

```renpy
init python:
    def set_discord_rpc_connected(connected):
        """Connect/disconnect Discord RPC from screen actions."""
        if connected:
            if not discord_rpc.enabled:
                discord_rpc.enabled = True
            discord_rpc.connect()
            renpy.notify(_("Discord RPC connected."))
        else:
            discord_rpc.disconnect()
            renpy.notify(_("Discord RPC disconnected."))

        # Keep menu screens open. Do not return True/False from button actions.
        return None
```

### 2. Add buttons to `screen preferences()`

Find the first settings `hbox` in your `screen preferences()` and add a new `vbox`:

```renpy
screen preferences():
    tag menu

    use game_menu(_("Preferences"), scroll="viewport"):

        vbox:

            hbox:
                box_wrap True

                if renpy.variant("pc") or renpy.variant("web"):
                    vbox:
                        style_prefix "radio"
                        label _("Display")
                        textbutton _("Window") action Preference("display", "window")
                        textbutton _("Fullscreen") action Preference("display", "fullscreen")

                vbox:
                    style_prefix "check"
                    label _("Skip")
                    textbutton _("Unseen Text") action Preference("skip", "toggle")
                    textbutton _("After Choices") action Preference("after choices", "toggle")
                    textbutton _("Transitions") action InvertSelected(Preference("transitions", "toggle"))

            null height gui.pref_spacing

            hbox:
                box_wrap True

                vbox:
                    style_prefix "radio"
                    label _("Discord RPC")
                    textbutton _("Connected"):
                        action Function(set_discord_rpc_connected, True)
                        selected discord_rpc.connected
                    textbutton _("Disconnected"):
                        action Function(set_discord_rpc_connected, False)
                        selected not discord_rpc.connected

            null height (4 * gui.pref_spacing)

            # Your existing sliders continue here.
```

### Why use wrapper function?

Do not use this directly in menu buttons:

```renpy
textbutton _("Connected") action Function(discord_rpc.enable)
```

`discord_rpc.enable()` returns `True` or `False`. In menu screens, returning a value from an action can close the menu or continue game flow in unwanted ways. Wrapper returns `None`, so player stays in settings.

---

## ✅ Feature Enable / Disable Switch

If you want a true persistent on/off preference, use `persistent.discord_rpc_enabled`.

This setting controls whether the module should be considered enabled by default. It is different from temporary connect/disconnect.

```renpy
hbox:
    text _("Discord RPC:")
    textbutton _("Enabled"):
        action SetVariable("persistent.discord_rpc_enabled", True)
        selected persistent.discord_rpc_enabled
    textbutton _("Disabled"):
        action SetVariable("persistent.discord_rpc_enabled", False)
        selected not persistent.discord_rpc_enabled
```

Apply the preference:

```renpy
init python:
    def apply_discord_rpc_preference():
        if persistent.discord_rpc_enabled:
            discord_rpc.enable()
        else:
            discord_rpc.disable()
        return None
```

Use it with an Apply button:

```renpy
textbutton _("Apply") action Function(apply_discord_rpc_preference)
```

---

## 📊 Status Display

Show live connection status:

```renpy
$ status_info = discord_rpc.get_status_info()
text _("Status: {color=[status_info['color']]}[status_info['status']]{/color}")

if status_info["last_error"]:
    text _("Last error: [status_info['last_error']]") size 12 color "#ff6666"
```

If you want the status text to refresh while the screen is open:

```renpy
timer 1.0 repeat True action NullAction()
```

---

## 🧩 Full Inline Panel

Copy this into `screen preferences()` if you want feature switch, live connection buttons, and status in one compact block:

```renpy
init python:
    def set_discord_rpc_connected(connected):
        if connected:
            if not discord_rpc.enabled:
                discord_rpc.enabled = True
            discord_rpc.connect()
            renpy.notify(_("Discord RPC connected."))
        else:
            discord_rpc.disconnect()
            renpy.notify(_("Discord RPC disconnected."))
        return None

    def apply_discord_rpc_preference():
        if persistent.discord_rpc_enabled:
            discord_rpc.enable()
        else:
            discord_rpc.disable()
        return None

screen preferences():
    tag menu

    use game_menu(_("Preferences"), scroll="viewport"):

        vbox:
            timer 1.0 repeat True action NullAction()

            hbox:
                box_wrap True

                vbox:
                    style_prefix "radio"
                    label _("Discord RPC")
                    textbutton _("Connected"):
                        action Function(set_discord_rpc_connected, True)
                        selected discord_rpc.connected
                    textbutton _("Disconnected"):
                        action Function(set_discord_rpc_connected, False)
                        selected not discord_rpc.connected

                vbox:
                    style_prefix "radio"
                    label _("RPC Startup")
                    textbutton _("Enabled"):
                        action [SetVariable("persistent.discord_rpc_enabled", True), Function(apply_discord_rpc_preference)]
                        selected persistent.discord_rpc_enabled
                    textbutton _("Disabled"):
                        action [SetVariable("persistent.discord_rpc_enabled", False), Function(apply_discord_rpc_preference)]
                        selected not persistent.discord_rpc_enabled

            $ status_info = discord_rpc.get_status_info()
            text _("Status: {color=[status_info['color']]}[status_info['status']]{/color}")

            if status_info["last_error"]:
                text _("Last error: [status_info['last_error']]") size 12 color "#ff6666"

            null height (4 * gui.pref_spacing)

            # Continue with your normal preferences here.
```

---

## 🎯 Common Patterns

### Main Menu Button

```renpy
screen navigation():
    vbox:
        textbutton _("Start") action Start()
        textbutton _("Load") action ShowMenu("load")
        textbutton _("Preferences") action ShowMenu("preferences")
        textbutton _("Discord RPC") action Show("discord_rpc_settings")
        textbutton _("Quit") action Quit()
```

### Quick Menu Connect Toggle

```renpy
init python:
    def toggle_discord_rpc_connection():
        if discord_rpc.connected:
            discord_rpc.disconnect()
            renpy.notify(_("Discord RPC disconnected."))
        else:
            if not discord_rpc.enabled:
                discord_rpc.enabled = True
            discord_rpc.connect()
            renpy.notify(_("Discord RPC connected."))
        return None

screen quick_menu():
    hbox:
        textbutton _("RPC") action Function(toggle_discord_rpc_connection)
```

### Show Small Status Indicator

```renpy
screen discord_status_indicator():
    $ status_info = discord_rpc.get_status_info()

    hbox:
        spacing 5
        text "●" color status_info["color"] size 20
        text status_info["status"] size 14
```

---

## 📝 Persistent Variables

| Variable | Type | Default | Purpose |
|----------|------|---------|---------|
| `persistent.discord_rpc_enabled` | bool | True | Persistent feature preference. When false, module should stay disabled. |
| `persistent.discord_rpc_client_id` | str | Config value | User override for Application ID. |
| `persistent.discord_rpc_sync_startup` | bool | True | Whether startup connect waits briefly. |

Connection state lives on `discord_rpc.connected`. Use it for live connect/disconnect UI.

---

## ⚠️ Important Notes

- Use `discord_rpc.connect()` / `discord_rpc.disconnect()` for temporary connection controls.
- Use `discord_rpc.enable()` / `discord_rpc.disable()` for feature-level enable/disable.
- In screen button actions, prefer small wrapper functions that return `None`.
- Do not make a button action call `Function(discord_rpc.enable)` directly unless you are okay with its return value affecting menu flow.
- Delete old `.rpyc` files or use Ren'Py "Force Recompile" after editing screens.

---

## 📚 Related Pages

- [[API Functions|API-Functions]] — All available functions
- [[Usage in Scripts|Usage-In-Scripts]] — Update status from labels
- [[Auto Tracking|Auto-Tracking]] — Automatic status updates

---

← [[API Functions|API-Functions]] | [[Auto Tracking|Auto-Tracking]] →
