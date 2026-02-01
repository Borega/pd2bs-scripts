# Configuration Template Guide

This guide provides a template and examples for common character configurations. Use this as a starting point when setting up a new character.

## Quick Configuration Checklist

When setting up a new character, configure these in order:

- [ ] Set `Scripts.UserAddon = false;`
- [ ] Configure `Config.AttackSkill[1]` and `Config.AttackSkill[3]`
- [ ] Set up `Config.Inventory[]` lock pattern
- [ ] Configure `Config.BeltColumn[]` for potions
- [ ] Add pickit files to `Config.PickitFiles[]`
- [ ] Enable desired scripts (set `Scripts.* = true`)

---

## Attack Configuration Examples

### Sorceress - Frozen Orb Build

```javascript
// Primary skill to bosses
Config.AttackSkill[1] = 37; // Frozen Orb

// Primary skill to others
Config.AttackSkill[3] = 37; // Frozen Orb

// Secondary skill if immune to primary
Config.AttackSkill[5] = 54; // Lightning (for cold immunes)

// Low mana fallback
Config.LowManaSkill[0] = 59; // Blizzard (if out of mana)
```

### Sorceress - Blizzard Build

```javascript
Config.AttackSkill[1] = 59; // Blizzard (bosses)
Config.AttackSkill[3] = 59; // Blizzard (others)
Config.AttackSkill[5] = 54; // Lightning (immunes)
Config.LowManaSkill[0] = 37; // Frozen Orb (low mana)
```

### Paladin - Blessed Hammer

```javascript
Config.AttackSkill[1] = 112; // Blessed Hammer (bosses)
Config.AttackSkill[3] = 112; // Blessed Hammer (others)
Config.AttackSkill[5] = 113; // Charge (immunes)
```

### Barbarian - Whirlwind

```javascript
Config.AttackSkill[1] = 129; // Whirlwind (bosses)
Config.AttackSkill[3] = 129; // Whirlwind (others)
Config.AttackSkill[5] = 130; // Berserk (immunes)
```

**Find more skill IDs:** [skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)

---

## Inventory Configuration Examples

### Standard 4-Row Setup (Recommended)

Allows 4 rows for items, locks bottom 4 rows for charms/tomes:

```javascript
Config.Inventory[0] = [1,1,1,1,1,1,1,1,1,0]; // Row 1: 9 usable, 1 locked (right column)
Config.Inventory[1] = [1,1,1,1,1,1,1,1,1,0]; // Row 2: 9 usable, 1 locked
Config.Inventory[2] = [1,1,1,1,1,1,1,1,1,0]; // Row 3: 9 usable, 1 locked
Config.Inventory[3] = [1,1,1,1,1,1,1,1,1,0]; // Row 4: 9 usable, 1 locked
Config.Inventory[4] = [0,0,0,0,0,0,0,0,0,0]; // Row 5: All locked (charms)
Config.Inventory[5] = [0,0,0,0,0,0,0,0,0,0]; // Row 6: All locked (charms)
Config.Inventory[6] = [0,0,0,0,0,0,0,0,0,0]; // Row 7: All locked (charms)
Config.Inventory[7] = [0,0,0,0,0,0,0,0,0,0]; // Row 8: All locked (charms)
```

**What this means:**
- **Rows 1-4:** Bot can use 9 slots per row (left 9 columns)
- **Right column (all rows):** Locked for ID/TP tomes, keys
- **Rows 5-8:** Completely locked for skiller charms

### Maximum Space Setup

Use all inventory space (not recommended - no room for charms):

```javascript
Config.Inventory[0] = [1,1,1,1,1,1,1,1,1,1]; // All usable
Config.Inventory[1] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[2] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[3] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[4] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[5] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[6] = [1,1,1,1,1,1,1,1,1,1];
Config.Inventory[7] = [1,1,1,1,1,1,1,1,1,1];
```

### Conservative Setup (More Locked Space)

More space for charms, less for items:

