# Moon spots map data

Map data packs for the Moon spots app (Berlin and Potsdam), built 3 Dec 2026: one for each Berlin district, and one for Potsdam and
each county around Berlin (the part within about 10 km of the city). The app downloads a pack the first time you search there.

Each pack is gzip-compressed text, one map tile per line: `<tile key>\t<tile JSON>`. A tile covers 0.009° × 0.0145° (about 1 km × 1 km) and holds
OpenStreetMap streets, parks, water and building outlines; building heights (in Berlin floor counts from the ALKIS register, in
Brandenburg measured heights from the 3D building model LoD2); and trees (in Berlin the street and park tree register, outside it
OpenStreetMap's single trees).

| Area | Tiles | Download |
| --- | ---: | ---: |
| [Charlottenburg-Wilmersdorf](packs/charlottenburg-wilmersdorf-20261203.ndjson.gz) | 89 | 8.1 MB |
| [Friedrichshain-Kreuzberg](packs/friedrichshain-kreuzberg-20261203.ndjson.gz) | 40 | 5.8 MB |
| [Lichtenberg](packs/lichtenberg-20261203.ndjson.gz) | 81 | 6.6 MB |
| [Marzahn-Hellersdorf](packs/marzahn-hellersdorf-20261203.ndjson.gz) | 86 | 8.6 MB |
| [Mitte](packs/mitte-20261203.ndjson.gz) | 57 | 8.3 MB |
| [Neukölln](packs/neukoelln-20261203.ndjson.gz) | 71 | 8.8 MB |
| [Pankow](packs/pankow-20261203.ndjson.gz) | 143 | 12.0 MB |
| [Reinickendorf](packs/reinickendorf-20261203.ndjson.gz) | 117 | 10.3 MB |
| [Spandau](packs/spandau-20261203.ndjson.gz) | 132 | 8.8 MB |
| [Steglitz-Zehlendorf](packs/steglitz-zehlendorf-20261203.ndjson.gz) | 142 | 12.1 MB |
| [Tempelhof-Schöneberg](packs/tempelhof-schoeneberg-20261203.ndjson.gz) | 81 | 10.1 MB |
| [Treptow-Köpenick](packs/treptow-koepenick-20261203.ndjson.gz) | 222 | 14.0 MB |
| [Potsdam](packs/potsdam-20261203.ndjson.gz) | 248 | 7.7 MB |
| [Werder, Teltow, Kleinmachnow (Potsdam-Mittelmark)](packs/potsdam-mittelmark-20261203.ndjson.gz) | 503 | 10.7 MB |
| [Falkensee, Ketzin, Brieselang (Havelland)](packs/havelland-20261203.ndjson.gz) | 409 | 7.8 MB |
| [Hohen Neuendorf, Mühlenbecker Land, Hennigsdorf (Oberhavel)](packs/oberhavel-20261203.ndjson.gz) | 298 | 9.2 MB |
| [Bernau, Panketal, Ahrensfelde (Barnim)](packs/barnim-20261203.ndjson.gz) | 341 | 7.3 MB |
| [Neuenhagen, Hoppegarten, Rüdersdorf (Märkisch-Oderland)](packs/maerkisch-oderland-20261203.ndjson.gz) | 227 | 7.9 MB |
| [Schöneiche, Grünheide, Erkner (Oder-Spree)](packs/oder-spree-20261203.ndjson.gz) | 204 | 3.8 MB |
| [Königs Wusterhausen, Schönefeld, Zeuthen (Dahme-Spreewald)](packs/dahme-spreewald-20261203.ndjson.gz) | 318 | 9.7 MB |
| [Blankenfelde-Mahlow, Ludwigsfelde, Großbeeren (Teltow-Fläming)](packs/teltow-flaeming-20261203.ndjson.gz) | 214 | 4.9 MB |

## Licences

- Streets, parks, water and building outlines: © OpenStreetMap contributors. This data is a derived database of OpenStreetMap
  and is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- Building floor counts (ALKIS) and the tree register in Berlin: Geoportal Berlin, [Datenlizenz Deutschland – Zero – Version 2.0](https://www.govdata.de/dl-de/zero-2-0).
- Building outlines and heights in Brandenburg (3D-Gebäudemodelle LoD2): © GeoBasis-DE/LGB, [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0) (data changed:
  reduced to each building's ground outline and measured height).

## Terrain

Heights for the hills and mountains on the horizon, in 5° squares: [terrain/](terrain/README.md), with their sources.
