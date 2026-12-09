# Land-use Category Diversity and Catchment-size Sensitivity around New York City's R Subway Stations

Research project for URBAN5111 – Principles and Applications of GIS, MSc Urban Analytics, University of Glasgow (2026/27).

This repository documents a five-stage GIS workflow examining how land-use diversity, station rankings and spatial patterns vary with catchment size along New York City's R subway line. It includes analysis notebooks, data acquisition instructions, quality-assessment records and selected research outputs.

[Research design](#research-design) · [Results gallery](#results-gallery) · [Repository layout](#repository-layout) · [Software requirements](#software-requirements) · [Data acquisition](#data-acquisition-and-placement) · [Reproduction](#reproducing-the-analysis) · [Reference results](#reference-results) · [Key outputs](#key-outputs)

## Research design

- Initial sample: 45 R-line stations; baseline common sample: 41 stations.
- Coordinate reference system: NAD83 / New York Long Island (EPSG:32118), metres.
- Cumulative Euclidean buffers: 300, 500 and 1,000 m.
- Independent annuli: 0–300, 300–500 and 500–1,000 m.
- Baseline: seven functional land-use classes, normalised Shannon entropy and normalised Simpson diversity; vacant and unknown land excluded from functional diversity.
- Classification availability threshold: 0.95, with 0.90 and 0.98 alternatives.
- Scale-response threshold: 0.02, with 0.01 and 0.05 alternatives.
- Robustness: five classification schemes × two indices × three availability thresholds (30 own-sample scenarios); 38 stations in the fixed sample, evaluated across ten distinct classification–index methods.

The radii are analytical scenarios, not validated pedestrian catchments. The findings are descriptive, not causal.

## Results gallery

Selected maps and statistical figures from the five-stage analysis are grouped by research question. All images are archived research outputs, not illustrative examples. Click an image to open the original PNG.

### Study area and catchment design

|               R-line study area (45 stations)                |      Nested Euclidean catchments (300, 500 and 1,000 m)      |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![R-line study area](outputs/maps/final/M01_Study_Area.png)](outputs/maps/final/M01_Study_Area.png) | [![Multi-scale catchments](outputs/maps/final/M02_Multiscale_Buffers.png)](outputs/maps/final/M02_Multiscale_Buffers.png) |

**Corridor-wide parcel-level functional land use (combined 1,000 m catchments)**

[![Parcel-level land-use patterns along the corridor](outputs/maps/final/M11_Corridor_Parcel_Landuse_Multiscale.png)](outputs/maps/final/M11_Corridor_Parcel_Landuse_Multiscale.png)

### RQ1 — Land-use composition and diversity

|             Mean functional land-use composition             |         Shannon and Simpson diversity distributions          |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Mean land-use composition](outputs/figures/final/F02_Mean_Landuse_Composition.png)](outputs/figures/final/F02_Mean_Landuse_Composition.png) | [![Multi-scale diversity](outputs/figures/final/F01_Multiscale_Diversity.png)](outputs/figures/final/F01_Multiscale_Diversity.png) |

**Spatial distribution of normalised Shannon entropy at three scales (common sample, N = 41)**

[![Multi-scale Shannon diversity maps](outputs/maps/final/M03_Multiscale_Shannon_Diversity.png)](outputs/maps/final/M03_Multiscale_Shannon_Diversity.png)

|                 Dominant functional land use                 |                 Classification availability                  |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Dominant land-use categories](outputs/maps/final/M07_Dominant_Landuse.png)](outputs/maps/final/M07_Dominant_Landuse.png) | [![Classification availability](outputs/maps/final/M08_Classification_Availability.png)](outputs/maps/final/M08_Classification_Availability.png) |

### RQ2 — Scale sensitivity, ranking stability and spatial differentiation

|         Spatial distribution of net diversity change         |            Spatial distribution of response types            |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Scale sensitivity map](outputs/maps/final/M04_Scale_Sensitivity.png)](outputs/maps/final/M04_Scale_Sensitivity.png) | [![Scale response types](outputs/maps/final/M06_Scale_Response_Types.png)](outputs/maps/final/M06_Scale_Response_Types.png) |
|             **Station-level scale sensitivity**              |             **Stage-specific diversity changes**             |
| [![Station scale sensitivity](outputs/figures/final/F04_Station_Scale_Sensitivity.png)](outputs/figures/final/F04_Station_Scale_Sensitivity.png) | [![Paired scale changes](outputs/figures/13_paired_changes.png)](outputs/figures/13_paired_changes.png) |
|                **Cross-scale rank agreement**                |           **Spatial distribution of rank changes**           |
| [![Cross-scale rank agreement](outputs/figures/final/F05_Cross_Scale_Rank_Agreement.png)](outputs/figures/final/F05_Cross_Scale_Rank_Agreement.png) | [![Rank changes map](outputs/maps/final/M05_Rank_Changes.png)](outputs/maps/final/M05_Rank_Changes.png) |
|               **Borough-level scale response**               |       **Exploratory spatial autocorrelation at 500 m**       |
| [![Borough-level scale response](outputs/figures/final/F06_Borough_Scale_Response.png)](outputs/figures/final/F06_Borough_Scale_Response.png) | [![Moran scatterplot](outputs/figures/15_moran_scatter_500m.png)](outputs/figures/15_moran_scatter_500m.png) |

