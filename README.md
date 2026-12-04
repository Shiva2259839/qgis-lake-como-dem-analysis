# Lake Como DEM Analysis in QGIS

A complete raster and vector GIS workflow on Lake Como (Northern Italy): SRTM DEM preparation, georeferencing of satellite imagery, lake digitisation and area calculation, an elevation profile, a 100 m shoreline protection zone with zonal statistics, a hillshade and a final cartographic layout.

Completed as Exercise 1 of the GIS Intensive Course (M.Sc. Georesources Management, RWTH Aachen University, December 2026).

**Author:** Shivam Shivam\
**Software:** QGIS 3.44 LTR, GDAL and GRASS processing tools\
**CRS:** WGS 84 / UTM zone 32N (EPSG:32632)

## Key results

| Output | Result |
| --- | --- |
| Digitised water-surface area | ≈ 126.5 km² (reference ≈ 146 km²) |
| Mean elevation of the 100 m protection zone | ≈ 229.9 m a.s.l. |
| Min / max elevation of the protection zone | ≈ 191.1 / 567.5 m a.s.l. |
| DEM elevation range (study area) | ≈ 198 to 2,570 m a.s.l. |
| Georeferencing | 7 GCPs, Polynomial 1, residuals ≈ 0.4–5 px |
| Map scale | 1:200,000 |

## Workflow

1. **Project setup:** metric CRS (UTM 32N), because area, buffer and distance calculations require metres.
2. **DEM preparation:**
   1. Merge of two SRTM 1 arc-second (\~30 m) tiles (N45E009, N46E009).
   2. Reprojection from EPSG:4326 to EPSG:32632 (bilinear resampling, 30 m).
   3. Clip to the study area.
   4. 3 × 3 mean low-pass filter (GRASS `r.neighbors`).
   5. Sink filling (GRASS `r.fill.dir`).
3. **Georeferencing:** a Google Earth screenshot was georeferenced with 7 shoreline GCPs, using OpenStreetMap as the reference.
4. **Digitisation:** the lake outline was traced as a polygon shapefile; the area was calculated with `$area / 1000000`.
5. **Elevation profile:** a west–east cross-section of the northern basin, made with the QGIS Elevation Profile tool.
6. **Protection zone:** a 100 m buffer minus the lake polygon (Difference), so that the flat lake surface does not bias the statistics; then Zonal Statistics (mean, min, max).
7. **Hillshade:** azimuth 315°, altitude 45°, combined with a colour-coded DEM at 50% opacity.
8. **Layout:** map, legend, scale bar, north arrow, elevation profile, CRS, data sources, author and date; exported as PDF.

## Interpretation

- The profile shows a flat lake section at ≈ 198 m a.s.l., because SRTM records only the water surface, not the lake bed. Lake Como is more than 400 m deep, so its basin floor lies below sea level.
- The steep valley flanks reflect a glacially over-deepened, U-shaped valley. The eastern side reaches higher elevations (≈ 2,500 m) than the western side (≈ 2,000 m).
- The digitised area underestimates the reference by about 13%. This is due to generalised digitising (sparse vertices), a slightly cropped northern end and georeferencing residuals.

## Technical notes and limitations

- The SAGA tools named in the course guide (Resampling Filter; Fill Sinks after Planchon and Darboux, 2001) failed because of a SAGA NextGen plugin incompatibility with QGIS 3.44. Equivalent GRASS tools were used instead.
- The GRASS sink-filled output showed a georeferencing (extent) problem. The clipped DEM was therefore used for the map and the zonal statistics.
- The minimum elevation of the protection zone (≈ 191 m) lies below lake level. This reflects SRTM noise and small digitising offsets.
- The workflow uses QGIS equivalents of ArcGIS tools: Merge for Mosaic to New Raster, the Elevation Profile tool for 3D Analyst Interpolate Line, and the Field Calculator for Calculate Geometry.

## Repository structure

| Folder or file | Content |
| --- | --- |
| `maps/LakeComo_Map.pdf` | Final map layout |
| `maps/LakeComo_Map.png` | Map preview image |
| `figures/Profile_own.png` | Elevation profile |
| `vector/` | Lake polygon, profile line, buffer and protection-zone shapefiles |
| `report/GIS_Exercise1_Report.pdf` | Written report |
| `LakeComo_Ex1.qgz` | QGIS project file |

Raw SRTM tiles and processed rasters are not included because of their size. The tiles can be downloaded free of charge from [USGS EarthExplorer](https://earthexplorer.usgs.gov/).

## Data sources

- SRTM 1 arc-second Global DEM, U.S. Geological Survey (EarthExplorer)
- Google Earth satellite imagery (accessed 02.12.2026)
- OpenStreetMap contributors (reference layer for georeferencing)

## Skills demonstrated

Raster processing (merge, reprojection, clipping, filtering, sink filling) · georeferencing · vector digitisation and geometry calculation · buffer and overlay analysis · zonal statistics · terrain analysis (profile, hillshade) · cartographic layout design · troubleshooting of processing-tool incompatibilities
