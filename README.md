# Virgin Islands, U.S. — OpenStreetMap places and cities

The named places and the cities of **Virgin Islands, U.S.** (VI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,319 places in 1 part(s) of this repository
- 391 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **10 towns** and 380 smaller settlements, 391 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Charlotte Amalie | city | 18.3415 | -64.9335 |
| Anna's Retreat | town | 18.3375 | -64.8885 |
| Charlotte Amalie West | town | 18.3379 | -64.9590 |
| Christiansted | town | 17.7440 | -64.7080 |
| Coral Bay | town | 18.3425 | -64.7160 |
| Cruz Bay | town | 18.3308 | -64.7945 |
| Estate Thomas | town | 18.3391 | -64.9145 |
| Frederiksted | town | 17.7119 | -64.8813 |
| Lindbergh Bay | town | 18.3405 | -64.9682 |
| Red Hook | town | 18.3261 | -64.8518 |
| Smith Bay | town | 18.3420 | -64.8648 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