**Diversity profiles along the R-line station sequence**

[![Along-line diversity profiles](outputs/figures/final/F03_Along_Line_Diversity.png)](outputs/figures/final/F03_Along_Line_Diversity.png)

### RQ3 — Annular composition and representative stations

|              Mean cumulative-buffer composition              |             Mean independent-annulus composition             |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Cumulative buffer composition](outputs/figures/11_mean_buffer_composition.png)](outputs/figures/11_mean_buffer_composition.png) | [![Independent annulus composition](outputs/figures/11_mean_ring_composition.png)](outputs/figures/11_mean_ring_composition.png) |

**Parcel-level land-use patterns for six representative stations**

[![Representative station maps](outputs/maps/final/M10_Representative_Station_Comparison.png)](outputs/maps/final/M10_Representative_Station_Comparison.png)

**Land-use composition and multi-scale diversity profiles for the six cases**

[![Representative station composition](outputs/figures/final/F07_Representative_Station_Composition.png)](outputs/figures/final/F07_Representative_Station_Composition.png)

### RQ4 — Methodological robustness

|            Sensitivity to land-use classification            |             Agreement between diversity indices              |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Classification sensitivity](outputs/figures/final/F08_Classification_Sensitivity.png)](outputs/figures/final/F08_Classification_Sensitivity.png) | [![Index robustness](outputs/figures/final/F09_Index_Robustness.png)](outputs/figures/final/F09_Index_Robustness.png) |
|    **Classification-availability threshold sensitivity**     |      **Core findings across methodological scenarios**       |
| [![Quality threshold sensitivity](outputs/figures/final/F10_Quality_Threshold_Sensitivity.png)](outputs/figures/final/F10_Quality_Threshold_Sensitivity.png) | [![Integrated robustness of core findings](outputs/figures/19_core_findings_robustness.png)](outputs/figures/19_core_findings_robustness.png) |
|       **Endpoint rank agreement across 30 scenarios**        |    **Spatial distribution of methodological robustness**     |
| [![Integrated rank heatmap](outputs/figures/19_integrated_rank_heatmap.png)](outputs/figures/19_integrated_rank_heatmap.png) | [![Method robustness map](outputs/maps/final/M09_Method_Robustness.png)](outputs/maps/final/M09_Method_Robustness.png) |

<details>
<summary>Additional station-level and diagnostic figures</summary>


|                   Scale-response profiles                    |                  Station rank trajectories                   |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| [![Response patterns](outputs/figures/13_response_patterns.png)](outputs/figures/13_response_patterns.png) | [![Rank trajectories](outputs/figures/14_rank_trajectories.png)](outputs/figures/14_rank_trajectories.png) |
|               **Along-line diversity heatmap**               |            **Sample retention across thresholds**            |
| [![Route heatmap](outputs/figures/15_route_heatmap.png)](outputs/figures/15_route_heatmap.png) | [![Threshold retention](outputs/figures/18_threshold_retention.png)](outputs/figures/18_threshold_retention.png) |
|            **Quality screening along the route**             |           **Direction agreement along the route**            |
| [![Quality route profile](outputs/figures/18_quality_route_profile.png)](outputs/figures/18_quality_route_profile.png) | [![Method direction agreement](outputs/figures/19_direction_agreement_route.png)](outputs/figures/19_direction_agreement_route.png) |

</details>

Browse the complete [map collection](outputs/maps/) and [statistical figure collection](outputs/figures/) for further outputs, including the individual representative-station maps.

## Repository layout

| Directory                     | Contents                                                     |
| ----------------------------- | ------------------------------------------------------------ |
| `scripts/`                    | Five sequential Jupyter notebooks                            |
| `data/raw/`                   | Locally restored original datasets (large files excluded from Git) |
| `data/processed/`             | Intermediate datasets generated by Stage 01                  |
| `GIS/`                        | Locally generated `analysis.gdb` and `results.gdb`; optional ArcGIS project |
| `outputs/quality_assessment/` | Quality reports and original data inventory                  |
| `outputs/tables/`             | Intermediate and final statistical results                   |
| `outputs/figures/`            | Statistical graphics                                         |
| `outputs/maps/`               | Thematic maps                                                |
| `outputs/spatial/`            | Exported shapefile datasets                                  |

## Software requirements

