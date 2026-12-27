# DSA210-Course-Project
# Photo-Taking Behavior Analysis

## Project Objective
This project aims to investigate the relationship between distance from home and photo-taking frequency.

## Data Collection
Photo metadata is collected using Apple Shortcuts. The collected data includes:
- Date taken
- Latitude
- Longitude
- Device model

## Current Progress - December 17, 2026
- Research question defined.
- Photo metadata extraction shortcut developed.
- Data collection completed.

## Next Steps
- Clean and preprocess the dataset.
- Calculate distances from home.
- Perform exploratory data analysis and statistical analysis.


## Progress Update – December 19, 2026

### Data Preparation

- Used Python and Pandas in JupyterLab.
- Combined 14 CSV files into a dataset of 7,337 photo records.
- Standardized dates, corrected data types, and handled missing values.
- Checked geographical coordinates, device models, and duplicate records.
- Saved the cleaned dataset as `combined_photo_data.csv`.

### Next Steps

- Calculate distance from home.
- Perform exploratory data analysis and statistical analysis.


## Progress Update – December 25, 2026

### Feature Engineering

- Calculated distance from home using the Haversine formula.
- Excluded 1,751 records with neither device model nor GPS information, as they were likely externally sourced images (e.g., received via WhatsApp).
- Manually classified destinations as New or Familiar based on personal travel history.
- Classified observation days as Home, Familiar, or New.
- Prepared the final dataset of 5,586 photo records.
- Created a daily analysis dataset covering 349 days.

### Next Steps

- Perform exploratory data analysis.


## Progress Update – December 27, 2026

### Exploratory Data Analysis

- Analyzed daily, monthly, and trip-level photography patterns.
- Compared photography activity in new and familiar destinations.
- Examined the relationship between geographical distance and daily photo counts.
- Created visualizations and calculated Spearman correlation.

### Next Steps

- Test differences between new and familiar destinations using the Mann-Whitney U test.
- Evaluate the statistical significance of Spearman correlation.
- Conduct robustness checks.
