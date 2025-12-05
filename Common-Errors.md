# ❌ Common Errors & Solutions

**Quick fixes for the most common problems.**

---

## 🔴 Installation Errors

### "pypresence not available"

**Error message:**
```
Warning: pypresence not available. Discord RPC will be disabled.
```

**Cause:** The pypresence library isn't installed or can't be found.

**Solutions:**

1. **Install pypresence:**
   ```bash
   pip install pypresence --target game/python-packages
   ```

2. **Check folder structure:**
   ```
   game/
   └── python-packages/
       └── pypresence/
           ├── __init__.py    ← This file must exist
           └── ...
   ```

3. **Reinstall if corrupted:**
   ```bash
   # Delete the folder first
   rmdir /s /q game\python-packages\pypresence
   
   # Reinstall
   pip install pypresence --target game/python-packages
   ```

---

### "ModuleNotFoundError: No module named 'pypresence'"

**Same as above** — pypresence not installed correctly.

---

### Game Won't Start After Installation

**Cause:** Syntax error in one of the module files.

**Solutions:**

1. **Check Ren'Py console** for specific error messages

2. **Verify file names:**
   - `discord_rpc_ren.py` (not `discord_rpc.py`)
   - `discord_rpc_api_ren.py` (not `discord_rpc_api.py`)
   - `discord_rpc_config.rpy`

3. **Temporarily disable module:**
   Rename files to `.disabled`:
   ```
   discord_rpc_ren.py.disabled
   discord_rpc_api_ren.py.disabled
   discord_rpc_config.rpy.disabled
   ```

4. **Check for copy errors:**
   Re-download and copy the files again.

---

## 🟡 Configuration Errors

### "discord_config.application_id must be set"

**Error message:**
```
Discord RPC Configuration ERRORS:
  ❌ discord_config.application_id must be set to your Discord Application ID
```

**Cause:** Application ID not configured.

**Solution:**

1. Get your Application ID from https://discord.com/developers/applications
2. Edit `discord_rpc_config.rpy`:
   ```python
   define discord_config.application_id = "YOUR_ACTUAL_ID_HERE"
   ```

---

### "application_id should be a 17-19 digit number"

**Error message:**
```
Discord RPC Configuration WARNINGS:
  ⚠️ discord_config.application_id should be a 17-19 digit number
```

**Cause:** Invalid Application ID format.

**Common mistakes:**
```python
# ❌ Wrong - no quotes
define discord_config.application_id = 1156789012345678901

# ❌ Wrong - too short
define discord_config.application_id = "12345"

# ❌ Wrong - contains letters
define discord_config.application_id = "abc123def456"

# ✅ Correct
define discord_config.application_id = "1156789012345678901"
```

---

### "NameError: name 'discord_config' is not defined"

**Cause:** Config file not loaded or has syntax errors.

**Solutions:**

1. **Check file exists:** `game/discord_rpc_config.rpy`

2. **Check init offset:**
   ```python
   # Must be at the top of discord_rpc_config.rpy
   init offset = -970
   ```

3. **Check for syntax errors** in the config file

---

## 🟠 Connection Errors

### "Discord not found" / "No Discord client"

**Cause:** Discord isn't running.

**Solutions:**

1. **Start Discord** before launching your game
2. **Make sure you're logged in** to Discord
3. **Check Discord is in system tray** (not just closed)
4. **Restart Discord** completely

---

### Status Stuck on "Connecting"

**Cause:** Connection timeout or Discord not responding.

**Solutions:**

1. **Restart Discord**

2. **Increase timeout:**
   ```python
   define discord_config.connection = {
       "startup_timeout": 10.0,      # Increase from 5.0
       "connection_timeout": 60.0,   # Increase from 30.0
   }
   ```

3. **Disable sync startup:**
   ```python
   define discord_config.connection = {
       "startup_sync_enabled": False,
   }
   ```

4. **Manual reconnect:**
   ```python
   $ discord_rpc.disconnect()
   $ discord_rpc.connect()
   ```

