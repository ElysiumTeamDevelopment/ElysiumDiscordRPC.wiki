# 🖼️ Adding Images to Discord

**How to upload and use custom images in your Discord Rich Presence.**

---

## 📋 Overview

Discord Rich Presence can show two images:
- **Large Image** — Main image (big square)
- **Small Image** — Small icon in the corner of the large image

Both are optional but make your game look much better in Discord!

---

## 📤 Uploading Images to Discord

### Step 1: Open Discord Developer Portal

Go to: https://discord.com/developers/applications

Select your application.

### Step 2: Navigate to Art Assets

1. Click **"Rich Presence"** in the left sidebar
2. Click **"Art Assets"**

### Step 3: Upload Images

1. Click **"Add Image(s)"** button
2. Select your image files
3. Wait for upload to complete

### Image Requirements

| Property | Requirement |
|----------|-------------|
| **Format** | PNG, JPG, or GIF |
| **Minimum size** | 512×512 pixels (recommended) |
| **Maximum size** | 1024×1024 pixels |
| **File size** | Under 256 KB |
| **Limit** | 300 images per application |

### Step 4: Note the Image Names

After uploading, Discord assigns a **name** (key) to each image.

**Example:**
- You upload: `my_game_logo.png`
- Discord names it: `my_game_logo`

**This name is what you use in your code!**

---

## ⚙️ Configuring Images in Your Game

### In discord_rpc_config.rpy

Define your image mappings:

```python
# Large images (main display)
define discord_config.large_images = {
    "game_icon": "my_game_logo",        # Key: "game_icon", Discord name: "my_game_logo"
    "menu": "title_screen",
    "gameplay": "game_background",
    "chapter1": "forest_scene",
    "chapter2": "city_scene",
    "ending": "sunset_scene",
}

# Small images (corner icon)
define discord_config.small_images = {
    "playing": "play_icon",
    "paused": "pause_icon",
    "menu": "menu_icon",
    "reading": "book_icon",
}
```

### How the Mapping Works

```
Your Code          →    Config Key    →    Discord Asset Name
─────────────────────────────────────────────────────────────
large_image="game_icon"  →  "game_icon"  →  "my_game_logo"
```

---

## 🎮 Using Images in Your Game

### In Status Updates

```python
# Using config key
$ discord_set_custom("Playing", "Chapter 1", large_image="game_icon")

# The module looks up "game_icon" in discord_config.large_images
# and sends "my_game_logo" to Discord
```

### In Templates

```python
define discord_config.main_menu_presence = {
    "state": "In Main Menu",
    "details": None,
    "large_image": "game_icon",      # Uses the key from large_images
    "large_text": "My Game",
    "small_image": "menu",           # Uses the key from small_images
    "small_text": "Main Menu"
}
```

### Direct Discord Names

You can also use Discord asset names directly:

```python
$ discord_rpc.update_presence(
    state="Playing",
    large_image="my_game_logo",      # Direct Discord asset name
    small_image="play_icon"
)
```

---

## 📸 Recommended Images

### Essential Images

| Purpose | Suggested Key | Description |
|---------|---------------|-------------|
| Main icon | `game_icon` | Your game's logo |
| Menu | `menu` | Main menu background or icon |
| Gameplay | `gameplay` | Generic gameplay image |

### Optional Images

| Purpose | Suggested Key | Description |
|---------|---------------|-------------|
| Chapters | `chapter1`, `chapter2`, etc. | Chapter-specific backgrounds |
| Characters | `alice`, `bob`, etc. | Character portraits |
| Locations | `park`, `school`, etc. | Location backgrounds |
| Endings | `ending_good`, `ending_bad` | Ending-specific images |
| States | `playing`, `paused`, `reading` | Status indicator icons |

---

## 🎨 Image Design Tips

### Large Image (512×512)

- **Use your game's key art or logo**
- Keep important details in the center
- Works well as a square crop
- Avoid tiny text (won't be readable)

### Small Image (512×512, displays small)

- **Simple icons work best**
- High contrast for visibility
- Recognizable at small sizes
- Consider using symbols/icons

### Color Considerations

- Discord has dark and light themes
- Test your images on both
- Avoid pure black or white backgrounds
- Add slight padding around edges

---

## 🔧 Troubleshooting Images

### Image Not Showing

**Wait for propagation:**
- New images can take up to 15 minutes to appear
- Restart Discord to speed this up

**Check the name:**
```python
# In Ren'Py console
$ print(discord_config.large_images)
# Verify the key and Discord name match
```

**Verify upload:**
- Go back to Discord Developer Portal
- Check that the image appears in Art Assets

### Wrong Image Showing

**Check your mapping:**
```python
# Make sure the key matches what you're using
define discord_config.large_images = {
    "game_icon": "correct_discord_name",  # ← Check this
}
```

### Image Quality Issues

- Upload higher resolution (512×512 minimum)
- Use PNG for logos/icons
- Use JPG for photos/complex images
- Keep file size under 256 KB

---

## 📝 Complete Example

### Discord Assets Uploaded

| File Uploaded | Discord Name |
|---------------|--------------|
| logo.png | `logo` |
| menu_bg.png | `menu_bg` |
| forest.jpg | `forest` |
| city.jpg | `city` |
| play.png | `play` |
| pause.png | `pause` |

### Configuration

```python
# discord_rpc_config.rpy

define discord_config.large_images = {
    "game_icon": "logo",
    "menu": "menu_bg",
    "chapter1": "forest",
    "chapter2": "city",
}

define discord_config.small_images = {
    "playing": "play",
    "paused": "pause",
}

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
```

### Usage in Script

```python
label start:
    # Uses "logo" as large image
    $ discord_set_main_menu()
    
label chapter1:
    # Uses "forest" as large image
    $ discord_set_custom("Chapter 1", "The Forest", large_image="chapter1")
    
label chapter2:
    # Uses "city" as large image
    $ discord_set_custom("Chapter 2", "The City", large_image="chapter2")
```

---

## 🔗 Related Pages

- [[Discord App Setup|Discord-App-Setup]] — Creating your Discord application
- [[Basic Configuration|Basic-Configuration]] — Configuration basics
- [[Usage in Scripts|Usage-In-Scripts]] — Using images in your game

---

← [[Advanced Configuration|Advanced-Configuration]] | [[Usage in Scripts|Usage-In-Scripts]] →
