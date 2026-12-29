# Water Distribution Network Design Using Bentley WaterGEMS

**Academic project:** Flexi Credit Course, Group 9  
**Institution:** Symbiosis Institute of Technology, Pune  
**Software:** Bentley WaterGEMS  
**Model represented in the submitted report:** 1 elevated service reservoir (ESR), 10 junctions and 12 pipes.

## Project overview

This repository contains the submitted WaterGEMS project and its companion files, supporting GIS datasets, calculation outputs, screenshots, and two project reports. The model studies average daily, maximum daily, and peak-hour demand scenarios for a proposed residential water distribution network.

## Repository contents

| Folder | Contents |
|---|---|
| `01_WaterGEMS_Model/` | Main `.wtg` project, companion SQLite/SCM/DWH files, and calculation `.out` / `.rpc` outputs |
| `02_GIS_Data/` | Shapefile datasets and supplied spatial-index sidecars |
| `03_Reports/` | Water distribution network report and written design report (PDF) |
| `04_Screenshots_and_Evidence/` | Screenshots compiled in DOCX and original Pages document |
| `05_Supplementary_Unverified/` | Additional `300625.wtg` upload, kept separate pending verification |

## Design basis documented in the reports

- Design population: 2,000 people
- Average per-capita demand: 135 L/person/day
- Average daily demand: 270 m³/day = 3.125 L/s
- Maximum daily factor: 1.8; maximum daily demand: 486 m³/day = 5.625 L/s
- Peak-hour factor: 2.5; the detailed report applies it to the maximum-day rate, giving approximately 14.06 L/s
- ESR hydraulic head: 100 m
- Pipe material: Ductile Iron
- Hazen-Williams coefficient: C = 130
- Stated residual pressure-head criteria: 12–45 m

## Important engineering limitations

The supplied reports and screenshots do **not** establish a fully validated or compliant final design:

1. The supplied junction base-demand schedule totals **130 L/s**, which differs substantially from the population-based average demand of **3.125 L/s**.
2. The displayed scenario summaries show total demanded flows of approximately **3 L/s, 124 L/s and 134 L/s**, which do not consistently match either demand basis.
3. Some displayed junction results show negative pressures. The submitted evidence therefore does not demonstrate that the 12–45 m pressure-head criteria are met.
4. Some pipe velocities in the high-demand screenshots are high (the reports note approximately 6.7–6.9 m/s in P-5).
5. The supplied GIS shapefiles do not include `.prj` coordinate-reference-system files. Do not combine or spatially compare these layers until their coordinate systems have been verified.
6. The GIS layers include larger datasets (for example, 106 junction features and 151 pipe features) than the 10-junction / 12-pipe WaterGEMS model described in the report. Their relationship to the model should be confirmed before treating them as direct model exports.

A numerically balanced WaterGEMS calculation is not, by itself, proof of design compliance. Verify the demand alternatives, demand collections, coordinate reference systems, and hydraulic results in WaterGEMS before claiming the network is optimized or compliant.

## Opening the WaterGEMS project

1. Extract the ZIP while preserving the folder structure.
2. Open `01_WaterGEMS_Model/bentley assignment.wtg` in a compatible Bentley WaterGEMS installation.
3. Keep the `.wtg`, `.sqlite`, `.scm`, and `.dwh` companion files together in the same folder.
4. Review the calculation outputs and compare them with the PDF reports.
5. Do not rename or separate the companion files unless Bentley documentation for the installed version explicitly permits it.

## GIS data notes

Each shapefile dataset should be kept as a group of matching `.shp`, `.shx`, and `.dbf` files. The supplied `.sbn` and `.sbx` files are optional spatial-index sidecars and have been retained where available. No `.prj` files were supplied.

`Tp` and `Tpoly` were byte-for-byte duplicates across their `.shp`, `.shx`, and `.dbf` components. Only one copy (`Tp`) is included to avoid redundant files.

## File integrity and provenance

The files in this package are copies of the user-supplied uploads. The original uploads were not overwritten. A SHA-256 manifest is included as `FILE_MANIFEST_SHA256.txt`.

## Suggested GitHub description

Academic Bentley WaterGEMS project modelling a residential water distribution network, with GIS datasets, hydraulic calculation outputs, screenshots, and design reports.