```javascript
Config.Inventory[0] = [1,1,1,1,1,1,1,1,0,0]; // 7 usable, 3 locked
Config.Inventory[1] = [1,1,1,1,1,1,1,1,0,0]; // 7 usable, 3 locked
Config.Inventory[2] = [1,1,1,1,1,1,1,1,0,0]; // 7 usable, 3 locked
Config.Inventory[3] = [1,1,1,1,1,1,1,1,0,0]; // 7 usable, 3 locked
Config.Inventory[4] = [0,0,0,0,0,0,0,0,0,0]; // All locked
Config.Inventory[5] = [0,0,0,0,0,0,0,0,0,0]; // All locked
Config.Inventory[6] = [0,0,0,0,0,0,0,0,0,0]; // All locked
Config.Inventory[7] = [0,0,0,0,0,0,0,0,0,0]; // All locked
```

---

## Potion Configuration Examples

### Standard Belt Setup

```javascript
// Belt columns (left to right)
Config.BeltColumn[0] = "hp";  // Column 1: Healing potions
Config.BeltColumn[1] = "mp";  // Column 2: Mana potions
Config.BeltColumn[2] = "rv";  // Column 3: Rejuvenation potions
Config.BeltColumn[3] = "rv";  // Column 4: Rejuvenation potions

// Minimum potions to keep (triggers vendor visit if below)
Config.MinColumn[0] = 3; // Keep at least 3 healing potions
Config.MinColumn[1] = 3; // Keep at least 3 mana potions
Config.MinColumn[2] = 0; // Rejuvs can't be bought (set to 0)
Config.MinColumn[3] = 0; // Rejuvs can't be bought (set to 0)
```

### High Mana Usage (Sorceress)

```javascript
Config.BeltColumn[0] = "hp";
Config.BeltColumn[1] = "mp";  // More mana potions
Config.BeltColumn[2] = "mp";  // Extra mana column
Config.BeltColumn[3] = "rv";

Config.MinColumn[0] = 2;
Config.MinColumn[1] = 4; // Higher threshold for mana
Config.MinColumn[2] = 4; // Higher threshold for mana
Config.MinColumn[3] = 0;

// Keep extra mana potions in inventory
Config.MPBuffer = 4; // Keep 4 mana potions in inventory
```

### Melee Character (Less Mana)

```javascript
Config.BeltColumn[0] = "hp";
Config.BeltColumn[1] = "hp";  // More healing potions
Config.BeltColumn[2] = "mp";
Config.BeltColumn[3] = "rv";

Config.MinColumn[0] = 4;
Config.MinColumn[1] = 4;
Config.MinColumn[2] = 2;
Config.MinColumn[3] = 0;
```

### Potion Usage Thresholds

```javascript
// When to use potions (percentage of life/mana)
Config.UseHP = 75;        // Use healing potion if life < 75%
Config.UseRejuvHP = 40;   // Use rejuv if life < 40%
Config.UseMP = 30;        // Use mana potion if mana < 30%
Config.UseRejuvMP = 0;    // Use rejuv for mana (0 = disabled)

// Keep potions in inventory as backup
Config.HPBuffer = 0;      // Keep 0 healing potions in inventory
Config.MPBuffer = 0;       // Keep 0 mana potions in inventory
Config.RejuvBuffer = 0;   // Keep 0 rejuvs in inventory
```

---

## Pickit Configuration Examples

### Basic Setup (Redix NIP)

```javascript
// Pickit config. Default folder is kolbot/pickit.
Config.PickitFiles.push("redix.nip");
Config.PickRange = 40; // Pick radius
```

### Multiple Pickit Files

```javascript
Config.PickitFiles.push("redix.nip");      // Base item filter
Config.PickitFiles.push("custom.nip");     // Your custom items
Config.PickitFiles.push("runes.nip");      // Rune-specific filter
Config.PickRange = 40;
```

### Fast Pick (Pick Items During Combat)

```javascript
Config.PickitFiles.push("redix.nip");
Config.PickRange = 40;
Config.FastPick = true; // Pick items between attacks (may affect performance)
```

---

## Script Configuration Examples

### MF Sorceress (Mephisto + Andariel)

```javascript
// Disable UserAddon
Scripts.UserAddon = false;

// Act 1
Scripts.Andariel = true;

// Act 3
Scripts.Mephisto = true;
Config.Mephisto.MoatTrick = true;      // Use moat trick
Config.Mephisto.KillCouncil = false;   // Skip council
Config.Mephisto.TakeRedPortal = true;  // Take red portal
```

### Baal Runner

