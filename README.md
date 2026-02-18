# Abbot Districts — Workforce & Earnings Analysis

## Overview

This notebook analyzes workforce and median earnings data across New Jersey's Abbott Districts — a set of low-income school districts designated for additional state funding. The analysis explores occupation-level labor market trends across multiple cities (including Camden, NJ) using ACS (American Community Survey) data spanning 2013–2022.

## Data

The dataset (`MasterFile for Abbot districts - Compiled Sheet.csv`) is loaded from Google Drive and contains ~1,384 records with the following key fields:

- **Occupation hierarchy** — Group, Subgroup, and Occupation (e.g., Management, Computer & Mathematical, Community & Social Service)
- **Geography** — City-level identifiers (e.g., Camden, NJ)
- **Year** — Annual observations from 2013 to 2022
- **Workforce by Occupation and Gender** — Worker counts with margin of error
- **Median Earnings / Median Earnings Prev** — Current and prior-year earnings
- **Workforce Growth / Median Earnings Growth** — Year-over-year percent change
- **ACS Occupation RCA** — Revealed Comparative Advantage index
- **Share** — Occupation's share of total workforce

## Setup

This notebook is designed to run in **Google Colab**. To get started:

1. Download the master data file as a CSV and upload it to your Google Drive.
2. Open the notebook in Colab and mount your Drive when prompted.
3. Update `file_path` in the data loading cell if your file location differs.

**Dependencies:** `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `tensorflow`

## Notebook Structure

1. **Imports** — Loads all required libraries for data processing, visualization, and ML.
2. **Data Loading** — Reads the CSV from Google Drive and previews the data.
3. **Exploratory Data Analysis** — Descriptive statistics, unique occupation/geography lists, and data cleaning.
4. **Feature Engineering** — Encodes geography and year fields numerically; handles missing values.
5. **Modeling**
   - **K-Nearest Neighbors (KNN)** — Used to predict median earnings; evaluated with MSE and R².
   - **Random Forest Regressor** — Primary predictive model for median earnings using workforce and earnings growth features.
6. **Visualization** — Plots actual vs. predicted earnings, and per-city earnings trends broken down by occupation subgroup.

## Key Features Used in Models

- `ID Subgroup`, `ID Occupation`, `ID Geography`
- `Workforce by Occupation and Gender`
- `Workforce Growth`, `Workforce Prev`
- `Median Earnings Growth`, `Median Earnings Prev`

## Notes

- The notebook suppresses warnings for cleaner output (`warnings.filterwarnings("ignore")`).
- Geography is label-encoded with a city-to-index mapping for use in ML models.
- Missing values are imputed with column means before modeling.
