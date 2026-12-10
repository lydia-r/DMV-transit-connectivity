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


[Open the interactive map](https://lydia-r.github.io/DMV-transit-connectivity/notebook/dmv_transit_explorer.html) · [View the analysis notebook](notebook/data_exploration_1.ipynb)

## Project Deliverables

| Deliverable | Location | Contents |
|---|---|---|
| Raw GTFS feeds | [`data/raw/`](data/raw/) | Original ZIP archives for the 12 transit agencies. |
| Consolidated bus stop dataset | [`dmv_bus_stops.csv`](data/processed/dmv_bus_stops.csv) | 20,403 retained stop records with agency, stop ID, stop name, latitude, and longitude. |
| Analysis notebook | [`data_exploration_1.ipynb`](notebook/data_exploration_1.ipynb) | Data preparation, quality checks, distance calculations, validation, summary tables, and visualization code. |
| Interactive geographic map | [Open the published map](https://lydia-r.github.io/DMV-transit-connectivity/notebook/dmv_transit_explorer.html) · [HTML source](notebook/dmv_transit_explorer.html) | Bus route layers, connected and unconnected stop layers, and stop details showing the nearest agency and distance. |
| Agency connectivity bar chart | [`agency_connectivity.png`](notebook/agency_connectivity.png) | Agency rankings by connectivity rate at the 400-meter threshold. |
| Distance distribution box plot | [`distance_distribution.png`](notebook/distance_distribution.png) | Medians, quartiles, and spread of nearest interagency distances, with a 400-meter reference line. |
| Sensitivity analysis heatmap | [`sensitivity_heatmap.png`](notebook/sensitivity_heatmap.png) | Agency connectivity rates at 200, 400, and 800 meters. |
| Interagency connectivity matrix | [`interagency_connectivity.png`](notebook/interagency_connectivity.png) | The percentage of stops in each source agency within 400 meters of a stop in each target agency. |
| Python dependencies | [`requirements.txt`](requirements.txt) | Packages needed to run the notebook. |

## Key Findings

![Horizontal bar chart comparing bus stop connectivity across 12 transit agencies](notebook/agency_connectivity.png)

**7,904 of 20,403 stops (38.74%)** were within 400 meters of another agency’s stop. CUE had the highest connectivity rate (**94.50%**) and TransIT had the lowest (**3.38%**), a difference of **91.12 percentage points**.

## Analysis Workflow

1. **Explore and prepare the GTFS data.** Inspect the ZIP archives, verify agency identities and bus routes, and review service calendars. Apply calendar exceptions and retain stops served by scheduled bus trips during the study week.
2. **Consolidate and check the dataset.** Combine stops across agencies and check for missing fields, invalid coordinates, and duplicate agency–stop ID pairs.
3. **Measure geographic proximity.** Use scikit-learn’s BallTree with the Haversine distance metric to find the nearest stop operated by another agency for each retained stop.
4. **Validate the calculations.** Check for missing or negative distances and same-agency matches. Compare BallTree results with direct Haversine calculations for two stops per agency. All **24 sampled distances** agreed within one meter.
5. **Summarize connectivity.** Count stops within and beyond 400 meters, calculate agency and regional connectivity rates, and compare mean and median nearest interagency distances.
6. **Compare thresholds and agency pairs.** Test sensitivity at 200, 400, and 800 meters and calculate directional connectivity for each agency pair.
7. **Visualize the results.** Use Matplotlib and Seaborn for charts and Folium with Branca for the interactive map and legend.

## Run Locally

1. Clone or download the repository.
2. From the project root, install the dependencies.

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Confirm the original GTFS ZIP archives are in `data/raw/`. Keep their agency-specific filenames and use the original feed snapshots to reproduce the study period.
4. Open `notebook/data_exploration_1.ipynb` and run the cells in order. Set the notebook’s working directory to `notebook/` so `../data/raw` resolves correctly.

## Interpretation

The results measure geographic proximity between bus stops. Planners can use the map and agency-pair matrix to identify candidate transfer locations for further review of walking routes, accessibility, and service schedules.
## Presentation website
[View the project presentation](https://lydia-r.github.io/DMV-transit-connectivity/)

