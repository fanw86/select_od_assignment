# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains R code for analyzing and selecting transit Origin-Destination (OD) data for Abu Dhabi, UAE.

## Development Commands

### Running R Scripts
```r
# Run from R console or RStudio
source("script_name.R")

# Run from command line
Rscript script_name.R
```

### Package Management
```r
# Install required packages
install.packages("package_name")

# Load packages
library(package_name)

# Common packages for OD analysis:
# - tidyverse (data manipulation and visualization)
# - sf (spatial data handling)
# - data.table (fast data processing)
# - ggplot2 (visualization)
# - leaflet (interactive maps)
```

## Project Structure

```
data/
├── raw/              # Pre-processed AFC data (git-ignored for privacy)
├── processed/        # Cleaned OD matrices and transformed datasets
└── output/           # Final analysis results

scripts/
├── 01_import/        # Data loading, validation, initial QC
├── 02_processing/    # OD matrix generation, filtering, selection
├── 03_analysis/      # Statistical analysis, pattern detection
└── 04_visualization/ # Map and chart generation

spatial_data/         # Shapefiles, GeoJSON for Abu Dhabi zones/network
figures/
├── maps/             # Spatial visualizations (flow maps, choropleths)
└── charts/           # Statistical plots (time series, distributions)
reports/              # Analysis outputs, summaries, reports
docs/                 # Methodology notes, data dictionaries
```

## Architecture

### Project Purpose
- Analyze transit Origin-Destination (OD) data for Abu Dhabi public transport system
- Select and filter relevant OD pairs for analysis
- Process spatial and temporal patterns in transit usage

### Typical Workflow
1. **Import** (`scripts/01_import/`): Load AFC data, validate fields, check completeness
2. **Process** (`scripts/02_processing/`): Generate OD matrices, apply spatial/temporal filters
3. **Analyze** (`scripts/03_analysis/`): Statistical analysis, identify patterns
4. **Visualize** (`scripts/04_visualization/`): Create maps and charts
5. **Export**: Save results to `data/output/` and figures to `figures/`

## Data Source

### AFC (Automated Fare Collection) Data
- Source: Pre-processed AFC data from Abu Dhabi transit system
- AFC data is derived from smart card/contactless payment transactions
- Data has already undergone initial cleaning and trip matching (tap-in/tap-out pairing)

### Typical AFC Data Fields
- Card/User ID (anonymized)
- Origin station/stop and boarding timestamp
- Destination station/stop and alighting timestamp
- Trip duration and distance
- Fare information
- Route/line information
- Day of week, time of day classifications

## Data Considerations

- OD matrices are aggregated from individual AFC trip records
- Abu Dhabi transit modes: Bus network, future metro expansion
- Coordinate system: Likely WGS84 (EPSG:4326) or Abu Dhabi local projection (check data metadata)
- Data privacy: AFC data should already be anonymized; maintain aggregation in outputs
- Temporal granularity: Consider peak/off-peak periods, weekday/weekend patterns
