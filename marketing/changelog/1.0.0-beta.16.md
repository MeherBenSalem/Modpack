## 1.0.0-beta.16: Every Point Counts

### Changed

- **The elytra, the soul elytra and the jetpack can be earned now.** They asked for more Agility than anyone could
  ever have. They unlock at **8**, **12** and **14** Agility points, and the lock's tooltip says exactly that.
- **The same fix for every Attack Speed and Fortitude lock.** The Pulse Rifle (10 Attack Speed points), Cursed Bow
  (20), Laser Gatling (28), the gauntlets, the Hulk Hammer and the Mech (14 to 28 Fortitude points) were locked for
  good. They now count the points you put in, with the same numbers as before.
- **Locked armour comes off whichever way you put it on.** Shift-clicking or dragging it in the inventory used to get
  around the lock. It goes back to your inventory, with a message.

### Fixed

- **Know Thy Enemy (Prologue) can be finished.** It asked you to look through the Hunter's Lens that it gives you as
  its reward. It's now a box to tick once you can read a monster's crest.
- **The top-left corner of the screen no longer piles up.** The Warband party frames, the level display and the
  health, focus and stamina bars sit side by side instead of on top of each other.
- **The Memory ability strip** no longer covers the item name above the hotbar. It's at the bottom right.
- **You can walk into the Gravebound Catacombs.** A stairwell now leads down from the surface, in newly explored land.
- **Rekindling, Black Ice and Glacier's Weight** in the skill tree gave far too much. They now match their neighbours.
- **The Ossukage blade** no longer breaks. **The Boss Hunts Journal** is readable again.
- **Cursed Keep mobs** despawn like other monsters, in keeps that generate from now on.
- **High-level players no longer slow the server down** when they mine fast.

### New

- **Your RPG level shows** under your name and in the Tab list in multiplayer.
- **Health as numbers** on the RPG Stats display, with absorption in gold after it.
- **Sellsword equipment.** Open the roster (**U**), pick a sellsword and click **Equipment** to hand over armour and weapons. Sellswords also walk, stand and fight with new animations.
- **Sellsword slot keys** summon or stow one ally each, and the party frames can be hidden or moved to another corner. Pick the keys in Controls, under Remnants | Fellowship.
- **The map remembers the world, not the address,** so guests keep their map and markers when a friend's address changes. Markers can be shared in chat.
- **Name your Ember Shrines,** and see the ones you've kindled on the map.
- **Minimap up to 512 pixels,** an icon size for each marker group, and a switch for the world map's coordinates.
- **OmniVault:** pick between recipes that share ingredients, add filter slots to a Storage Bus with the Filter Upgrade, and wear a backpack in a Curios slot.
- **Shift-clicking a Crafting Terminal's result** makes one stack instead of using up the whole vault. `shiftClickCraftsOneStack` in `config/omnivault-common.toml` brings the old way back.
- **Loot bags light up** with the same beams as the rest of your loot, and the Fortune Talisman can be worn in the charm slot.

### Updated

NeoForge goes from 21.1.265 to **21.1.268**. The CurseForge app and the server pack's start script install it for you.

| Mod | From | To |
|---|---|---|
| Core RPG - Quests Engine | 1.0.1 | 1.1.0 |
| Core Utilities | 2.0.3 | 2.0.4 |
| Mob LootBags | 2.0.3 | 2.1.0 |
| Much More Dungeons | 2.0.1 | 2.0.2 |
| OmniVault | 2.0.4 | 2.2.0 |
| Remnants: Advanced Minimap & Waypoints | 2.1.0 | 2.4.0 |
| Remnants: Fellowship | 2.0.2 | 2.2.0 |
| Remnants: Roguelite Dungeons | 1.0.2 | 1.1.0 |
| Remnants: RPG Mobs | 3.2.1 | 3.4.0 |
| Remnants: RPG Stats, Skills & Progression | 5.1.3 | 5.3.0 |
| Remnants: Skills and Powers | 2.0.2 | 2.1.0 |
| Remnants: The Eclipsed Realm | 3.1.2 | 3.2.0 |
| Runeborn | 3.0.2 | 3.4.0 |
| Sprout & Soil | 1.0.0 | 1.0.2 |
| The Gingerbread House | 2.0.0 | 2.0.3 |
| The Witch Hut | 2.0.1 | 2.0.2 |

### Updating an existing world

Worlds from beta 15 load unchanged, and quest progress, points and skills are kept. The update puts the pack's own
settings back for the HUD: if you had moved the level display, Runeborn's bars or the ability strip, move them again in
`config/ras/display/overlay.json`, `config/runeborn-client.json` and `config/tbos-client.json`.

Servers: use the new server pack, and have every player update with you.
