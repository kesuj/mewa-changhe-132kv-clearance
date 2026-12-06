# Mewa-Changhe 132 kV line: terrain, sag and ground clearance

Interactive screening model of the Mewa-Changhe (Dhungesanghu) 132 kV double-circuit transmission line in Taplejung, eastern Nepal: 62 towers, 61 spans, about 19 km.

**Open the page:** https://kesuj.github.io/mewa-changhe-132kv-clearance/

> **Pre-survey screening and planning only. Not for construction.**
> Ground levels come from satellite terrain data (about ±7 m at 90%), and tower heights, conductor and tension are assumed.
> Final tower spotting, sag charts and clearances must come from the project's approved survey and design, approved by NEA/RPGCL.

## What the page shows

- 3D satellite terrain map with all 62 towers and the route, coloured by clearance status
- For every span: profile drawing, bottom conductor at maximum and everyday temperature, ground with a 90% accuracy band, trees, land cover, crossings, and the bottom-conductor height above ground every 5 m
- For every tower: minimum type by line angle, ground level, bottom-conductor level, weight and wind span, site slope, MUTM 87E and WGS84 coordinates
- Tower spotting: smallest body extension (0, +3, +6, +9 m) per tower to reach the required clearance
- Stringing notes per span: crossings that need a guard structure or shutdown, access for drums and machines, gullies, steep spans, forest clearing, houses in the right of way
- Sag and tension at other conductor temperatures for every span
- Long section of the whole line, sortable span and tower tables
- Nepal context: project status, clearance and right-of-way rules, NEA design and stringing practice, forest clearance, season and site risks, with sources
- Exports: DXF long profile, PLS-CADD terrain points and staking table, CSV tables, Google Earth 3D KML

## How it works (short)

1. **Tower positions.** The source KMZ (22-08-2023) is offset by about 280 m west and 620 m south. That is the error from entering Nepal MUTM coordinates (Everest 1830 datum) as WGS84 UTM. All towers were converted back with the EPSG "Nepal 1981 to WGS 84" transformation. The correction was confirmed by a terrain-fit search, by ridge conflicts dropping from 16 to 1, and by matches with towers mapped in OpenStreetMap.
2. **Ground.** FABDEM bare-earth terrain (30 m), corrected by −2.9 m. Its accuracy was measured against 68 surveyed tower levels in the approved Amarpur-Dhungesanghu tower schedule (T-240 Rev 1): 90% within ±7.2 m.
3. **Conductor.** ACSR Bear, everyday tension 22% of breaking strength at 32°C, maximum 85°C. Per-span inclined-span state-change equation, with sag measured vertically from the chord. Checked against an exact catenary solver: within 0.13 m on all spans.
4. **Clearance.** Conductor level minus ground level every 5 m. The default requirement is 7.0 m (NEA 132 kV specification practice). Electricity Regulation 2050 works out to 6.1 m in open ground and 7.0 m across roads.
5. **Status.** A span is "Clear even with terrain error" only if it still clears with the ground 7.2 m higher than estimated. Otherwise it is "Survey check needed", or "Below limit".

Every assumption can be changed under **Design assumptions** on the page, and all figures recalculate.

## Files

| File | Contents |
|---|---|
| `index.html` | The interactive page (works offline except the 3D map, fonts and imagery) |
| `data/Mewa-Changhe-clearance-every-5m.csv` | Bottom-conductor height above ground at 3,864 points |
| `data/Mewa-Changhe-span-analysis.csv` | One row per span |
| `data/Mewa-Changhe-tower-staking-UTM45N.csv` | Towers: MUTM and UTM coordinates, levels, extensions, weight and wind spans |
| `data/Mewa-Changhe-PLS-CADD-terrain-FABDEM-UTM45N.csv` | 34,281 terrain points (5 m cross-sections, ±25 m) for PLS-CADD |
| `data/Mewa-Changhe-long-profile.dxf` | Long profile for AutoCAD (horizontal 1:1, vertical ×5) |
| `data/Mewa-Changhe-GoogleEarth-3D-Conductor.kml` | Towers and bottom conductor in 3D for Google Earth |
| `data/Mewa-Changhe-62-Towers.kml` / `.csv` | Corrected tower positions (original KMZ route included for comparison) |

The exports reflect the default assumptions with the suggested tower extensions applied. Use the buttons on the page to export again after changing assumptions.

## Data sources and licences

- **FABDEM V1-2** (University of Bristol / Fathom). CC BY-NC-SA 4.0, non-commercial use only.
- **Copernicus DEM GLO-30.** Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA.
- **SRTM GL1 30 m** (NASA), via OpenTopoData.
- **ESA WorldCover 10 m 2021 v200.** © ESA WorldCover project 2021, CC BY 4.0.
- **Meta and WRI global canopy height map (1 m).** CC BY 4.0.
- **OpenStreetMap** (roads, streams, buildings, power lines). © OpenStreetMap contributors, ODbL.
- **Esri World Imagery and Mapterhorn terrain tiles.** Loaded live in the map, under their own terms.
- **ACSR Bear conductor data.** From published utility conductor specifications; check against IS 398 Part 2.

No licence is granted for the analysis itself. Each data source keeps its own licence.