```javascript
Scripts.UserAddon = false;

// Act 5
Scripts.Baal = true;
Config.Baal.KillBaal = true;           // Kill Baal
Config.Baal.DollQuit = false;          // Don't quit on dolls
Config.Baal.SoulQuit = false;           // Don't quit on souls
Config.Baal.HotTPMessage = "Hot TP!";  // Message for hot TP
Config.Baal.SafeTPMessage = "Safe TP!"; // Message for safe TP
```

### Key Hunter

```javascript
Scripts.UserAddon = false;
Scripts.GetKeys = true; // Hunt for T/H/D keys
```

### Countess + Summoner + Nihlathak (Key Farming)

```javascript
Scripts.UserAddon = false;

// Act 1
Scripts.Countess = true;
Config.Countess.KillGhosts = false;

// Act 2
Scripts.Summoner = true;

// Act 5
Scripts.Nihlathak = true;
Config.Nihlathak.ViperQuit = true; // Quit if Tomb Vipers found
```

### Full Act Run (All Bosses)

```javascript
Scripts.UserAddon = false;

// Act 1
Scripts.Countess = true;
Scripts.Andariel = true;

// Act 2
Scripts.Summoner = true;
Scripts.Duriel = true;

// Act 3
Scripts.Mephisto = true;

// Act 4
Scripts.Diablo = true;
Config.Diablo.Entrance = true;

// Act 5
Scripts.Baal = true;
```

---

## Common Build Templates

### Sorceress - Cold/Fire Hybrid

```javascript
// Attack Skills
Config.AttackSkill[1] = 37; // Frozen Orb (bosses)
Config.AttackSkill[3] = 37; // Frozen Orb (others)
Config.AttackSkill[5] = 59; // Blizzard (cold immunes)

// Potions
Config.BeltColumn[0] = "hp";
Config.BeltColumn[1] = "mp";
Config.BeltColumn[2] = "mp"; // Extra mana for teleporting
Config.BeltColumn[3] = "rv";
Config.MPBuffer = 4; // Keep mana potions

// Scripts
Scripts.UserAddon = false;
Scripts.Mephisto = true;
Scripts.Andariel = true;
Scripts.Countess = true;
```

### Paladin - Hammerdin

```javascript
// Attack Skills
Config.AttackSkill[1] = 112; // Blessed Hammer
Config.AttackSkill[3] = 112; // Blessed Hammer
Config.AttackSkill[5] = 113; // Charge (for immunes)

// Potions
Config.BeltColumn[0] = "hp";
Config.BeltColumn[1] = "mp";
Config.BeltColumn[2] = "rv";
Config.BeltColumn[3] = "rv";

// Scripts
Scripts.UserAddon = false;
Scripts.Baal = true;
Scripts.Diablo = true;
```

---

## Advanced Configuration Tips

### Town Check Settings

Prevent unnecessary town visits:

```javascript
Config.TownCheck = false;  // Don't go to town if out of potions
Config.TownHP = 0;        // Don't go to town based on HP (0 = disabled)
Config.TownMP = 0;        // Don't go to town based on MP (0 = disabled)
```

### Chicken Settings (Exit Game)

Safety settings to prevent death:

```javascript
Config.LifeChicken = 30;  // Exit if life <= 30%
Config.ManaChicken = 0;   // Exit if mana <= 0% (disabled)
Config.MercChicken = 0;   // Exit if merc life <= 0% (disabled)
```

### Game Time Settings

```javascript
Config.MinGameTime = 60;  // Stay in game at least 60 seconds
Config.MaxGameTime = 0;   // No maximum (0 = disabled)
```

### Stash Gold Settings

```javascript
Config.StashGold = 100000; // Stash gold when you have 100k+
Config.LowGold = 0;        // Minimum gold threshold
```

---

## Configuration File Location

Your character config files are located at:
```
\d2bs\kolbot\libs\config\[Class].[CharacterName].js
```

Examples:
- `Sorceress.MySorc.js`
- `Paladin.MyPally.js`
- `Barbarian.MyBarb.js`

---

## Need Help?

- **Full Configuration Reference:** See `_BaseConfigFile.js` in `libs/config/`
- **Skill IDs:** [skills.txt](https://github.com/Borega/pd2bs-scripts/blob/main/kolbot/sdk/skills.txt)
- **NIP Guide:** [NIP File Guide](https://github.com/blizzhackers/pickits/blob/master/NipGuide.md)
- **Discord:** [PD2BS Discord](https://discord.gg/jwkm47kX)

---

**Last Updated:** 2024
