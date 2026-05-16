# Tower Defense

A single-file HTML5 / Canvas tower defense game. Drop it in any modern browser and play.

## Play

Open `index.html` in a browser. No build step, no server, no dependencies.

## Status

In active balance tuning. Levels 1–7 playable; ~20 levels planned. Combat is calibrated around the rule **"one tower kills one matched enemy on a single pass"** — so Arrow ↔ Grunt, Rapid ↔ Scout, Cannon ↔ Tank. Splash, range, and fire rate are treated as upgrade choices, not free power.

## Towers

- **Arrow** — single-target ranged, the workhorse.
- **Rapid** — high fire rate, anti-scout role.
- **Cannon** — splash, anti-tank.

Towers upgrade to T2 as later levels unlock the path. Damaged towers heal 25% of damage taken between waves.

## Enemies

- **Grunt** — basic infantry, balanced for Arrow.
- **Scout** — fast and fragile, baits Arrow's slow fire rate; Rapid handles it.
- **Tank** — heavy and slow, requires splash or focus.
- **Sapper** — mobile ranged bomber; walks the path lobbing explosives at nearby towers.
- **Boss** — debuts at L6; bigger, tougher, telegraphed.

## Design Notes

- Levels 3–19 are designed to feel close — narrow win/loss margins, not steamrolls.
- Level 20 must feel possible, not impossible — boss-level pressure, no fake gates.
- Telemetry runs in the background to support balance work.

## License

Personal project. No license declared yet — ask before reusing.
