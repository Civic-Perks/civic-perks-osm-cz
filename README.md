# Czech Republic — OpenStreetMap places and cities

The named places and the cities of **Czech Republic** (CZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 224,108 places in 21 part(s) of this repository
- 58,658 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **13 cities**, **525 towns** and 58,120 smaller settlements, 58,658 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Brno | city | 49.1922 | 16.6113 |
| Hradec Králové | city | 50.2092 | 15.8328 |
| Jihlava | city | 49.3961 | 15.5903 |
| Karlovy Vary | city | 50.2306 | 12.8701 |
| Liberec | city | 50.7703 | 15.0584 |
| Olomouc | city | 49.5941 | 17.2511 |
| Ostrava | city | 49.8354 | 18.2930 |
| Pardubice | city | 50.0386 | 15.7791 |
| Plzeň | city | 49.7477 | 13.3775 |
| Praha | city | 50.0875 | 14.4213 |
| Zlín | city | 49.2268 | 17.6667 |
| Ústí nad Labem | city | 50.6603 | 14.0381 |
| České Budějovice | city | 48.9747 | 14.4743 |
| Adamov | town | 49.3009 | 16.6545 |
| Aš | town | 50.2216 | 12.1896 |
| Bakov nad Jizerou | town | 50.4801 | 14.9388 |
| Bavorov | town | 49.1215 | 14.0786 |
| Bechyně | town | 49.2954 | 14.4688 |
| Benešov | town | 49.7829 | 14.6876 |
| Benešov nad Ploučnicí | town | 50.7413 | 14.3112 |
| Benátky nad Jizerou | town | 50.2918 | 14.8260 |
| Beroun | town | 49.9640 | 14.0734 |
| Bezdružice | town | 49.9072 | 12.9711 |
| Blansko | town | 49.3636 | 16.6442 |
| Blatná | town | 49.4240 | 13.8841 |
| Blovice | town | 49.5822 | 13.5404 |
| Bohumín | town | 49.9042 | 18.3574 |
| Bojkovice | town | 49.0389 | 17.8148 |
| Bor | town | 49.7117 | 12.7752 |
| Borohrádek | town | 50.0978 | 16.0933 |
| Borovany | town | 48.8999 | 14.6420 |
| Boskovice | town | 49.4878 | 16.6602 |
| Brandýs nad Labem-Stará Boleslav | town | 50.1912 | 14.6650 |
| Brandýs nad Orlicí | town | 50.0019 | 16.2853 |
| Broumov | town | 50.5855 | 16.3323 |
| Brtnice | town | 49.3068 | 15.6767 |
| Brumov-Bylnice | town | 49.0915 | 18.0227 |
| Bruntál | town | 49.9885 | 17.4653 |
| Brušperk | town | 49.7004 | 18.2216 |
| Budišov nad Budišovkou | town | 49.7950 | 17.6289 |
| Budyně nad Ohří | town | 50.4043 | 14.1259 |
| Bučovice | town | 49.1492 | 17.0019 |
| Buštěhrad | town | 50.1558 | 14.1888 |
| Bystřice | town | 49.7321 | 14.6674 |
| Bystřice nad Pernštejnem | town | 49.5230 | 16.2611 |
| Bystřice pod Hostýnem | town | 49.3995 | 17.6738 |
| Bzenec | town | 48.9736 | 17.2668 |
| Bílina | town | 50.5486 | 13.7747 |
| Bílovec | town | 49.7568 | 18.0162 |
| Bělá nad Radbuzou | town | 49.5913 | 12.7175 |
| Bělá pod Bezdězem | town | 50.5015 | 14.8041 |
| Břeclav | town | 48.7594 | 16.8813 |
| Březnice | town | 49.5573 | 13.9509 |
| Březová | town | 50.1473 | 12.6468 |
| Březová nad Svitavou | town | 49.6448 | 16.5174 |
| Břidličná | town | 49.9117 | 17.3711 |
| Cheb | town | 50.0794 | 12.3704 |
| Chlumec | town | 50.7000 | 13.9398 |
| Chlumec nad Cidlinou | town | 50.1544 | 15.4603 |
| Choceň | town | 50.0011 | 16.2240 |

The other 478 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
