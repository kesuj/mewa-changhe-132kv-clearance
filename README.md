# Mewa-Changhe 132 kV line: how high is the lowest wire above the ground?

Ground clearance of the Mewa-Changhe (Dhungesanghu) 132 kV double-circuit line in Taplejung, eastern Nepal: the height of the bottom cross-arm above the ground at all 62 towers, and of the lowest wire along all 61 spans. Worked out from the approved tower schedule Rev-03.

**Open the page:** https://kesuj.github.io/mewa-changhe-132kv-clearance/

**Report (PDF, 7 pages):** https://kesuj.github.io/mewa-changhe-132kv-clearance/Mewa-Changhe-Height-Report.pdf

**Excel file (live formulas):** https://kesuj.github.io/mewa-changhe-132kv-clearance/Mewa-Changhe-Height.xlsx

## The answer

**At the towers.** The bottom cross-arm (the lowest arm on the tower, which holds the lowest wire) is:

- **17 to 26 m** above the ground by design, at the centre of the tower: 17 m on a normal tower, plus the extra height of that tower (0 to 9 m in the schedule).
- **14 to 31 m** measured down the legs. Most towers stand on slopes, so their four legs differ in length. Down a leg, the height is 17 m plus the length of that leg.

The schedule lists no leg lengths for AP1 and AP2, so those two towers have the height at the centre only.

**Between the towers.** The lowest wire is about 14 m above the ground at its closest point on a typical span, when it is hottest (85°C) and hangs lowest. 52 of 61 spans have at least 7 m on the best estimate.

> This is a check made from a desk. For building work, the approved survey drawing and stringing charts have the final word.

## What the page shows

- A drawing of every tower on its slope, with the height at the centre and down each leg
- A chart and a table of all 62 towers
- For each span: a side view, the closest point of the wire to the ground with its likely range, the height every 5 m, and what the line crosses
- A 3D map of the line
- A plain list of what is known, what is estimated and what is assumed
- Downloads for Excel (CSV), AutoCAD (DXF), PLS-CADD and Google Earth, and a printable report

## How it was worked out

1. **Towers.** Ground levels, extra heights and leg lengths come from the schedule. The 17 m for a normal tower is the NEA standard for this kind of tower; the tower drawing has the exact figure.
2. **Wire.** The pull and weight of the wire come from the schedule. Cooling the wire from 85°C to 0°C on a 350 m span gives 3,007 kg; the schedule gives 3,009 kg.
3. **Ground between towers.** Satellite terrain (FABDEM 70%, SRTM 30%), aligned to NASA ICESat-2 laser measurements and tied to the surveyed tower levels. Tested on laser passes left out in turn, it is within about 4 m two times out of three and within about 10 m nine times out of ten; worse on very steep ground.
4. **Position.** The schedule coordinates are Nepal MUTM (Everest 1830). The standard conversion to WGS84 leaves about 14 m to the south here, which has been corrected.

## Files

| File | Contents |
|---|---|
| `index.html` | The page. Works offline apart from the 3D map and fonts |
| `Mewa-Changhe-Height-Report.pdf` | The report: the answer, every tower, every span, an example span, and what was assumed |
| `Mewa-Changhe-Height.xlsx` | The Excel file: change the 17 m or the 7 m rule and every height recalculates |
| `data/Mewa-Changhe-Rev03-towers.csv` | All 62 towers: height by design and down each leg |
| `data/Mewa-Changhe-Rev03-spans.csv` | Closest point and range for all 61 spans |
| `data/Mewa-Changhe-Rev03-height-every-5m.csv` | Height of the wire at 3,868 points along the line |
| `data/Mewa-Changhe-Rev03-long-profile.dxf` | Side view of the whole line for AutoCAD (vertical scale ×5) |
| `data/Mewa-Changhe-Rev03-terrain-for-PLS-CADD.csv` | 34,272 ground points and 62 towers, in MUTM and schedule levels |
| `data/Mewa-Changhe-Rev03-GoogleEarth.kml` | Towers and wire in 3D |

## Data sources and licences

- **FABDEM V1-2** (University of Bristol / Fathom), CC BY-NC-SA 4.0. Ground levels between towers derive from it, so the data files containing them are shared under the same licence: non-commercial use, with attribution.
- **ICESat-2 ATL08** (NASA), via OpenAltimetry
- **SRTM GL1** (NASA)
- **ESA WorldCover 2021** and **Meta / WRI canopy height**, CC BY 4.0
- **OpenStreetMap** contributors, ODbL
- **Esri World Imagery** and **Mapterhorn** terrain tiles load live in the map, under their own terms
- NEA 132 kV specifications (Arunkhola and Kohalpur-Nepalgunj) and Electricity Regulation 2050
