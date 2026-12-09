# DMV Regional Bus Transit Connectivity Analysis

## Project Overview

This project evaluates geographic bus stop connectivity across 12 transit agencies serving Washington, D.C., Maryland, Virginia, and surrounding areas. It uses static General Transit Feed Specification (GTFS) data for scheduled bus service from November 16–22, 2026.

## Research Question

How does geographic connectivity vary among the 12 transit agencies based on the percentage of each agency’s bus stops within 400 meters of another agency’s bus stop?

## Tools

- Python and Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Folium and Branca

## Data Collection and Preparation

### 1. Inspect GTFS Archives

Locate the 12 GTFS ZIP files in `data/raw/` and inspect their contents. Python reads the files directly from the compressed archives.

### 2. Verify Agency Information

Review `agency.txt` to confirm that each feed represents the intended transit agency. Check service coverage to distinguish feeds such as MTA Commuter Bus from Baltimore-area local bus service.

### 3. Explore Route Types

Review `route_type` in `routes.txt` to identify the modes represented in the feeds. The stop selection uses trips linked to bus routes (`route_type = 3`).

### 4. Explore Bus Stop Records

Inspect stop names, IDs, coordinates, and `location_type`. Stop records with a value of `0`, an empty value, or an absent `location_type` field were treated as stops or platforms.

### 5. Check Stop References

Compare `stops.txt` with `stop_times.txt` to identify stops referenced by scheduled trips. This check also identifies stops listed in a feed that have no matching stop-time record.

### 6. Verify the Service Period

Review the service calendars across the 12 feeds and use **November 16–22, 2026** as the common analysis period.

### 7. Identify Active Services and Bus Stops

Use `calendar.txt` and `calendar_dates.txt` to determine which services operated during the study week. Match those services to scheduled bus trips and use `stop_times.txt` to identify the stops served by those trips.

### 8. Consolidate and Validate the Dataset

Combine the retained stops into one dataset with the agency name, stop ID, stop name, latitude, and longitude. Check for missing values, invalid coordinates, and duplicate agency–stop ID pairs. Review the geographic extent of each agency’s stops for unexpected coverage.

The final dataset contained **20,403 bus stop records** and was saved to `data/processed/dmv_bus_stops.csv`.

## Analysis

### 9. Find the Nearest Interagency Stop

Use **BallTree** to search for the closest stop operated by another agency. Use **Haversine distance** to measure geographic separation between stop coordinates. Record the nearest agency, nearest stop ID, and distance in meters for every retained stop.

### 10. Validate the Distance Calculations

Check the full output for missing distances, negative distances, and same-agency matches. All three checks returned zero.

#### Distance Validation Findings

Select two stops per agency, for a total of 24 stops. Calculate their nearest interagency distances directly using the Haversine formula and compare them with the BallTree results. All 24 distances agreed within the one-meter tolerance. The maximum absolute difference was approximately **3.64 × 10⁻¹² meters**.

### 11. Summarize Connectivity — Descriptive Analysis

Classify a stop as geographically connected when its nearest stop from another agency is 400 meters or less away. Calculate total, connected, and unconnected stop counts, connectivity percentages, and mean and median nearest distances by agency.

Across the region, **7,904 of 20,403 stops (38.74%)** met the threshold. CUE had the highest rate (**94.50%**) and TransIT had the lowest (**3.38%**), a difference of **91.12 percentage points**. The observed results supported the alternative hypothesis descriptively for the scheduled networks studied.

### 12. Compare Distance Thresholds — Diagnostic Analysis

Recalculate agency connectivity at 200, 400, and 800 meters using the same stop records. This shows how much the measured connectivity changes when the distance cutoff changes.

### 13. Compare Agency Pairs — Diagnostic Analysis

Build a directional matrix showing the percentage of stops in one agency that are within 400 meters of at least one stop in a specific second agency. For example, **90.00% of CUE stops** were near a WMATA stop, while **1.70% of WMATA stops** were near a CUE stop. Each direction uses the total stop count of its source agency.

## Visualizations and Interactive Map

### 14. Horizontal Bar Chart

Rank the agencies by their connectivity rates at 400 meters so readers can compare the networks directly.

### 15. Sensitivity Analysis Heatmap

Show each agency’s connectivity rate at 200, 400, and 800 meters to highlight how the results change across thresholds.

### 16. Distance Distribution Box Plot

Show the median, quartiles, and spread of nearest interagency distances by agency. A 400-meter reference line shows where those distances fall relative to the primary cutoff.

### 17. Interagency Connectivity Heatmap

Display the directional matrix as a heatmap so readers can identify nearby agency pairs and compare both directions.

### 18. Interactive Geographic Map

Use Folium to display published route geometry and bus stop locations on an OpenStreetMap basemap. Readers can toggle agency route layers and connected or unconnected stop layers. Stop tooltips show the stop name, agency, nearest agency, and distance. The map is saved to `data/processed/dmv_transit_explorer.html`.

## Interpretation

The project measures geographic proximity and helps planners identify candidate locations for transfer assessments. Evaluating whether passengers can use a connection requires additional information about walking routes, accessibility, and service schedules.