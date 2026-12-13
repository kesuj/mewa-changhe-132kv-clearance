# Mewa-Changhe 132 kV D/C Transmission Line: ground clearance

Bottom cross-arm height above ground at each of the 62 towers, and ground clearance of the bottom conductor in each of the 61 spans, of the Mewa-Changhe (Dhungesanghu) 132 kV double-circuit line, Taplejung, Nepal. Desk study from the Approved Tower Schedule Rev-03.

- Online version: https://kesuj.github.io/mewa-changhe-132kv-clearance/
- Report (PDF, 8 pages): https://kesuj.github.io/mewa-changhe-132kv-clearance/Mewa-Changhe-Height-Report.pdf
- Workbook (XLSX, live formulas): https://kesuj.github.io/mewa-changhe-132kv-clearance/Mewa-Changhe-Height.xlsx

## Summary of results

| Item | Value |
|---|---|
| Bottom cross-arm height above ground, at tower centre | 17.0 to 26.0 m |
| Bottom cross-arm height above ground, at legs A to D | 14.0 to 31.0 m |
| Minimum ground clearance of bottom conductor, median of 61 spans | 14.3 m |
| Spans with a minimum clearance of 7.0 m or more | 52 of 61 |
| Status OK / Marginal / Check | 19 / 33 / 9 |

Leg extensions are not given in Rev-03 for AP1 and AP2; those towers have the height at tower centre only.

## Design data

| Item | Value |
|---|---|
| Reference document | Approved Tower Schedule Rev-03 |
| Conductor | ACSR Bear, 1.213 kg/m |
| Tension at 85°C, maximum sag | 1,962.08 kg |
| Bottom cross-arm height above ground, normal tower | 17.0 m (NEA 132 kV specification; to be confirmed from the tower drawing) |
| Required ground clearance | 7.0 m (NEA 132 kV specifications) |
| Coordinates and levels | MUTM 87°E (Everest 1830); levels as Rev-03 |

## Basis

1. Height at tower centre = 17.0 m + body extension. Height at a leg = 17.0 m + leg extension + raised chimney. All from Rev-03.
2. Conductor profile: inclined-span parabola at the Rev-03 tension for 85°C, still air, on the centre line.
3. Ground level: surveyed at the towers (Rev-03). Between towers it is from a terrain model (FABDEM 70%, SRTM 30%) adjusted to NASA ICESat-2 laser altimetry and tied to the surveyed tower levels; typically within about ±4 m, with lower accuracy on steep terrain.
4. Clearances in span are therefore estimates, to be verified against the survey profile. For construction, the approved survey profile, tower drawings and stringing charts govern.

Status: OK = 7.0 m or more including the terrain-model allowance. Marginal = 7.0 m or more on the estimate, within the allowance. Check = less than 7.0 m on the estimate, or indeterminate.

## Files

| File | Contents |
|---|---|
| `index.html` | Online version: tower schedule, span schedule, span profiles, longitudinal profile, plan |
| `Mewa-Changhe-Height-Report.pdf` | Report |
| `Mewa-Changhe-Height.xlsx` | Workbook with live formulas |
| `data/Mewa-Changhe-Rev03-towers.csv` | Tower schedule: bottom cross-arm height at tower centre and at legs A to D |
| `data/Mewa-Changhe-Rev03-spans.csv` | Span schedule: minimum ground clearance, location, status, sag |
| `data/Mewa-Changhe-Rev03-height-every-5m.csv` | Ground clearance at 5 m intervals (3,868 points) |
| `data/Mewa-Changhe-Rev03-long-profile.dxf` | Longitudinal profile (vertical scale x5) |
| `data/Mewa-Changhe-Rev03-terrain-for-PLS-CADD.csv` | Terrain points and towers, MUTM, Rev-03 levels |
| `data/Mewa-Changhe-Rev03-GoogleEarth.kml` | Alignment and bottom conductor |

## Data sources and licences

- FABDEM V1-2 (University of Bristol / Fathom), CC BY-NC-SA 4.0. Ground levels between towers derive from it, so the data files containing them are shared under the same licence: non-commercial use, with attribution.
- ICESat-2 ATL08 (NASA), via OpenAltimetry; SRTM GL1 (NASA)
- OpenStreetMap contributors, ODbL (crossings)
- Esri World Imagery and Mapterhorn terrain tiles load live in the plan view, under their own terms
- NEA 132 kV specifications (Arunkhola, Kohalpur-Nepalgunj) and Electricity Regulation 2050
