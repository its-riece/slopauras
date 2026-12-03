# 0.9.0

## Added

- Added role to load settings (tank/healer/dmg)
- Importing full configs gives you a brief diff compared to your current config

## Changed

- Import/export strings are compressed now. Old strings will import fine, new strings should be more performant when pasting.
- Imports now skip identical groups when updating
- Nameplate anchoring behavior tweaked slightly to play nicer with other addons

## Fixed

- Stack text always draws over CD text
- Improved perf in large raids