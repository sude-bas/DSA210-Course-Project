# Beyond Distance 📸

### Does geographical distance or destination novelty better explain my photo-taking behavior?

**DSA 210 Course Project | 2026**

5,586 photos · 349 days · 11 trips

[**View Project Presentation (PDF)**](./00_Project_Presentation.pdf)

---

## 1. Motivation

Does a camera come out because a place is far, or because it is new?

I initially expected to take more photos as I traveled farther from home. The data seemed to support this expectation, until one destination stood out: Hamburg.

Despite being approximately 2,007 km from home, my 53-day stay in Hamburg averaged only 12.8 photos per day. London, approximately 2,522 km away, averaged 316 photos per day.

The difference introduced a new perspective: Hamburg was a familiar destination, while London was a first-time experience.

This observation shifted the focus of my research from geographical distance to destination novelty.

## 2. Dataset

The dataset was collected from my personal iPhone photo library using Apple Shortcuts. Photo metadata included timestamps, GPS coordinates, device information and favorite status.

| Dataset Overview | Value |
|---|---:|
| Original records | 7,337 |
| Photos after cleaning | 5,586 |
| Observation days | 349 |
| Non-travel days | 255 |
| Familiar destination days | 72 |
| New destination days | 22 |
| Total trips | 11 |

### Data Preparation

- Excluded 1,751 likely imported or received images based on available metadata.
- Retained 263 photos with missing GPS information for photo counts, but excluded them from distance calculations.
- Preserved repeated timestamps and locations, as taking multiple photos is part of the behavior being studied.
- Included days without photos as zero-photo days.
- Calculated geographical distance using the Haversine formula.
- Aggregated photo-level data into daily observations.
- Classified destinations as Non-travel, Familiar or New based on personal travel history.

**Data privacy:** The original photo metadata and personal GPS coordinates are not publicly shared. Instead, `daily_analysis_data.csv` contains the aggregated daily data used for statistical analysis and modeling.

## 3. Research Question & Hypothesis

**Research question:** Does geographical distance or destination novelty better explain my photo-taking behavior?

- **H₀:** Daily photo counts do not differ between new and familiar destinations.
- **H₁:** Daily photo counts are higher at new destinations than at familiar destinations.

The relationship between distance and photo-taking behavior was also investigated to compare the two potential explanations.

## 4. Methodology

The analysis was conducted in Python using five Jupyter notebooks.

- **Exploratory Data Analysis:** Identifying patterns in daily photo counts, travel behavior and geographical distance.
- **Mann–Whitney U Test:** Comparing photo counts between destination categories without assuming normality.
- **Spearman Correlation:** Examining the relationship between geographical distance and daily photo counts.
- **Robustness Check:** Repeating the novelty comparison at the trip level to account for dependencies between days within the same trip.
- **Predictive Modeling:** Comparing distance-only, novelty-only and combined linear regression models against a simple baseline using leave-one-trip-out cross-validation.

## 5. Key Findings

| Analysis | Result | P-value |
|---|---|---:|
| Travel vs. Non-travel | Median: 7.5 vs. 2 photos/day | < 0.001 |
| New vs. Familiar | Median: 75.5 vs. 5 photos/day | < 0.001 |
| Trip-level novelty comparison | Significant difference | 0.026 |
| Distance — all eligible days | Spearman ρ = 0.336 | < 0.001 |
| Distance — travel days only | Spearman ρ = 0.158 | 0.081 |

### Travel changes photo-taking behavior

Daily photo counts were significantly higher during travel than during non-travel periods.

### Novelty reveals a stronger contrast

The median daily photo count at new destinations was approximately 15 times that at familiar destinations. This difference remained statistically significant when the analysis was repeated at the trip level.

### Distance does not tell the whole story

Although geographical distance showed a significant positive correlation with photo counts across all eligible days, this relationship became weaker and statistically insignificant when only travel days were considered.

## 6. Predictive Modeling

To investigate whether these patterns could predict photo-taking behavior on an unseen trip, three linear regression models were evaluated:

- Distance Only
- Novelty Only
- Distance + Novelty

Each trip was held out in turn while the models were trained on the remaining trips. Performance was measured using Mean Absolute Error (MAE), with a simple average prediction as the baseline.

The models demonstrated limited generalization across trips. Combining distance and novelty did not consistently improve predictive performance, suggesting that other factors also influence photo-taking behavior.

Statistical differences between destination categories do not necessarily translate into accurate predictions for individual trips.

## 7. Limitations

- The dataset represents one person over one year.
- The number of independent trips is limited.
- Trip duration, activities and travel companions may influence photo counts.
- Imported images were identified through metadata-based assumptions.
- The novelty hypothesis emerged during exploratory analysis of the same dataset.
- The observed relationships do not establish causality.

## 8. Conclusion

Destination novelty showed a substantial association with my photo-taking behavior, while geographical distance alone provided an incomplete explanation.

However, the predictive results suggest that neither factor is sufficient to explain the full variability across trips. The independent contribution of novelty cannot be conclusively separated from distance and other travel characteristics.

**What makes a place worth photographing may be less about how far away it is and more about how unfamiliar it feels.**

## 9. Repository Structure

| File | Description |
|---|---|
| `00_Project_Presentation.pdf` | Final project presentation |
| `01_data_preparation.ipynb` | Data collection and cleaning |
| `02_feature_engineering.ipynb` | Distance calculation and daily aggregation |
| `03_exploratory_data_analysis.ipynb` | Data visualization and pattern discovery |
| `04_hypothesis_testing.ipynb` | Statistical tests and robustness checks |
| `05_modeling.ipynb` | Predictive modeling and evaluation |
| `daily_analysis_data.csv` | Aggregated daily dataset |

The notebooks document the complete analytical workflow. Due to privacy restrictions, the initial data preparation and feature engineering steps cannot be fully reproduced without the original photo metadata.

## 10. Tools & Libraries

Python · Jupyter Notebook · Apple Shortcuts · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Scikit-learn

---

*DSA 210 — Course Project, 2026*
