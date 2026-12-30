<!--
CHECKLIST FOR THIS PAGE
- [ ] Add the cover image: docs/assets/images/project10_cover.png
- [ ] Export a PNG of each map (same name as the PDF) into docs/assets/maps/ (for display on the page)
- [ ] Put the two Kepler HTML maps (navettes_hk.html, transports_hk.html) into docs/assets/maps/
- [ ] Put the PDFs and transports.mp4 into docs/assets/documents/
- [ ] Fill the [brackets] in the income analysis section
- [ ] Add a card for this project on docs/projects/index.md
- [ ] Add a nav entry in mkdocs.yml
-->

# Reading Hong Kong Through Data

![Reading Hong Kong Through Data](../assets/images/project10_cover.png)

## Overview

This exploratory atlas maps how people live, work and move across Hong Kong, combining census data, satellite imagery and public transport schedules. Each map answers a simple question about the territory, from where its 7.4 million residents live to how the bus network pulses during the morning peak. The project is also a way to put into practice the readings I have done on Chinese and Hong Kong urbanisation, using open data and reproducible methods.

**Study Area:** Hong Kong SAR (territory, district and census-unit scales), with the Greater Bay Area as regional context  
**Duration:** December 2026 – ongoing  
**Role:** Solo project  
**Status:** In progress

---

## Interactive Maps

### Commuting flows between districts

Each arc links a district of residence (blue end) to a workplace (orange end): one of the 9 urban districts or one of the 13 new town areas. Arc width is proportional to the number of workers. Hover over an arc to see the flow.

<iframe src="/assets/maps/navettes_hk.html" width="100%" height="600" style="border:none; border-radius:8px;"></iframe>

*Source: C&SD, 2021 Population Census (Interactive Data Dissemination Service). Excludes workers with no fixed place of work or working outside Hong Kong.*

[Download the map (PDF)](../assets/documents/HK_commuting.pdf){ .md-button download }

### Public transport during the morning peak

Every bus, minibus, tram and ferry on the road between 7:00 and 9:00 on a typical weekday, rebuilt from the official timetables. Press play to watch the network fill up as the peak builds.

<iframe src="/assets/maps/transports_hk.html" width="100%" height="600" style="border:none; border-radius:8px;"></iframe>

*Source: Transport Department, Headway information of public transport services (GTFS), DATA.GOV.HK. Simulated from scheduled frequencies, with straight lines between stops.*

<video controls width="100%" src="/assets/documents/transports.mp4"></video>

[Download the video (MP4)](../assets/documents/transports.mp4){ .md-button download }

---

## Map Gallery

Click on any map to open it in full screen.

### Where people live

![Population by H3 hexagon, 2021](../assets/maps/carte_population_H3_finale.png)

Resident population of 2021 redistributed onto a grid of H3 hexagons (about 0.74 km² each), which makes every cell comparable regardless of administrative boundaries.

[Download (PDF)](../assets/documents/carte_population_H3_finale.pdf){ .md-button download }

![Population by H3 hexagon, 3D view](../assets/maps/population_3D.png)

The same data in 3D, where the height of each hexagon follows its population.

[Download the 3D view (PDF)](../assets/documents/population_3D.pdf){ .md-button download }

### Hong Kong at night

![Night-time lights in the Greater Bay Area, 2023](../assets/maps/light_finale.png)

Annual night-time light radiance in 2023 across the Greater Bay Area, which places Hong Kong within the wider urban region of the Pearl River Delta.

[Download (PDF)](../assets/documents/light_finale.pdf){ .md-button download }

---

## Spatial Analysis of Household Income

[One or two sentences: the question — are household incomes clustered in pockets or randomly distributed? — and what the analysis shows.]

![Household income analysis poster](../assets/maps/poster_stats_HK.png)

[Download the poster (PDF)](../assets/documents/poster_stats_HK.pdf){ .md-button .md-button--primary download }

---

## Methods & Tools

**Data Sources**

- Census and Statistics Department, *2021 Population Census* (Large Subunit Groups, District Council districts, New Towns), CSDI Portal and Interactive Data Dissemination Service
- Transport Department, *Headway information of public transport services* (GTFS), DATA.GOV.HK
- Earth Observation Group, Payne Institute (Colorado School of Mines), *VIIRS Nighttime Day/Night Annual Band Composites V2.2*, via Google Earth Engine
- Basemaps and place names © OpenStreetMap contributors, © CARTO

**Processing Steps**

1. **Population grid:** the population of the 1,746 census units was transferred onto H3 hexagons at resolution 8 by areal weighting, and the total was checked against the census (7,411,945 residents).
2. **Night lights:** the 2023 VIIRS annual composite (average_masked band, ~460 m) was extracted for the Greater Bay Area, then displayed with a linear greyscale stretch of 0–60 nW/cm²/sr.
3. **Commuting flows:** the census origin–destination table was cleaned in pandas, district and new town centroids were computed in a metric projection (HK 1980 Grid), and the 396 flows were mapped as arcs.
4. **Public transport:** weekday trips were selected from the GTFS feed, intermediate stop times were interpolated along the distance travelled, every departure was rebuilt from the scheduled frequencies, and the runs were cut to the 7:00–9:00 window.
5. **Layout:** final maps were refined in Illustrator and assembled in InDesign.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Python (pandas, GeoPandas, h3) | Data cleaning, spatial joins, H3 aggregation |
| esda (PySAL) | Spatial autocorrelation: Moran's I and LISA clusters |
| Google Earth Engine | Night-time light extraction |
| Kepler.gl | H3, flow and animated trip maps; interactive exports |
| QGIS | Raster styling and map checks |
| Illustrator / InDesign | Map finishing and poster layout |

---

## Key Findings

- Half of Hong Kong's population lives in just 77 hexagons, 3.7 % of the inhabited grid cells, with peak densities close to 120,000 residents per km².
- Almost half of the inhabited cells hold fewer than 100 people: the country parks keep most of the territory free of development, so the city is compact by planning choice as much as by topography.
- Commuting still converges on the urban core: about 35,700 Sai Kung residents work in Kwun Tong, and only around 23,000 of Yuen Long's 332,000 working residents work in Yuen Long New Town itself.
- During the morning peak, the number of public transport vehicles on the road rises from about 4,500 at 7:00 to 6,100 at 8:00.

---

## Downloads

[Population map (PDF)](../assets/documents/carte_population_H3_finale.pdf){ .md-button download }
[Population map, 3D (PDF)](../assets/documents/population_3D.pdf){ .md-button download }
[Night lights map (PDF)](../assets/documents/light_finale.pdf){ .md-button download }
[Commuting map (PDF)](../assets/documents/HK_commuting.pdf){ .md-button download }
[Transport animation (MP4)](../assets/documents/transports.mp4){ .md-button download }
[Income analysis poster (PDF)](../assets/documents/poster_stats_HK.pdf){ .md-button .md-button--primary download }
