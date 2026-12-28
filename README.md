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
webfonts/        Font resources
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
- [Google Places API](https://developers.google.com/maps/documentation/places/web-service) — supplementary retailer identification and business matching.

## Processed Datasets

| Product | Description / format |
| --- | --- |
| Residential parcels and centroids | 67,409 residential origin records; polygon and point layers |
| Selected retailers | 98 final routing destinations; retailer-location and matching attributes |
| Network-distance indicators | Nearest assigned selected retailer, distance in miles and parcel-level access category |
| Multi-scale summaries | Census blocks, block groups, neighborhoods, communities and Council districts |

Downloadable spatial data are available in [GeoJSON](dataset/01_Geospatial_Data/GeoJSON/), Shapefile and [GeoPackage](dataset/01_Geospatial_Data/GeoPackage/Birmingham_Food_Access.gpkg) formats, and tabular outputs in [CSV](dataset/02_Tabular_Data/CSV/) and [Excel](dataset/02_Tabular_Data/Excel/Food_Access_Data.xlsx). Simplified layers are provided for web use. Prefer full analytical products for GIS analysis and inspect each file's CRS, attributes and units; the routing workflow used EPSG:4326 for graph preparation.

The parcel, retailer and aggregated geography datasets provide complementary levels of analysis. The final published accessibility analysis uses **67,409 residential origin records and 98 selected food retailer destinations**. Earlier workflow documentation reported 67,418 residential origins and an earlier-stage inventory of 134 retailers; these figures differ from the final analytical inventory. Consult the technical documentation for the corresponding inventories.

## Methodology Summary

Selected food retailer candidates were identified from OpenStreetMap categories such as supermarkets, grocery stores, fresh food retailers and markets. Google Places matching used name, address and proximity information.

Selected parcel polygons are represented by centroids and snapped, with retailer points, to nearest road-network nodes. The routing workflow uses OSMnx to construct a directed **driving** graph within a square extraction polygon extending beyond Birmingham's municipal boundary to retain nearby road connections. NetworkX Dijkstra searches use road-edge lengths in meters as impedance; calculated distances are converted to miles for reporting. Off-network distances between locations and their snapped nodes are excluded.

The published residential-to-retailer distances were generated using Dijkstra searches from the 98 final retailer destinations on the reversed directed network. Reversing the graph preserves edge lengths and yields the corresponding residential-to-retailer distances on the original directed network, respecting one-way restrictions. Each residential location is assigned to its nearest reachable selected food retailer based on minimum network distance.

| Parcel-level access category (`food_access`) | Distance threshold / condition | Binary indicator (`food_desert`) |
| --- | --- | --- |
| Good Access | 0–0.5 mile, inclusive | False |
| Moderate Access | More than 0.5 mile, up to and including 1 mile | False |
| Low Access | More than 1 mile (finite) | True |
| Unreachable | No directed route to an eligible retailer | True |
| Missing / Invalid | Missing or invalid routing input or distance | Null |

Non-finite distances are represented as null in interchange formats, with the access category retained. Unreachable origins contribute to the binary low-or-unreachable access indicator, while invalid records are distinguished from unreachable records.

Parcel-level results are summarized across five reporting geographies using QGIS spatial aggregation: Census blocks, Census block groups, neighborhoods, community areas and City Council districts. Distance summary statistics use finite network distances only, while binary low-access summaries include unreachable origins. Use the stored geographic indicators and field definitions in the accompanying documentation rather than applying a uniform threshold to all geographic scales.

### Computational Verification and Data Quality

The documented verification procedure compares reversed-graph shortest-path results with conventional origin-based Dijkstra searches on the original directed network. It specifies a random sample of up to 50 valid residential origins (random seed 42), including unreachable origins in the sampling frame. Reference distances are calculated to all eligible retailer nodes to check minimum route distance, reachability, retailer assignment (allowing ties) and the resulting access classification.

Inspection of the published parcel data found 67,409 finite network-distance records, ranging from 0 to 17.016 miles (mean 1.454 miles; median 1.374 miles). The 98 final retailer records include 86 confirmed and 12 uncertain heuristic matches, with 97 distinct Google Place IDs. These data-content checks do not establish independent validation of retailer completeness, network coverage or actual travel behavior.

Additional documented checks cover valid network nodes and edge lengths, distance and threshold consistency, residential counts, spatial aggregation and consistency across distributed formats. Refer to Section 7 of the technical documentation for the verification procedure and applicable quality checks.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- The retained indicator is a distance-based proxy, not the [USDA Food Access Research Atlas](https://www.ers.usda.gov/data-products/food-access-research-atlas/) low-income and low-access classification.
- Driving-network distances do not represent walking, transit, travel time, household mobility, prices, food quality or personal exposure.
- Consult the technical documentation for the handling of unreachable and invalid origins, finite-distance summaries and interpretation of the published aggregate indicators.
- Use the retailer matching attributes to assess identification and suitability for the intended analysis.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Retain attribution to [OpenStreetMap contributors and observe its applicable copyright and database licensing terms](https://www.openstreetmap.org/copyright). Check the [Google Maps Platform terms](https://cloud.google.com/maps-platform/terms) for any stored or derived Google Places attributes before further redistribution. Confirm the applicable parcel, municipal GIS, FHWA/ALDOT and Census source terms.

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
