# 🔧 Creating a Discord Application

**Step-by-step guide to setting up your Discord Developer Application.**

---

## Why Do I Need This?

Discord requires an **Application ID** to identify your game. This is how Discord knows which game is being played and what images/buttons to show.

**It's free and takes about 5 minutes!**

---

## Step 1: Open Discord Developer Portal

Go to: **https://discord.com/developers/applications**

Log in with your Discord account (the same one you use for chatting).

---

## Step 2: Create New Application

1. Click the **"New Application"** button (blue button, top right)
2. Enter your **game's name** in the popup
3. Check the box to agree to Discord's Terms of Service
4. Click **"Create"**

**Tips for naming:**
- Use your game's actual name
- This name appears in Discord as "Playing **[Your Name]**"
- You can change it later

---

## Step 3: Copy Application ID

After creating the application, you'll be on the **General Information** page.

1. Find **"APPLICATION ID"** section
2. You'll see a long number like `1156789012345678901`
3. Click the **"Copy"** button next to it

**Save this ID somewhere!** You'll need it for configuration.

---

## Step 4: (Optional) Customize Your Application

### Add an App Icon
1. Click on the default icon
2. Upload your game's logo (recommended: 512x512px PNG)
3. This icon appears in some Discord views

### Add a Description
Write a short description of your game. This appears in some Discord interfaces.

---

## Step 5: Set Up Rich Presence Images

This is how you add custom images that appear in Discord status.

### 5.1 Go to Rich Presence Settings
1. In the left sidebar, click **"Rich Presence"**
2. Click **"Art Assets"**

### 5.2 Upload Images
1. Click **"Add Image(s)"**
2. Select your images
3. Wait for upload to complete

### Image Requirements
| Property | Requirement |
|----------|-------------|
| **Format** | PNG, JPG, GIF |
| **Size** | Min 512x512px recommended |
| **Max file size** | 256 KB |
| **Max images** | 300 per application |

### 5.3 Name Your Images

After uploading, each image gets a **name** (also called "key").

**Important:** This name is what you use in your code!

**Example:**
- Upload: `my_game_logo.png`
- Discord names it: `my_game_logo`
- In config: `"large_image": "my_game_logo"`

### Recommended Images to Upload

| Image | Purpose | Suggested Name |
|-------|---------|----------------|
| Game logo | Main large image | `game_icon` or `main_logo` |
| Menu background | Main menu status | `menu` |
| Gameplay scene | In-game status | `gameplay` |
| Chapter backgrounds | Chapter-specific | `chapter1`, `chapter2`, etc. |
| Character portraits | Character dialogue | `alice`, `bob`, etc. |

---

## Step 6: (Optional) Add Buttons

You can add up to 2 buttons that appear in the Discord status.

### In Your Config File

```python
define discord_config.buttons = [
    {
        "label": "Play Game",
        "url": "https://your-game-website.com"
    },
    {
        "label": "Join Discord",
        "url": "https://discord.gg/your-server"
    }
]
```

**Button Rules:**
- Maximum 2 buttons
- Each needs a `label` (text) and `url` (link)
- Labels max 32 characters
- URLs must be valid https:// links
- **Note:** You can't see buttons on your own profile!

---

## Step 7: Test Your Setup

### Quick Test
1. Make sure Discord is running
2. Launch your Ren'Py game
3. Check your Discord profile (or ask a friend to check)

### What You Should See
- Your game name under "Playing"
- Your uploaded image (if configured)
- Elapsed time
- Buttons (visible to others, not yourself)

---

## 📋 Quick Reference

### Where to Find Things

| What | Where |
|------|-------|
| Application ID | General Information → APPLICATION ID |
| Upload images | Rich Presence → Art Assets |
| App icon | General Information → App Icon |
| OAuth2 settings | OAuth2 (not needed for RPC) |

### Application ID Format
- 17-19 digit number
- Example: `1156789012345678901`
- Always use as a **string** in config: `"1156789012345678901"`

---

## ❓ Common Questions

### Can I have multiple applications?
Yes! You can create as many as you need. Each game should have its own application.

### Can I change the name later?
Yes, you can change the application name anytime in General Information.

### Do images update immediately?
No, it can take up to 15 minutes for new images to appear. Restarting Discord can help.

### Why can't I see my own buttons?
Discord doesn't show buttons on your own profile. Ask a friend to check, or use a second account.

### Is this free?
Yes, completely free!

---

## 🔗 Useful Links

- [Discord Developer Portal](https://discord.com/developers/applications)
- [Discord Rich Presence Documentation](https://discord.com/developers/docs/rich-presence/how-to)
- [Discord Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service)

---

← [[Installation]] | [[Basic Configuration|Basic-Configuration]] →
