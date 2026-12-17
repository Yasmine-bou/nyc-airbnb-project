# NYC Airbnb: Sharing Economy or Professional Rental Market?

**Social Data Analysis and Visualization — Technical University of Denmark (DTU)**

## Overview

This project investigates whether Airbnb in New York City still reflects its original sharing economy model or increasingly operates as a professional rental market.

Using listing-level data from Inside Airbnb, we analyze host behavior, market concentration, room types, rental availability and geographical distributions to identify patterns of professionalization.

## Dataset

The dataset represents a snapshot of Airbnb activity in New York City in early 2026:

- 36,418 listings.
- 21,448 unique hosts.
- Five boroughs: Manhattan, Brooklyn, Queens, Bronx and Staten Island.
- Listing-level geographical and behavioral information.

**Data source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/)

## Implemented Methods

### Data Preprocessing

- Feature selection and missing-value handling.
- Listing-level and host-level data aggregation.
- Feature engineering and construction of behavioral indicators.
- Preparation and export of analysis-ready datasets.

### Host Behavior and Market Concentration

- Host categorization based on the number of listings managed.
- Analysis of listing concentration across hosts.
- Comparison of room types across host categories.
- Analysis of yearly availability and minimum-stay requirements.
- Construction of guest turnover proxies based on minimum-night restrictions.

### Geospatial Analysis

- Analysis of Airbnb listing distributions across NYC boroughs.
- Comparison of host professionalization across geographical areas.
- Interactive geographical visualization using Plotly.
- Spatial density analysis using Folium heatmaps.

### Data Visualization and Storytelling

- Interactive histograms, bar charts and box plots.
- Comparative visualizations of host behavior.
- Interactive geographical maps.
- HTML-based visual narrative combining statistical evidence with explanatory storytelling.

## Key Findings

- Approximately 83.6% of hosts manage a single listing.
- Around 16.4% of hosts manage multiple listings.
- Approximately 3% of hosts manage at least five listings.
- Multi-listing hosts tend to exhibit higher availability and are more likely to operate entire-home rentals.
- Listings managed by large hosts are geographically concentrated in Manhattan and parts of Brooklyn.
- Approximately 85.2% of listings have minimum-stay requirements of at least 30 nights.

These findings suggest that Airbnb in NYC operates as a hybrid system, combining casual home-sharing with more professionalized rental activity.

## My Contributions

- Data cleaning and preprocessing.
- Exploratory data analysis and feature engineering.
- Analysis of host behavior and geographical patterns.
- Interactive data visualization using Python and Plotly.
- Interpretation and communication of analytical findings.

## Selected Visualizations

### Host Listing Distribution

![Host listing distribution](figures/host_histogram.png)

### Room Types by Host Category

![Room types by host category](figures/room_types_by_host.png)

### Availability by Host Category

![Availability by host category](figures/availability_by_host.png)

## Technologies

Python, Pandas, NumPy, Plotly, Folium, Jupyter Notebook, HTML.

## Repository Structure

```text
nyc-airbnb-market-analysis/
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_analysis.ipynb
├── data/
│   ├── raw/
│   └── processed/
├── figures/
├── assignment.html
└── README.md
```

## Reproducing the Analysis

1. Download the NYC listings dataset from Inside Airbnb.
2. Place the dataset in `data/raw/listings.csv`.
3. Install the required Python libraries.
4. Run `01_data_cleaning.ipynb`.
5. Run `02_analysis.ipynb`.

## Limitations

Professional hosting is inferred through behavioral proxies rather than directly observed business classifications. Listing availability does not necessarily reflect actual bookings.

Pricing analysis is excluded because the price variable was unusable in the available dataset. Additionally, the cross-sectional nature of the data limits conclusions about changes over time.

## Contributors

- Yasmine Bouattour
- Karen Daniela Villamizar
- Tobias Nicolai Frederiksen

Completed as part of the Social Data Analysis and Visualization course at DTU.
