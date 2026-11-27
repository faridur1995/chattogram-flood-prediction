# Flood Prediction for the Chattogram City Corporation Area

A GIS study of how much drainage Chattogram needs after a single uniform rainfall event, using the **Unit Hydrograph** method.

This repository is a **summary** of an undergraduate thesis (URP400), Department of Urban and Regional Planning, Chittagong University of Engineering and Technology (CUET), Bangladesh. It does not contain the thesis data.

## Authors

This was a two-person group thesis, carried out together over about eight to nine months.

- Md. Faridur Rahman
- Uzzal Hossen

## Research question

Chattogram suffers repeated waterlogging, and moderate to heavy rainfall can flood much of the city. The thesis asks how much drainage the city would need after a single uniform rainfall event (1 mm or 1 inch) over the Chattogram City Corporation (CCC) area.

## Data and software

- Elevation: USGS SRTM 1 arc-second (30 m) data, combined with recently identified waterbody data
- Software: ArcGIS Pro for all spatial analysis

## Method

1. Prepare the elevation model: identify sinks and fill them
2. Delineate watersheds from flow direction, flow accumulation and pour points
3. Build a slope-area and flow-velocity raster for each flood-affected watershed
4. Create weight grids, flow-time rasters and isochrone zones
5. Build and plot the unit hydrograph for each watershed

## Watersheds analysed

Kalurghat, Bakalia, Chittagong Port, Kattali-1 and Kattali-2, with stream-order analysis for each.

## Report

The full report is 83 pages, with chapters on introduction, literature review, study area profile, methodology, data analysis, and conclusions and recommendations. It is available on Academia.edu as "Prediction of Flood for Chattogram City Corporation".

## Cite as

Rahman, Md. F., and Hossen, U. *Prediction of Flood for Chattogram City Corporation Area using Unit Hydrograph.* Undergraduate thesis, Chittagong University of Engineering and Technology (CUET), Chattogram, Bangladesh.

## More

Research and writing portfolio: [sites.google.com/view/faridur-rahman-research](https://sites.google.com/view/faridur-rahman-research)
