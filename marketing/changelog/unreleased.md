## Unreleased

### Fixed

- **The top-left corner of the screen no longer piles up.** The Warband party frames, the RPG Stats level and
  experience display and Runeborn's health, focus and stamina bars were all drawn in the same corner, on top of each
  other. They now sit side by side:
  - **Warband party frames** (Fellowship): top left, where they were.
  - **Level and experience** (RPG Stats): to the right of the party frames, a little lower than before, so a
    boss bar at the top of the screen doesn't cover it.
  - **Health, focus and stamina** (Runeborn): straight under the level display, lined up with it.
- **The Memory ability strip** (Roguelite Dungeons) no longer sits just above the hotbar, where it covered the
  name of the item you switch to and action-bar messages. It's now at the bottom right, above the rune counter and
  the difficulty meter.

Laid out for GUI scale 2 and 3 on a 1920x1080 screen; the hotbar, chat and status effect icons stay clear. If you
had moved any of these yourself, this update puts them back in the new places: `config/ras/display/overlay.json`,
`config/runeborn-client.json` (`hudOffsetX`, `hudOffsetY`) and `config/tbos-client.json` (`abilityHud`).
