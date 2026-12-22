# Gambia — OpenStreetMap places and cities

The named places and the cities of **Gambia** (GM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 4,756 places in 1 part(s) of this repository
- 1,488 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 90 transport stops and 2 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **36 towns** and 1,451 smaller settlements, 1,488 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Serrekunda | city | 13.4388 | -16.6748 |
| Abuko | town | 13.4038 | -16.6606 |
| Badja Kunda | town | 13.4714 | -14.0509 |
| Banjul | town | 13.4553 | -16.5756 |
| Banjulinding | town | 13.3765 | -16.6531 |
| Bansang | town | 13.4358 | -14.6588 |
| Barra | town | 13.4856 | -16.5434 |
| Barra | town | 13.4862 | -16.5430 |
| Basse Santa Su | town | 13.3100 | -14.2150 |
| Brikama | town | 13.2744 | -16.6454 |
| Brikama Ba | town | 13.5376 | -14.9275 |
| Busumbala | town | 13.3334 | -16.6667 |
| Djalabango | town | 13.2842 | -16.6862 |
| Farafenni | town | 13.5721 | -15.5980 |
| Fass | town | 13.5641 | -16.4261 |
| Fatoto | town | 13.3993 | -13.8910 |
| Garowol | town | 13.4126 | -13.9394 |
| Garowol | town | 13.4140 | -13.9399 |
| Gunjur | town | 13.1760 | -16.7599 |
| Janjanbureh | town | 13.5391 | -14.7612 |
| Kanifing | town | 13.4538 | -16.6748 |
| Karang Poste | town | 13.6063 | -16.4235 |
| Kartong | town | 13.0913 | -16.7597 |
| Kudang | town | 13.6621 | -15.0602 |
| Kuntaur | town | 13.6706 | -14.8895 |
| Lamin | town | 13.3873 | -16.6439 |
| Mandina Ba | town | 13.2804 | -16.5899 |
| Medina Sabakh | town | 13.6002 | -15.5804 |
| Ndungu Kebbe | town | 13.5392 | -16.3179 |
| Nyamanari | town | 13.3324 | -13.8702 |
| Old Yundum | town | 13.3676 | -16.6842 |
| Soma | town | 13.4427 | -15.5352 |
| Soma | town | 13.4446 | -15.5355 |
| Sukuta | town | 13.4148 | -16.7076 |
| Wassu | town | 13.6924 | -14.8788 |
| Wellingara | town | 13.4038 | -16.6741 |
| Yundum | town | 13.3422 | -16.6697 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
