# Roadmap
- [x] Analyse the reference video
- [x] Design doc
- [x] Build core game in Roblox (movement, turrets, waves, bosses) — playtested 2026-12-11
- [x] Hangar, menus, save — playtested 2026-12-11
- [x] Turn on Allow Mesh / Image APIs + Studio API access (Game Settings → Security)
- [ ] Audio and polish
- [ ] Playtest and balance
- [ ] Store name / icon / screenshots
- [ ] Ideas: more turrets, daily challenge, achievements

## Playtest log
### 2026-12-11
- Title, hangar, gameplay, saving (DataStore) all work in Studio.
- Headless run of all 16 turrets + every boss: no errors; wave 20 reaches the victory screen.
- Fixes: lowered boss HP (Hive Core 450→300, Void Warden 550→320, ×10×hpMul); moved the EQUIPPED tag under the icon.
- Saved to Roblox as place version 8 (not published).
- Not checked yet: real balance across 20 waves by hand, phone touch controls, sound.

### 2026-12-11 (later)
- Tried a 3D simulator mode, then removed it: the game stays 2D.
- Full screen: the playfield fills the screen on PC (wide field, everything ~30% bigger) and stays portrait on phones. HUD pinned to the corners; menus centred.
- Enemies push apart instead of stacking into one blob (bosses are never pushed).
- Bosses are 3× bigger, spawn above the planet and home in on it like regular enemies (Warship, Hive Core, Void Warden chase; Twin Sentinels circle the planet).
- Fixed a startup crash when the screen size wasn't known yet.
- Not checked yet: a real phone or Studio device emulator, balance with the bigger bosses by hand.
- Hangar drag and drop: list → slot, slot → slot (swap), slot → off the planet removes it. Tested with the mouse in Studio; touch not tested on a phone.
