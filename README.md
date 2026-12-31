# WalkHop-Karten

Wanderkarten für die Offline-Funktion der App WalkHop. Die Dateien liegen unter
[Releases](https://github.com/edgar965/walkhop-karten/releases), eine Region je Release.

## Dateien

Jede Region besteht aus bis zu vier Dateien, die sich ergänzen:

| Datei | Zoomstufen |
|---|---|
| `…_1.mbtiles` | 10–12 |
| `…_2.mbtiles` | 13–14 |
| `…_3.mbtiles` | 15–16 |
| `…_4.mbtiles` | 17 (nur Berlin und Brandenburg) |

Format: [MBTiles](https://github.com/mapbox/mbtiles-spec), Kacheln als WebP mit 256 × 256 Pixeln. Das Datum im
Dateinamen ist der Stand der OpenStreetMap-Daten.

## Quellen und Lizenz

- Kartendaten: © [OpenStreetMap](https://www.openstreetmap.org/copyright)-Mitwirkende, Lizenz ODbL 1.0
- Höhendaten: SRTM (NASA)
- Kartendarstellung: © [OpenTopoMap](https://opentopomap.org), Lizenz
  [CC-BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), für WalkHop angepasst (Haltestellen, Fußwege,
  Höhenlinien aus SRTM)

Die Karten stehen ebenfalls unter CC-BY-SA 3.0. Wer sie weitergibt, nennt dieselben Quellen:

> Kartendaten: © OpenStreetMap-Mitwirkende, SRTM | Kartendarstellung: © OpenTopoMap (CC-BY-SA)
