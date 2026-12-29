# The houses of the cities of Spanish-speaking America, quarter by quarter

The files of [pueblos-america](https://github.com/Ces107/pueblos-america) show only the middle of a large town. Here is the rest: one small file for each quarter.

The files are in the branch `site`, which is always one commit. The tools and the middle of every quarter (`quarters/<cc>.tsv`) are in `pueblos-america`.

- `pack/<cc>/<town>.json`: the quarters of a city. `q`: number, name, other names inside it, latitude, longitude, houses.
- `pack/<cc>/<town>-calles.json`: its streets, and the numbers of the quarters where each one is.
- `pack/<cc>/<town>-<number>.bin`: a quarter. The shape of the file is told at the top of `tools/pack.py`.

Quarters are round pieces of a city around places with a name. They are not the official limits of anything.

## Licence and credit
The files in `pack/` are a database under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (text in `LICENSE`). Anybody may use them, also to earn money, with the credit below, and a database made from them must be offered under the same licence.

**© OpenStreetMap contributors, Microsoft, Google Open Buildings, Esri Community Maps contributors, TomTom · Overture Maps Foundation · ODbL** (release 2026-12-16.0). Google Open Buildings and Esri Community Maps: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Names of churches, schools and squares: OpenStreetMap, and from Overture's places Meta and Microsoft (CDLA Permissive 2.0), AllThePlaces (CC0) and Foursquare ([Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0); Copyright 2024 Foursquare Labs, Inc. All rights reserved.). Names of towns: [GeoNames](https://www.geonames.org/), CC BY 4.0.

What was changed: pieces of roof that are one house were joined, bits under 20 m² that stand alone were left out, outlines were simplified to 25 cm, and each city was cut into round pieces.

## What to expect
The outlines come from aerial pictures, many of them found by a machine. Some houses are missing, some are not houses, and nobody has checked them one by one.
