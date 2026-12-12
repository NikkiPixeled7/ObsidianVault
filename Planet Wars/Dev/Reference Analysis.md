# Planet Defense: Turret Shooter — design doc

## 1. Reference analysis (from the gameplay video)

**Core loop.** Hangar → Play → survive a wave (70 kills) → boss → next wave. Gold earned from kills
is spent in the hangar on turret levels, planet level (max HP) and moon level. Repeat until wave 20,
then a final boss, a VICTORY screen, and new modes unlock.

**Controls.** Relative drag anywhere on screen moves the planet. The planet spins clockwise on its own;
weapons fire automatically, so the skill is positioning + timing the sweep.

**Screen/HUD (portrait 9:16).** Gold top-left, "Wave N" + "kills/70" under it, big SCORE centred with
a red HP bar and "HP: x/y" beneath, pause button top-right. A wave-progress bar at the bottom: purple
fill, a marker for the current wave, a boss icon at the right end.

**Hangar.** Large planet in the upper half with its turrets drawn around it, "Lv / PLANET / HP" label on
the planet and "Lv / MOON / ATK" beside it. Scrolling UPGRADE list: icon, "Lv. N Name", EQUIPPED tag,
green upgrade-cost button. Bottom bar: Home / Play / Shop. A combination turret needs three others
("YOU NEED: A + B + C").

**Enemies.** Small orange/yellow rocket darts swarm in from every edge and home on the planet. Grey
spiked mine-like drones cluster around the player. Warning-triangle columns flash down a screen edge,
then a lane of ships streaks through. Mid bosses: big pixel warships entering top-centre. Final boss:
a huge creature behind a rotating ring of spikes, with a "WARNING !!" banner first.

**Weapons seen.** Long white/cyan beam lasers that sweep with the rotation, blue crescent waves,
a flamethrower chain of fire, large white blast circles (explosion / EMP), concentric purple gravity
rings that hold enemies, mines, an orbiting grey moon.

**Art.** Pixel art on pure black; very dim grey pixel planets/galaxies in the background; saturated
small sprites (orange, yellow, red, cyan, purple); chunky pixel font; red/yellow/grey UI panels.

**Why it's fun.** Screen fills with effects as the build grows; constant visible power growth;
you dodge with your body but your weapons sweep for you; a short, readable wave/boss rhythm.

## 2. Our version (original content, same genre)

* Name: **Planet Defense: Turret Shooter**. Original sprites, bosses, turret names, font and audio.
* Portrait 360×640 logical screen, scaled to fit any phone/desktop, touch + mouse + keyboard.
* 20 campaign waves × 70 kills + boss; wave 20 final boss **Hive Core** (crystal core inside a rotating
  ring of shield blades). Victory unlocks **Endless mode** (scaling waves, 3 rotating final bosses:
  Hive Core, Twin Sentinels, Void Warden) and **duplicate turrets** in both modes.
* Enemies: Dart (chaser), Orbiter (wave 2+, sweeps on fixed arcs), Splitter (wave 5+), Brute (wave 8+),
  Lane Strike event (wave 6+, warning triangles then a fast column). Three mid-boss looks.
* 15 turrets + 1 fusion turret (**Omega Lance**: needs Rail Beam + Nova + Gravity Well).
* Planet: 100 HP, +10 HP per level. Moon: 5,000 gold unlock, orbit contact damage, levels raise ATK.
* 8 slots around the planet; tap a slot then a turret to mount it. Normal mode: one copy each until
  the campaign is beaten.
* Death: gold earned is kept; you restart the wave you died on (checkpoint) or from wave 1.
* Improvements: wave checkpoints, a damage number toggle, haptics, saved progress, screen shake, a
  short invulnerability blink after a hit, offscreen boss arrow.