Full execution requires Windows and a licensed ArcGIS Pro installation with the ArcPy Python environment. Stage 01 uses `arcpy.mp.ArcGISProject("CURRENT")`, so run it in the Notebook interface of an open ArcGIS Pro project containing a map. Stage 05 uses ArcPy `SearchCursor` with `spatial_filter`; use a compatible ArcGIS Pro release. The supplied notebook metadata records Python 3.13.5 and the ArcGISPro kernel; the exact ArcGIS Pro and library versions should be recorded from the original environment before release.

Required Python libraries: ArcPy, pandas, NumPy, SciPy, Matplotlib and IPython. Use the ArcGIS Pro managed environment or a compatible clone, not a standard standalone pip installation of ArcPy. To record the environment, run in an ArcGIS Pro notebook:

```python
import sys
import arcpy
import pandas
import numpy
import scipy
import matplotlib
import IPython

print(sys.version)
print(arcpy.GetInstallInfo())
for module in (pandas, numpy, scipy, matplotlib, IPython):
    print(module.__name__, module.__version__)
```

## Data acquisition and placement

The original data snapshot was acquired on 6 December 2026. Restore the following files with the exact names and directory structure. Do not substitute newer releases without documenting the change.

| Dataset                                           | Official source                                              | Required path below `data/raw/`                              |
| ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| MapPLUTO 26v2, shoreline-clipped file geodatabase | [NYC DCP](https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change) | `01_MapPLUTO/MapPLUTO26v2.gdb/` (feature class `MapPLUTO_26v2_clipped`) |
| MTA Subway Stations                               | [39hk-dx4f](https://data.ny.gov/d/39hk-dx4f)                 | `02_MTA_Stations/MTA_Subway_Stations.csv` and `.geojson`     |
| MTA Subway Stations and Complexes                 | [5f5g-n3cz](https://data.ny.gov/d/5f5g-n3cz)                 | `03_MTA_Complexes/MTA_Subway_Complexes.csv` and `.geojson`   |
| NYC Borough Boundaries 26c                        | [gthc-hcne](https://data.cityofnewyork.us/d/gthc-hcne)       | `04_Borough_Boundaries/NYC_Borough_Boundaries_26c.geojson`   |
| MTA Subway Service Lines                          | [s692-irgq](https://data.ny.gov/d/s692-irgq)                 | `05_Subway_Service_Lines/MTA_Subway_Service_Lines.geojson`   |
| MTA static subway GTFS                            | [GTFS ZIP](https://rrgtfsfeeds.s3.amazonaws.com/gtfs_subway.zip) | `06_Subway_GTFS/gtfs_subway/` (extracted text files)         |
| LION street network                               | [NYC DCP LION](https://www.nyc.gov/content/planning/pages/resources/datasets/lion) | `07_LION/nyclion/lion.gdb/`                                  |
| MTA Subway Entrances and Exits: 2024              | [i9wp-a4ja](https://data.ny.gov/d/i9wp-a4ja)                 | `08_Subway_Entrances/MTA_Subway_Entrances.csv` and `.geojson` |

The LION and entrance datasets are supporting inputs rather than the basis of the Euclidean diversity measures, but the supplied Stage 01 processes them. The complexes GeoJSON is used to trigger conversion; its missing geometries are replaced using the official CSV coordinates. Keep the source CSV and GeoJSON together. Keep the GTFS archive as well as its extracted files if available.

Original archive checksums (SHA-256, from `outputs/quality_assessment/raw_file_inventory.csv`):

| Archive               | SHA-256                                                      |
| --------------------- | ------------------------------------------------------------ |
| MapPLUTO download ZIP | `c8bb1c07fd120095341cf388973a7e0e3b2b70d77d825c3156a540207ad4814c` |
| gtfs_subway.zip       | `acb122715bd90aeacf61f4559722ccf0b7de9c63317200a6dd7480246488f1e6` |
| LION download ZIP     | `9fdf0803d840009d2e25c98b48e3ddb28aa29cb38b9dfd82fe7de8db3b3dac31` |

The GTFS link and open-data portal exports may change. Exact replication requires the original archived snapshots, not simply the latest available data. The original GTFS selection report records service date 7 December 2026 and 45 matched stations. Retain the original inputs privately or distribute a versioned archive if permitted by the data providers. The inventory also includes individual raw-file hashes.

Supporting documentation: [PLUTO data dictionary](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf), [MapPLUTO metadata](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/meta_mappluto.pdf) and [PLUTO README](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_readme.pdf).

## Reproducing the analysis

1. Restore the raw data in the paths above. Work in a fresh copy of the project to avoid overwriting the archived outputs.
2. Open an ArcGIS Pro project containing at least one map. Open the notebooks using its Python kernel.
3. In the configuration cell of **each** notebook, set `ROOT = Path(r"D:\path\to\NYC-R-Line-Land-Use-Diversity")` to the actual repository root. Do not point it to `scripts/`. The code creates output folders and file geodatabases as required; a `.gdb` is not an ordinary empty folder.
4. Execute each notebook from the first cell to the last in the order below, reviewing warnings before continuing. Stage 04's optional ArcPy output may be run in the same environment. Existing outputs may be overwritten.
5. Compare regenerated results with the reference results and quality reports. Record any input version changes, manual geometry corrections, software differences and resulting deviations.

| Order | Notebook in `scripts/`                                  | Main outputs                                                 |
| ----- | ------------------------------------------------------- | ------------------------------------------------------------ |
| 01    | `Stage01_Data_Preparation_and_Quality_Assessment.ipynb` | Projected datasets, 45 station master records, corridor parcels, quality reports |
| 02    | `Stage02_GIS_Spatial_Analysis.ipynb`                    | Reclassification, buffers, rings, overlay and land-use composition tables |
| 03    | `Stage03_Statistical_and_Spatial_Analysis.ipynb`        | Diversity indices, paired changes, station rankings, spatial differentiation and annular cases |
| 04    | `Stage04_Extended_Analysis_and_Robustness.ipynb`        | Classification/index/threshold sensitivity and integrated robustness |
| 05    | `Stage05_Visualisation_and_Results_Export.ipynb`        | Final maps, figures, tables and spatial datasets             |

Stage 04's statistical computations can be repeated from the committed Stage 02–03 CSV outputs without ArcPy, provided the dependencies and paths remain intact; omit its optional spatial-output cell. Full Stage 05 map regeneration requires the spatial data and ArcPy. The exported results can be inspected without ArcGIS.

### Pre-release checks

The supplied notebooks have not been independently executed end to end in a clean ArcGIS Pro environment. Before marking this repository as a validated release:

- Resolve the Stage 05 `save_map()` signature mismatch: the initial helper takes `(fig, name)` while M02 and M03 pass `y=` before a later redefinition. Remove the unsupported early arguments or consolidate the compatible helper at the start, then rerun and compare.
- Review Stage 01 `data_quality_summary.csv` and `parcel_overlap_audit.csv`: the archived reports contain geometry warnings (including 18 corridor-parcel geometry issues), unknown land-use codes and potential overlapping parcel coverage. Record whether/how geometry issues were resolved on working copies, and any subsequent area checks. Do not silently remove source records or claim all warnings were resolved without evidence.
- Record exact software versions and verify all outputs against the submitted report. Preserve a frozen copy of the original data and reference results.

## Reference results

The following values are reported in `outputs/tables/final/22_key_findings.csv` and the project report:

| Indicator                                 | Reference |
| ----------------------------------------- | --------: |
| Initial stations                          |        45 |
| Baseline common stations                  |        41 |
| Mean normalised Shannon entropy (300 m)   |     0.644 |
| Mean normalised Shannon entropy (500 m)   |     0.698 |
| Mean normalised Shannon entropy (1,000 m) |     0.748 |
| Mean endpoint change                      |    +0.103 |
| Stations with positive endpoint change    |        31 |
| Spearman rank correlation (300–1,000 m)   |     0.268 |
| Endpoint top-ten Jaccard similarity       |     0.176 |
| Own-sample robustness scenarios           |        30 |
| Fixed robustness sample                   |        38 |

## Key outputs

- [Final station results](outputs/tables/final/22_final_station_results.csv)
- [Baseline common sample](outputs/tables/final/22_common_sample_results.csv)
- [Fixed-sample robustness](outputs/tables/final/22_fixed_sample_robustness.csv)
- [Integrated robustness scenarios](outputs/tables/final/22_integrated_robustness.csv)
- [Key findings](outputs/tables/final/22_key_findings.csv)
- [Research configuration](outputs/tables/final/22_research_configuration.json)
- [Quality assessment](outputs/quality_assessment/data_quality_summary.csv)
- [Raw file inventory](outputs/quality_assessment/raw_file_inventory.csv)
- [Final maps](outputs/maps/final/)
- [Final figures](outputs/figures/final/)

The original output inventory may list large locally generated files that are intentionally excluded from Git. In particular, the corridor-wide M11 SVG can be regenerated from Stage 05; the PNG provides a viewable alternative. All shapefile components must be kept together. Missing robustness values in exported shapefiles use `-9999` and must be interpreted with `robust_ok`; the file geodatabase retains NULL values.

## Data rights and citation

Original data remain subject to the terms of their respective providers. Cite NYC Department of City Planning and the Metropolitan Transportation Authority when reusing these datasets. The repository is a course research project; check the University's assessment and academic integrity requirements before making it public or uploading the submitted report. Add a code license only after confirming the applicable rights.

When citing the analysis, use the project title, author, year, repository URL and the release tag or commit corresponding to the submitted report.
