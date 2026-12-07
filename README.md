# Mewa-Changhe 132 kV line: bottom conductor height above the ground

How high the bottom conductor is above the ground at all 62 towers and along all 61 spans of the Mewa-Changhe (Dhungesanghu) 132 kV double-circuit line in Taplejung, eastern Nepal. Based on the approved tower schedule Rev-03.

**Open the page:** https://kesuj.github.io/mewa-changhe-132kv-clearance/

## The answer

- **At the towers:** 17 to 26 m. A normal tower has its bottom cross-arm 17 m above the ground; each tower's body extension is added to that.
- **Between the towers:** typically 14.3 m at the lowest point of a span, at maximum sag (85°C). 52 of 61 spans have at least 7.0 m on the estimate.

> This is an independent desktop check. The approved survey plan and profile and the stringing charts remain the authority for construction.

## What the page shows

- The lowest height in every span with its 68% and 90% range
- For each span: a profile, the height every 5 m, crossings, trees and forest, sag at other temperatures, and stringing notes
- For each tower: type, body extension, ground level, conductor level, height above ground, and position (MUTM and WGS84)
- A 3D terrain map, a long section of the whole line, and sortable tables
- Downloads for Excel (CSV), AutoCAD (DXF), PLS-CADD and Google Earth
- Design values (cross-arm height, tensions, required height) that can be changed; everything recalculates

## How it was worked out

1. **Conductor.** Tower levels, types, extensions and the hot tension come from Rev-03. The 17 m to the bottom cross-arm comes from NEA's 132 kV specification for DB, DC, DD and DF towers. ACSR Bear cooled from the hot tension at 85°C to 0°C on a 350 m ruling span gives 3,007 kg; the schedule gives 3,009 kg.
2. **Ground.** Surveyed at the towers. Between them, FABDEM (70%) and SRTM (30%) terrain, aligned to NASA ICESat-2 laser ground heights and tied to the surveyed tower levels.
3. **Accuracy.** Tested on laser passes left out in turn, the ground between towers is within ±4.2 m for 68% of points and ±9.6 m for 90%: better on gentle ground, worse on slopes above 35°.
4. **Position.** The schedule coordinates are Nepal MUTM (Everest 1830). The standard conversion to WGS84 leaves about 14 m to the south in this area, which has been corrected.

## Files

| File | Contents |
|---|---|
| `index.html` | The interactive page. Works offline apart from the 3D map and fonts |
| `data/Mewa-Changhe-Rev03-towers.csv` | All 62 towers |
| `data/Mewa-Changhe-Rev03-spans.csv` | Lowest height and ranges for all 61 spans |
| `data/Mewa-Changhe-Rev03-height-every-5m.csv` | Height at 3,868 points along the line |
| `data/Mewa-Changhe-Rev03-long-profile.dxf` | Long profile for AutoCAD (vertical scale ×5) |
| `data/Mewa-Changhe-Rev03-terrain-for-PLS-CADD.csv` | 34,272 ground points and 62 towers, in MUTM and Rev-03 levels |
| `data/Mewa-Changhe-Rev03-GoogleEarth.kml` | Towers and conductor in 3D |

## Data sources and licences

- **FABDEM V1-2** (University of Bristol / Fathom), CC BY-NC-SA 4.0. Ground levels between towers derive from it, so the data files containing them are shared under the same licence: non-commercial use, with attribution.
- **ICESat-2 ATL08** (NASA), via OpenAltimetry
- **SRTM GL1** (NASA)
- **ESA WorldCover 2021** and **Meta / WRI canopy height**, CC BY 4.0
- **OpenStreetMap** contributors, ODbL
- **Esri World Imagery** and **Mapterhorn** terrain tiles load live in the map, under their own terms
- NEA 132 kV specifications (Arunkhola and Kohalpur-Nepalgunj) and Electricity Regulation 2050
