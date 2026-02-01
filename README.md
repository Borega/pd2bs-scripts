# pd2bs-scripts

**Scripts for PD2BS - Kolbot Automation for Project D2**

This repository contains the Kolbot scripts and configurations for Project D2 (PD2BS). These scripts enable automated gameplay, item management, and various bot functionalities for Diablo 2.

> **⚠️ Use at your own risk.** This is a third-party automation tool. Make sure you understand the risks before using.

---

## Table of Contents

1. [Quick Start Guide](#quick-start-guide)
2. [Installation](#installation)
3. [First-Time Setup](#first-time-setup)
4. [Configuration Guide](#configuration-guide)
5. [Frequently Asked Questions](#frequently-asked-questions)
6. [Troubleshooting](#troubleshooting)
7. [Contributing](#contributing)

---

## Quick Start Guide

**New to PD2BS?** Follow these steps in order:

1. [Install Dependencies](#1-install-dependencies)
2. [Download PD2BS](#2-download-pd2bs)
3. [Install Kolbot Scripts](#3-install-kolbot-scripts)
4. [Create Your First Profile](#4-create-your-first-profile)
5. [Generate Character Config](#5-generate-character-config)
6. [Configure Your Character](#6-configure-your-character)
7. [Start Botting](#7-start-botting)

**Estimated Time:** 30-60 minutes for first-time setup

---

## Installation

### 1. Install Dependencies

PD2BS requires the following Visual C++ Redistributable Packages. Install these **before** continuing:

- **[Microsoft Visual C++ 2010 Redistributable Package (x86)](https://www.microsoft.com/en-us/download/details.aspx?id=5555)**
- **[Microsoft Visual C++ 2015-2019 Redistributable Package (x86)](https://aka.ms/vs/16/release/vc_redist.x86.exe)**

> **Note:** These are 32-bit (x86) versions, even on 64-bit Windows systems.

### 2. Download PD2BS

Download the latest release of PD2BS from one of these sources:

- **Primary:** [https://shako.org/pd2bs-release.zip](https://shako.org/pd2bs-release.zip)
- **Discord:** Join [https://discord.gg/jwkm47kX](https://discord.gg/jwkm47kX) and check the `#downloads` channel

**Important:** Add PD2BS files to your antivirus exclusions to prevent false positives:
- `D2Bot.exe`
- `D2M.dll`
- `D2BS.dll`

### 3. Install Kolbot Scripts

1. Download this repository:
   - Click the green **"Code"** button → **"Download ZIP"**
   - Or clone with Git: `git clone https://github.com/Borega/pd2bs-scripts.git`

2. Extract the `kolbot` folder from this repository

3. Replace the `kolbot` folder in your PD2BS installation:
   - Location: `\d2bs\kolbot\`
   - **Backup the original folder first** (rename to `kolbot_backup`)

4. Verify the structure:
   ```
   d2bs/
   └── kolbot/
       ├── libs/
       ├── pickit/
       ├── sdk/
       └── ...
   ```

> **💡 Tip:** Scripts are updated frequently. Update the `kolbot` folder periodically to get the latest fixes and features.

---

## First-Time Setup

### 4. Create Your First Profile

Each profile represents one bot instance. If you want to run multiple characters, create a profile for each.

**Steps:**

1. Open **PD2Bot Manager** (D2Bot.exe)

2. Click **"Add"** to create a new profile

3. Fill in the profile settings:

   | Setting | Description | Example |
   |---------|-------------|---------|
   | **Profile Name** | Unique name (no spaces/special chars) | `MySorc` |
   | **Account** | Your PD2 account name | `MyAccount` |
   | **Password** | Your PD2 account password | `********` |
   | **Character** | Character name to use | `MySorcName` |
   | **Game Info** | Game name/password (use password!) | `game1/pass1` |
   | **Difficulty** | Game difficulty | `Hell` |
   | **Game Path** | Path to `Game.exe` | `C:\ProjectD2\Game.exe` |
   | **Entry Script** | Bot mode (see below) | `D2BotLead.dbj` |

   **Entry Script Options:**
   - `D2BotLead.dbj` - Automated botting (most common)
   - `D2BotMap.dbj` - Manual play with bot features
   - `D2BotFollow.dbj` - Follower bot
   - `D2BotMule.dbj` - Mule character

4. Click **"Apply"** then **"OK"**

5. Select your profile and click **"Start"**

   - The game should launch and log in automatically
   - You'll see console messages at the top of the screen

### 5. Generate Character Config

**First-time characters need a configuration file generated:**

1. Once in-game, press **`Home`** key
2. Then press **`Space`** key
3. The game window will close (this is normal)
4. A config file has been created at: `\d2bs\kolbot\libs\config\[Class].[CharacterName].js`

   Example: If your character is a Sorceress named "MySorc", the file will be:
   `Sorceress.MySorc.js`

5. Try starting the bot again - you'll likely see errors (this is expected for first-time setup)

### 6. Configure Your Character

Open your character config file in **Notepad++** (or any code editor - **NOT regular Notepad**):

**Location:** `\d2bs\kolbot\libs\config\[Class].[CharacterName].js`

#### Essential Configuration Steps:

**Step 1: Disable UserAddon**
```javascript
Scripts.UserAddon = false; // MUST be false to run boss/area scripts
```

**Step 2: Configure Attack Skills** ⚠️ **MOST COMMON FIRST ERROR**

Find the `Config.AttackSkill` section and set at minimum:
```javascript
Config.AttackSkill[1] = 37; // Primary skill to bosses (example: 37 = Frozen Orb)
Config.AttackSkill[3] = 37; // Primary skill to others
```

**Finding Skill IDs:**
- Check: [https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)
- Use `CTRL+F` in your config file to search for "AttackSkill"

**Step 3: Configure Inventory**

Find `Config.Inventory` and set up your inventory lock pattern:
```javascript
Config.Inventory[0] = [1,1,1,1,1,1,1,1,1,0]; // Row 1: 1 = usable, 0 = locked
Config.Inventory[1] = [1,1,1,1,1,1,1,1,1,0]; // Row 2
Config.Inventory[2] = [1,1,1,1,1,1,1,1,1,0]; // Row 3
Config.Inventory[3] = [1,1,1,1,1,1,1,1,1,0]; // Row 4
Config.Inventory[4] = [0,0,0,0,0,0,0,0,0,0]; // Row 5: Locked (for charms)
Config.Inventory[5] = [0,0,0,0,0,0,0,0,0,0]; // Row 6: Locked
Config.Inventory[6] = [0,0,0,0,0,0,0,0,0,0]; // Row 7: Locked
Config.Inventory[7] = [0,0,0,0,0,0,0,0,0,0]; // Row 8: Locked
```

- **`1`** = Bot can use this slot (for items, potions)
- **`0`** = Bot will never touch this slot (for charms, tomes, keys)

**Step 4: Configure Potions**

Find `Config.BeltColumn` and set up your belt:
```javascript
Config.BeltColumn[0] = "hp";  // Column 1: Healing potions
Config.BeltColumn[1] = "mp";  // Column 2: Mana potions
Config.BeltColumn[2] = "rv";  // Column 3: Rejuvenation potions
Config.BeltColumn[3] = "rv";  // Column 4: Rejuvenation potions
```

**Step 5: Configure Pickit (Item Pickup)**

Find the "Pickit config" section:
```javascript
// Pickit config. Default folder is kolbot/pickit.
Config.PickitFiles.push("redix.nip"); // Recommended for PD2
Config.PickRange = 40; // Pick radius
```

Make sure `redix.nip` exists in `\d2bs\kolbot\pickit\` directory.

**Step 6: Enable Scripts**

Find the script section at the top of your config file:
```javascript
Scripts.Countess = true;  // Enable Countess runs
Scripts.Andariel = true;  // Enable Andariel runs
Scripts.Mephisto = true;  // Enable Mephisto runs
// etc...
```

Set `true` for scripts you want to run, `false` for ones you don't.

### 7. Start Botting

1. Save your config file
2. Start the bot from PD2Bot Manager
3. Watch the console for errors
4. If errors occur, check the [Troubleshooting](#troubleshooting) section below

---

## Configuration Guide

### Game Server Configuration

You have **2 options** to set which game server to use:

**Option 1: Profile-Based (Recommended)**
- In PD2Bot Manager, edit your profile
- In the **Info** field, enter the game server (e.g., `gs 1`)
- **DO NOT use quotes**

**Option 2: Global Default**
- Edit `\d2bs\kolbot\libs\OOG.js`
- Find line 6: `var gameserver = "";`
- Set it to: `var gameserver = "gs 1";` (use quotes here)
- This applies to all profiles unless overridden in Option 1

### Skill ID Reference

Find skill IDs here: [skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)

**Common Skill IDs:**
- 37 = Frozen Orb (Sorceress)
- 59 = Blizzard (Sorceress)
- 54 = Lightning (Sorceress)
- 112 = Blessed Hammer (Paladin)
- 129 = Whirlwind (Barbarian)

### Pickit Configuration

Pickit files (`.nip` extension) control which items the bot picks up.

**Location:** `\d2bs\kolbot\pickit\`

**Recommended:** `redix.nip` - Good balance of useful items

**NIP File Guide:** [Original Kolbot NIP Guide](https://github.com/blizzhackers/pickits/blob/master/NipGuide.md)

**To add a pickit file:**
```javascript
Config.PickitFiles.push("redix.nip");
Config.PickitFiles.push("custom.nip"); // Add multiple if needed
```

### Script Configuration

Each script has its own configuration section. Common examples:

**Mephisto Script:**
```javascript
Scripts.Mephisto = true;
Config.Mephisto.MoatTrick = false; // Use moat trick
Config.Mephisto.KillCouncil = true; // Kill council members
Config.Mephisto.TakeRedPortal = true; // Take red portal to Durance
```

**Baal Script:**
```javascript
Scripts.Baal = true;
Config.Baal.KillBaal = true; // Kill Baal (false = leave after wave 5)
Config.Baal.DollQuit = false; // Quit if Undead Soul Killers found
Config.Baal.SoulQuit = false; // Quit if Burning Souls found
```

See `_BaseConfigFile.js` for all available script configurations.

---

## Frequently Asked Questions

### How do I change which GS server to make game in?

See [Game Server Configuration](#game-server-configuration) above.

### What's the skill ID for [skill name]?

Check the skill ID list: [skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)

### How do I make my bot pick up a specific item?

1. Read the [NIP File Guide](https://github.com/blizzhackers/pickits/blob/master/NipGuide.md)
2. Edit or create a `.nip` file in `\d2bs\kolbot\pickit\`
3. Add your item filter using NIP syntax
4. Add the file to your config: `Config.PickitFiles.push("yourfile.nip");`

### How do I configure multiple characters?

Each character needs its own:
- Profile in PD2Bot Manager
- Character config file (auto-generated on first run)

You can copy settings between config files, but each character should have its own file.

### Can I run multiple bots at once?

Yes! Create multiple profiles in PD2Bot Manager and start them separately. Each runs in its own game window.

### How do I update the scripts?

1. Download the latest `kolbot` folder from this repository
2. Backup your current `kolbot` folder
3. Replace the `kolbot` folder in your PD2BS installation
4. Your character configs are preserved (they're in the `kolbot` folder)

---

## Troubleshooting

### D2BS Keeps Crashing

Try these solutions in order:

1. **Check PD2BS Version**
   - Open PD2Bot Manager → Click `About` → Check for updates
   - Download the latest version if outdated

2. **Set Administrator Rights**
   - Right-click `D2Bot.exe` → Properties → Compatibility
   - Check "Run this program as an administrator"
   - Repeat for `game.exe` in your Project D2 folder

3. **Set Compatibility Mode**
   - Right-click `D2Bot.exe` → Properties → Compatibility
   - Check "Run this program in compatibility mode for:"
   - Select "Windows 7"
   - Repeat for `game.exe`

4. **Antivirus Exclusions**
   - Add to exclusions: `D2Bot.exe`, `D2M.dll`, `D2BS.dll`
   - Add your entire PD2BS folder to exclusions

5. **Check Game Path**
   - Verify profile's Game Path points to correct `Game.exe`
   - Should be: `[YourProjectD2Folder]\Game.exe`

6. **Kill Ghost Processes**
   - Open Task Manager (Ctrl+Shift+Esc)
   - End any `game.exe` or `Diablo II` processes
   - Try starting bot again

7. **Fresh Installation**
   - Download a fresh copy of PD2BS
   - Reinstall kolbot scripts
   - Create new profile

8. **Restart Computer**
   - Sometimes a simple restart fixes issues

### Common Config Errors

**Error: "Failed to load character config"**
- **Cause:** Config file has syntax errors
- **Fix:** Check for missing semicolons, brackets, or typos
- **Tip:** Use Notepad++ to see line numbers and syntax highlighting

**Error: Attack skills not configured**
- **Cause:** `Config.AttackSkill[1]` or `Config.AttackSkill[3]` not set
- **Fix:** Set both to valid skill IDs (see [Skill ID Reference](#skill-id-reference))
- **Example:** `Config.AttackSkill[1] = 37; Config.AttackSkill[3] = 37;`

**Error: Scripts.UserAddon must be false**
- **Cause:** `Scripts.UserAddon` is set to `true`
- **Fix:** Set `Scripts.UserAddon = false;` in your config

**Bot doesn't pick up items**
- **Cause:** No pickit files configured or pickit files missing
- **Fix:** 
  1. Check `Config.PickitFiles` has entries
  2. Verify `.nip` files exist in `\d2bs\kolbot\pickit\`
  3. Check `Config.PickRange` is set (default: 40)

**Bot doesn't use potions**
- **Cause:** Belt not configured or potion thresholds too high
- **Fix:**
  1. Configure `Config.BeltColumn[]` (see [Step 4](#step-4-configure-potions))
  2. Check `Config.UseHP`, `Config.UseMP` thresholds
  3. Ensure `Config.MinColumn[]` is set for potion buying

**Bot keeps going to town**
- **Cause:** Town check thresholds too low or out of potions
- **Fix:**
  1. Adjust `Config.TownHP` and `Config.TownMP` (set to 0 to disable)
  2. Check `Config.TownCheck` setting
  3. Ensure potion buffers are configured: `Config.HPBuffer`, `Config.MPBuffer`

### Getting Help

1. **Check the guides:**
   - [D2BS Manager Setup](https://github.com/blizzhackers/documentation/blob/master/d2bot/ManagerSetup.md)
   - [Kolbot Character Config](https://github.com/blizzhackers/documentation/blob/master/kolbot/CharacterConfig.md)
   - [NIP File Guide](https://github.com/blizzhackers/pickits/blob/master/NipGuide.md)

2. **Discord Community:**
   - Join: [https://discord.gg/jwkm47kX](https://discord.gg/jwkm47kX)
   - Check `#script-fixes` channel for updates
   - Ask questions in appropriate channels

3. **GitHub Issues:**
   - Search existing issues: [https://github.com/Borega/pd2bs-scripts/issues](https://github.com/Borega/pd2bs-scripts/issues)
   - Create new issue with:
     - Error message (exact text)
     - Steps to reproduce
     - Your config file (remove sensitive info)
     - PD2BS version

---

## Contributing

We welcome contributions! Here's how to help:

1. **Report Issues:**
   - Use GitHub Issues to report bugs
   - Include error messages, steps to reproduce, and relevant config

2. **Submit Pull Requests:**
   - Fork the repository
   - Make your changes
   - Test thoroughly
   - Submit a pull request with description

3. **Improve Documentation:**
   - Fix typos or unclear instructions
   - Add examples or screenshots
   - Improve troubleshooting guides

**For changes, please submit issues and pull requests.**

---

## Additional Resources

- **Original Kolbot Documentation:** [https://github.com/blizzhackers/documentation](https://github.com/blizzhackers/documentation)
- **PD2BS Discord:** [https://discord.gg/jwkm47kX](https://discord.gg/jwkm47kX)
- **Skill IDs:** [skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)
- **Area IDs:** [areas.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/areas.txt)

---

## Guide Contributors

- EZ BER RUNES FOR SALE
- yayza_

**Thank you to all contributors who help improve this project!**

---

## License

Use at your own risk. This is a community-maintained project for educational purposes.

---

**Last Updated:** 2024  
**Repository:** [https://github.com/Borega/pd2bs-scripts](https://github.com/Borega/pd2bs-scripts)