---

### "Connection refused"

**Cause:** Discord is blocking the connection.

**Solutions:**

1. **Check firewall settings** — allow your game
2. **Check antivirus** — add game to exceptions
3. **Restart Discord** with admin privileges
4. **Reinstall Discord** if problem persists

---

### Status Shows "Error" Constantly

**Cause:** Invalid Application ID or Discord API issue.

**Solutions:**

1. **Verify Application ID** is correct
2. **Create new Discord application** and use new ID
3. **Check Discord status** at https://discordstatus.com
4. **Reset retry count:**
   ```python
   $ discord_rpc.retry_count = 0
   $ discord_rpc.last_error = None
   $ discord_rpc.connect()
   ```

---

## 🔵 Runtime Errors

### "discord_rpc is not defined"

**Cause:** Module not initialized.

**Solutions:**

1. **Check file names** have `_ren.py` suffix
2. **Check init order** — config must load first
3. **Verify all required files** are present

---

### Status Not Updating

**Cause:** Not connected or RPC disabled.

**Solution — Check status first:**
```python
if discord_rpc.enabled and discord_rpc.connected:
    $ discord_set_custom("My Status", "Details")
else:
    $ print("Discord RPC not available")
    $ print(f"Enabled: {discord_rpc.enabled}")
    $ print(f"Connected: {discord_rpc.connected}")
    $ print(f"Status: {discord_rpc.get_status()}")
```

---

### Images Not Showing

**Cause:** Image not uploaded or wrong name.

**Solutions:**

1. **Wait 15 minutes** — images take time to propagate
2. **Restart Discord**
3. **Verify image name** matches exactly:
   ```python
   # In Discord: uploaded as "my_logo"
   # In config:
   define discord_config.large_images = {
       "game_icon": "my_logo",  # Must match exactly
   }
   ```
4. **Check image is uploaded** in Discord Developer Portal

---

### Buttons Not Visible

**Cause:** You can't see your own buttons.

**This is normal!** Discord doesn't show buttons on your own profile.

**To test:** Ask a friend to check your status, or use a second Discord account.

---

## 🟣 CDS Errors

### "Unknown discord subcommand"

**Cause:** Invalid CDS command.

**Valid commands:**
```renpy
discord custom "State" "Details"
discord dialogue "Character" "Scene"
discord in_game "Chapter" "Character"
discord menu "Menu Name"
discord paused
discord loading
discord main_menu
```

---

### "Expected string"

**Cause:** Missing quotes in CDS command.

```renpy
# ❌ Wrong
discord custom Playing Chapter

# ✅ Correct
discord custom "Playing" "Chapter"
```

---

### CDS Commands Not Working

**Cause:** CDS file not installed.

**Solution:**
1. Copy `libs/01-discord-rpc_ren.py` to `game/libs/`
2. Make sure the `libs/` folder exists
3. Restart Ren'Py

---

## 🔧 Diagnostic Commands

Run these in Ren'Py console (Shift+O) to diagnose issues:

```python
# Check module availability
print("Module loaded:", 'discord_rpc' in dir(store))
print("pypresence:", PYPRESENCE_AVAILABLE)

# Check configuration
print("App ID:", discord_config.application_id)
print("Game name:", get_game_name())

# Check connection
print("Enabled:", discord_rpc.enabled)
print("Connected:", discord_rpc.connected)
print("Status:", discord_rpc.get_status())

# Check errors
info = discord_rpc.get_status_info()
print("Last error:", info['last_error'])
print("Retry count:", info['retry_count'])

# Test update
discord_set_custom("Test", "Diagnostic")
```

---

## 📞 Still Having Issues?

1. Check the [[FAQ]]
2. Search [existing issues](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/issues)
3. Create a [new issue](https://github.com/ElysiumDevelopment/ElysiumDiscordRPC/issues/new) with:
   - Ren'Py version
   - Operating system
   - Error messages
   - Steps to reproduce

---

← [[Auto Tracking|Auto-Tracking]] | [[FAQ]] →
