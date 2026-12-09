# DMV Regional Bus Transit Connectivity Analysis

## Project Overview
This project evaluates geographic bus transit connectivity
across 12 transit agencies in Washington, D.C., Maryland,
and Virginia using GTFS data.

## Research Question
How does geographic connectivity vary among the 12 bus
transit agencies based on the proportion of bus stops
located within 400 meters of another agency's bus stop?

## Tools
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Folium
- Jupyter Notebook



## 1. Data Collection and Exploration

This section identifies and inspects the GTFS datasets
collected from 12 bus transit agencies across the DMV region.

## 3. Agency Data Exploration

Identify the transit agencies represented in each GTFS
dataset and verify their agency information.

## 4. Route Type Exploration

Identify transportation modes in each GTFS dataset
to ensure the analysis focuses exclusively on bus services.
### Route Type Validation

All 12 GTFS datasets contain exclusively bus routes
(route_type = 3). Therefore, no routes were excluded
based on transportation mode.

## 5. Bus Stop Data Exploration

Inspect the stop records, available columns, and geographic
coordinates for each transit agency.

### Stop Location Type Findings

All 12 GTFS datasets contain stop records with a location
type of 0, missing values, or an unavailable location_type
column.

According to the GTFS specification, an empty location_type
defaults to a stop or platform. Therefore, no records
were excluded based on location type.
## 7. Bus Stop Service Validation

Verify whether the listed bus stops are referenced
by scheduled trips in each GTFS dataset.

### Bus Stop Service Validation Findings

Of the 23,904 original stop records, 39 were not
referenced in stop_times.txt.

These include one Fairfax Connector stop and 38
Frederick County TransIT stops.

These records will be excluded during data cleaning,
leaving 23,865 referenced stop records before
additional quality checks.

## 8. Service Period Validation

Inspect the scheduled service date ranges of each
GTFS dataset to evaluate temporal consistency.

### Service Period Validation Findings

All 12 GTFS datasets have overlapping regular service
date ranges between November 15, 2026, and January 9, 2027.

The selected analysis period is November 16–22, 2026,
representing a complete week of scheduled bus services.

Calendar exceptions will be applied to verify active
services during the selected period.

## 9. Active Service Identification

Identify scheduled services operating during the
selected analysis period and apply calendar exceptions.

## 10. Active Bus Stop Identification

Identify bus stops served by scheduled trips during
the selected analysis period.

## 11. Data Consolidation

Combine bus stops served during the selected analysis
period into a single regional transit dataset.

## 12. Data Quality Assessment

Identify missing values, duplicate stop identifiers,
and invalid geographic coordinates before performing
the connectivity analysis.

## 13. Geographic Coverage Validation

Examine the geographic boundaries of each transit
agency to identify stops outside the study region.

## 15. Save the Cleaned Dataset

Save the validated and consolidated bus stop dataset
for regional geospatial connectivity analysis.

# Analysis 

We are now beginning the main analysis of your research project.

Our objective is to calculate the distance from each of the 20,403 bus stops to the nearest bus stop belonging to a different transit agency.
1. Understand the method
We will use two techniques:
- Haversine formula: Calculates geographic distance using latitude and longitude.
- BallTree: Efficiently searches for the nearest geographic location.

2. Nearest-Neighbor Geospatial Analysis

Calculate the geographic distance from each bus stop
to the nearest bus stop belonging to a different
transit agency using the BallTree algorithm and
Haversine distance metric.

3. Geospatial Analysis Validation

Validate the completeness and accuracy of the
nearest-neighbor analysis before calculating
regional connectivity rates.

### Distance Validation Findings

A stratified random sample of 24 bus stops, consisting
of two stops from each transit agency, was validated
using direct Haversine distance calculations.

All 24 sampled distances satisfied the predefined
one-meter error tolerance. The maximum observed error
was approximately 3.64 × 10⁻¹² meters.

These results support the computational accuracy
of the nearest-neighbor analysis.

4. Regional Bus Stop Connectivity Analysis

Calculate the proportion of bus stops located within
400 meters of another transit agency's bus stop.

5. Hypothesis Evaluation

Evaluate differences in geographic connectivity
among the 12 transit agencies using descriptive
statistics and comparative analysis.