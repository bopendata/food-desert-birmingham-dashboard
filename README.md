# Food Accessibility Dashboard with Network Dataset Overlay

**Location:** Birmingham, Alabama; contextual coverage in Jefferson County and nearby areas  
**Temporal coverage:** Static accessibility assessment  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/food-desert-birmingham-dashboard/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize food accessibility across Birmingham, Alabama. It integrates residential parcels, selected food retailer locations, transportation networks and administrative boundaries to support exploratory accessibility assessment, urban planning and spatial equity research.

The indicator represents network-distance-based proximity to selected food retailers. It is not a measure of food insecurity, affordability, nutritional adequacy or an official USDA food desert designation. The dashboard and downloadable data retain the historical field names used in the original analysis.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
data/            Spatial data used by the dashboard
dataset/         Processed and downloadable data products
css/             Stylesheets
js/              JavaScript files
legend/          Map legend resources
webfonts/         Font resources
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/food-desert-birmingham-dashboard/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Residential parcels and representative parcel centroids
- Selected grocery and food retailer locations
- Road network and functional road classification
- Census blocks, census block groups, neighborhoods, community areas and City Council districts
- Birmingham municipal and county boundaries

## Data Sources

- Jefferson County parcel records and municipal GIS — residential parcel geometry, identifiers and land-use information.
- [City of Birmingham GIS mapping files](https://data.birminghamal.gov/dataset/gis-mapping-files), [FHWA functional classification guidance](https://www.fhwa.dot.gov/policyinformation/hpms/hfcccp.cfm) and ALDOT — local boundaries and classified roads.
- [OpenStreetMap](https://www.openstreetmap.org/) via [Overpass Turbo](https://overpass-turbo.eu/) and [OSMnx](https://osmnx.readthedocs.io/) — candidate food retailers and road network data.
- [U.S. Census Bureau TIGER/Line](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) — census geography.
- [Google Places API](https://developers.google.com/maps/documentation/places/web-service) and [Google Distance Matrix API](https://developers.google.com/maps/documentation/distance-matrix) — supplementary business matching and sampled route-distance comparison.

## Processed Datasets

| Product | Description / format |
| --- | --- |
| Residential parcels and centroids | Parcel-level analytical origins; polygon and point layers |
| Selected retailers | Retailer-location and matching attributes |
| Network-distance indicators | Nearest assigned selected retailer, distance in miles and parcel-level access category |
| Multi-scale summaries | Census blocks, block groups, neighborhoods, communities and Council districts |

Downloadable spatial data are available in [GeoJSON](dataset/01_Geospatial_Data/GeoJSON/), Shapefile and [GeoPackage](dataset/01_Geospatial_Data/GeoPackage/Birmingham_Food_Access.gpkg) formats, and tabular outputs in [CSV](dataset/02_Tabular_Data/CSV/) and [Excel](dataset/02_Tabular_Data/Excel/Food_Access_Data.xlsx). Simplified layers are provided for web use. Prefer full analytical products for GIS analysis and inspect each file's CRS, attributes and units; the historical routing workflow used EPSG:4326 for graph preparation.

The parcel, retailer and aggregated geography datasets provide complementary levels of analysis. Consult the technical documentation for the corresponding processing-stage inventories.

## Methodology Summary

Selected food retailer candidates were identified from OpenStreetMap categories such as supermarkets, grocery stores, fresh food retailers and markets. Google Places matching used name, address and proximity information.

Selected parcel polygons were represented by centroids and snapped, with retailer points, to nearest road-network nodes. OSMnx constructed a directed **driving** graph using a square extraction polygon extending beyond Birmingham's municipal boundary to retain nearby road connections. NetworkX Dijkstra searches from retailer nodes used road-edge lengths in meters as impedance, converted to miles for reporting. In a directed graph this search direction does not necessarily reproduce residential-to-retailer driving distances.

| Stored parcel-level access category | Distance threshold |
| --- | --- |
| Good Access | 0–0.5 mile |
| Moderate Access | More than 0.5 mile, up to and including 1 mile |
| Low Access | More than 1 mile |

Parcel-level results were summarized across five reporting geographies using QGIS spatial aggregation. Use the stored geographic indicators and field definitions in the accompanying documentation rather than applying a uniform threshold to all geographic scales.

A 50-parcel comparison with Google route distances to the previously assigned retailers reported a mean absolute difference of 0.1649 miles and RMSE of 0.2555 miles. This is a sampled cross-platform comparison, not independent confirmation of the nearest retailer or a citywide validation.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- The retained indicator is a distance-based proxy, not the [USDA Food Access Research Atlas](https://www.ers.usda.gov/data-products/food-access-research-atlas/) low-income and low-access classification.
- Driving-network distances do not represent walking, transit, travel time, household mobility, prices, food quality or personal exposure.
- Consult the technical documentation for the handling of unreachable origins and interpretation of the published aggregate indicators.
- Use the retailer matching attributes to assess identification and suitability for the intended analysis.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Retain attribution to [OpenStreetMap contributors and observe its applicable copyright and database licensing terms](https://www.openstreetmap.org/copyright). Check the [Google Maps Platform terms](https://cloud.google.com/maps-platform/terms) for any stored or derived Google attributes and comparisons before further redistribution. Confirm the applicable parcel, municipal GIS, FHWA/ALDOT and Census source terms.

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

**Versioning:** For reproducible use, record the Git commit or release associated with the data and software used, and cite the archived release identifier or DOI when applicable.

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930
