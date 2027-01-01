
# Beyond Distance

### Does geographical distance or destination novelty better explain my photo-taking behavior?

**DSA 210 – Data Science Project | 2026–2027**

---

## 1. Project Motivation

Photographs are more than visual memories. They also provide information about where we go, what we experience, and which moments we find worth capturing.

As someone who frequently travels and takes photographs, I wanted to investigate whether my photography behavior follows identifiable patterns.

The initial motivation was to understand whether travelling farther from home leads to taking more photographs. However, exploratory data analysis revealed an interesting exception: Hamburg, despite being a geographically distant destination, was associated with relatively low daily photo counts.

Having previously visited Hamburg, I began to question whether geographical distance was the most relevant factor.

This observation introduced a new perspective: perhaps the novelty of a destination matters more than its distance.

The project therefore evolved from a distance-based investigation into a broader comparison of geographical distance and destination novelty.

## 2. Research Question

**Does geographical distance or destination novelty better explain my photo-taking behavior?**

The project investigates three related questions:

- Do I take more photographs while travelling than during my everyday routine?
- Are geographically distant destinations associated with higher daily photo counts?
- Do I take more photographs when visiting a destination for the first time?

The primary objective is to investigate the relationship between destination novelty and photography frequency, while geographical distance serves as an alternative explanatory factor.

## 3. Data Collection

### 3.1 Data Source

The dataset was constructed using metadata exported from my personal iPhone photo library.

The observation period covers January 2 to December 16, 2026.

Only photographs were included because the objective was to investigate photography behavior rather than video recording or general media consumption.

The metadata was exported into separate CSV files and subsequently combined into a single dataset.

The original dataset contained 7,337 photograph records.

### 3.2 Original Variables

| Variable | Description |
|---|---|
| Date | Photograph capture date and time |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |
| Device_Model | Available device model information |
| Is_Favorite | Whether the photograph was marked as a favorite |

Geographical coordinates were exported together with photograph metadata, allowing distance-based analysis without requiring manual location entry for every photograph.

## 4. Data Preparation and Cleaning

### 4.1 Metadata Standardization

Several preprocessing steps were performed before the analysis:

- Combined individual CSV files into a single dataset.
- Converted Turkish month abbreviations into numerical month values.
- Converted timestamps into a standardized datetime format.
- Sorted photographs chronologically.
- Replaced empty and whitespace-only values with missing values.
- Converted latitude and longitude into numerical variables.
- Checked geographical coordinate ranges.
- Examined invalid and zero coordinates.
- Standardized device model information.
- Standardized the favorite-status variable.

No invalid geographical coordinates or coordinate pairs equal to (0, 0) were identified.

### 4.2 Identifying WhatsApp and Other Imported Images

One of the main challenges was distinguishing photographs representing my own photography behavior from images received or saved through external sources, such as WhatsApp.

Including externally received images could artificially increase daily photo counts without reflecting actual photography activity.

However, removing every photograph without GPS information would also exclude valid photographs.

Similarly, restricting the dataset to photographs associated with my own iPhone model could exclude relevant photographs taken with other devices or transferred through AirDrop.

Therefore, neither missing GPS information nor a different device model was considered sufficient evidence for exclusion on its own.

Instead, photographs were identified as potentially imported when both of the following conditions were satisfied:

- Device model information was missing.
- Latitude information was missing.

The filtering rule was implemented using the following logic:

```python
suspected_imports = (
    df["Device_Model"].isna()
    & df["Latitude"].isna()
)

clean_data = df[~suspected_imports]
```

Before applying the filtering rule, a reproducible random sample of 20 flagged records was selected using `random_state=1` for manual inspection in the original photo library.

A total of 1,751 potentially imported records were excluded.

The remaining dataset contained 5,586 photographs.

This approach is a metadata-based approximation rather than a direct identification of WhatsApp images. The available metadata does not explicitly identify the application through which every photograph was received.

### 4.3 Treatment of AirDrop Photographs

Photographs transferred through AirDrop were not automatically excluded.

Unlike many externally saved images, AirDrop photographs may retain original capture metadata, including device and location information.

Since these photographs may represent experiences relevant to my travel history, excluding them solely because they were captured using another device could remove meaningful observations.

The filtering approach therefore focused on missing metadata patterns rather than restricting the dataset to a single device.

Nevertheless, the available metadata cannot perfectly distinguish photographs taken personally from photographs received from other individuals.

### 4.4 Duplicate Records

Identical metadata records were examined but were not automatically removed.

The available timestamps have minute-level precision. Multiple photographs taken within the same minute and at the same location may therefore share identical metadata.

Without unique photograph identifiers, identical metadata cannot reliably establish that two records represent the same photograph.

Automatically removing these records could underestimate actual photography frequency, particularly during activities involving multiple photographs taken in a short period.

For this reason, identical metadata records were retained.

### 4.5 Missing GPS Information

The original dataset contained 2,014 photographs without geographical coordinates.

After filtering potentially imported photographs, 263 photographs without GPS information remained.

An initial analytical approach excluded all photographs without GPS information, producing a location-complete dataset of 5,323 photographs.

However, this decision was later reconsidered.

Missing location information does not mean that a photograph was not taken. Excluding these photographs would underestimate photography frequency and could introduce bias into the analysis.

The final approach therefore retained all 5,586 cleaned photographs.

- All cleaned photographs contribute to daily photo counts.
- Only photographs with valid geographical coordinates contribute to distance calculations.
- Missing distances are not replaced with zero.

This distinction allows photography frequency and geographical distance to be analyzed without unnecessarily discarding valid observations.

### 4.6 Data Cleaning Summary

| Processing Stage | Number of Photographs |
|---|---:|
| Original dataset | 7,337 |
| Original records without GPS information | 2,014 |
| Original records without device information | 1,955 |
| Potentially imported records excluded | 1,751 |
| Final cleaned dataset | 5,586 |
| Photographs with GPS information | 5,323 |
| Photographs without GPS information | 263 |

## 5. Feature Engineering

### 5.1 Geographical Distance

Geographical distance was calculated between the coordinates of each photograph and a fixed home reference location.

The Haversine formula was selected because geographical coordinates represent positions on the Earth's curved surface rather than Cartesian coordinates.

The Earth's radius was approximated as 6,371 km.

The resulting variable, `Distance_from_Home_km`, represents the great-circle distance between the photograph location and the home reference location.

This measure represents geographical distance rather than actual road distance, flight distance, or total distance travelled.

Photographs without valid geographical coordinates were assigned missing distance values.

### 5.2 Temporal Features

Additional temporal variables were extracted from the photograph timestamps:

- Calendar day
- Month
- Day of the week

These variables allowed photography patterns to be examined over time.

### 5.3 Daily Aggregation

The original dataset contains one observation per photograph.

However, the research question concerns photography frequency rather than individual photographs.

Therefore, the unit of analysis was changed from individual photographs to calendar days.

For each day, the total number of photographs and the median geographical distance from home were calculated.

Median distance was selected as a measure of typical daily geographical distance because it is less sensitive to extreme observations than the arithmetic mean.

The daily dataset was subsequently combined with travel classifications and individual trip identifiers.

### 5.4 Including Zero-Photo Days

Aggregating only existing photograph records would exclude days on which no photographs were taken.

This would produce an incomplete representation of photography behavior and overestimate average daily photography frequency.

To address this issue, a complete daily calendar was constructed from January 2 to December 16, 2026.

Days without photographs were assigned a `Photo_Count` of zero.

Their geographical distance remained missing because no location could be inferred from photograph metadata.

The final dataset contained 349 observation days, including 100 days without photographs.

### 5.5 Engineered Variables

| Variable | Description |
|---|---|
| Distance_from_Home_km | Geographical distance of each photograph from home |
| Day | Calendar date |
| Month | Calendar month |
| Day_of_Week | Day of the week |
| Photo_Count | Total number of photographs taken per day |
| Median_Distance_km | Median geographical distance for each day |
| Group | Travel and destination classification |
| Trip | Identifier for each individual trip |
| Novelty | Binary indicator of destination novelty |

## 6. Destination Classification

### 6.1 Travel and Non-Travel Days

Travel periods were manually identified using personal travel history.

Travel classification was based on known trip periods rather than a geographical distance threshold.

This approach was selected because geographical distance alone cannot reliably determine whether a particular day belongs to a trip.

### 6.2 Destination Novelty

Each observation day was assigned to one of three categories:

- **Non-travel:** Days outside identified trips.
- **Familiar:** Trips to previously visited destinations.
- **New:** Trips to destinations visited for the first time.

Destination novelty was determined using personal travel history rather than geographical distance.

This distinction is important because a geographically distant destination can be familiar, while a relatively nearby destination can be entirely new.

For predictive modeling, destination novelty was encoded as a binary variable:

- `Novelty = 1`: New destination.
- `Novelty = 0`: Familiar destination.

Non-travel days were excluded from the predictive modeling stage.

### 6.3 Trip Overview

The dataset includes 11 individual trips.

| Trip | Category | Duration (days) | Mean Photos per Day |
|---|---|---:|---:|
| Spain | New | 6 | 70.50 |
| Ankara – Trip 1 | Familiar | 3 | 13.33 |
| Ankara – Trip 2 | Familiar | 4 | 16.00 |
| Ankara – Trip 3 | Familiar | 3 | 56.33 |
| Egypt | New | 5 | 49.60 |
| Antalya – Trip 1 | Familiar | 5 | 61.40 |
| Antalya – Trip 2 | Familiar | 4 | 9.50 |
| Hamburg | Familiar | 53 | 12.79 |
| London | New | 4 | 316.00 |
| Edinburgh | New | 3 | 149.00 |
| Bolu | New | 4 | 39.00 |

Repeated visits to the same destination were treated as separate trips.

### 6.4 Final Dataset Overview

| Description | Count |
|---|---:|
| Cleaned photographs | 5,586 |
| Total observation days | 349 |
| Non-travel days | 255 |
| Travel days | 94 |
| Familiar-destination days | 72 |
| New-destination days | 22 |
| Days without photographs | 100 |
| Photographs without GPS information | 263 |
| Days with distance information | 240 |
| Travel days with distance information | 80 |
| Total trips | 11 |
| Familiar-destination trips | 6 |
| New-destination trips | 5 |

### 6.5 Analytical Datasets

Different analytical datasets were used depending on the research question and the availability of geographical information.

| Analysis | Observation Count |
|---|---:|
| Daily photography analysis | 349 days |
| Travel vs. non-travel comparison | 349 days |
| New vs. familiar comparison | 94 days |
| Overall distance analysis | 240 days |
| Travel-only distance analysis | 80 days |
| Trip-level robustness analysis | 11 trips |
| Predictive modeling | 80 days |

All three predictive models were evaluated using the same 80 travel days with available distance information to ensure a consistent comparison.

## 7. Exploratory Data Analysis

### 7.1 Distribution of Daily Photo Counts

The distribution of daily photo counts was examined using descriptive statistics and visualizations.

Daily photo counts were highly right-skewed, with many days containing few or no photographs and a smaller number of days containing substantially higher photo counts.

Several distributional approaches were explored during the initial analysis.

The final statistical analysis focused on non-parametric methods because of the skewed distribution and the presence of extreme observations.

### 7.2 Travel vs. Non-Travel Behavior

The first comparison examined whether photography frequency changes during travel.

| Category | Days | Median Photos per Day |
|---|---:|---:|
| Non-travel | 255 | 2.0 |
| Travel | 94 | 7.5 |

The median daily photo count was 3.75 times higher on travel days than on non-travel days.

This initial finding suggested that travel is associated with increased photography frequency.

However, it did not explain why some trips were photographed more extensively than others.

### 7.3 Exploring Geographical Distance

The next stage examined whether photography frequency increases with geographical distance from home.

An overall positive association was observed between geographical distance and daily photo counts.

At first, this appeared to support the initial distance-based assumption.

However, individual destinations revealed a more complex pattern.

### 7.4 The Hamburg Exception

Hamburg emerged as an important observation during exploratory data analysis.

Despite being approximately 2,007 km from home, Hamburg was associated with an average of only 12.8 photographs per day.

In contrast, several newly visited destinations were associated with considerably higher photography frequency.

| Destination | Approximate Distance (km) | Mean Photos per Day |
|---|---:|---:|
| Bolu | 190 | 39.0 |
| Egypt | 1,518 | 49.6 |
| Hamburg | 2,007 | 12.8 |
| Spain | 2,252 | 70.5 |
| London | 2,522 | 316.0 |
| Edinburgh | 2,874 | 149.0 |

Hamburg challenged the assumption that geographical distance alone explains photography frequency.

Since Hamburg was a previously visited destination, this observation motivated the investigation of destination novelty.

Hamburg was retained in the main analysis because it represents a genuine part of the observed travel experience.

Rather than treating it as an observation that should be removed, the project used it as motivation for developing a broader research question.

## 8. Statistical Methodology

### 8.1 Mann–Whitney U Test

Daily photo counts are non-negative count data with a highly skewed distribution, many zero-photo days, and several unusually high observations.

The Mann–Whitney U test was selected as a non-parametric alternative to a two-sample t-test.

It was used to investigate differences in photography frequency between:

- New and familiar destinations.
- Travel and non-travel days.

Directional hypotheses were evaluated using one-sided tests where appropriate.

The Mann–Whitney U test evaluates differences in the relative ranks of observations rather than directly comparing arithmetic means.

### 8.2 Spearman Rank Correlation

Spearman rank correlation was selected to examine the relationship between geographical distance and daily photo counts.

Unlike Pearson correlation, Spearman correlation does not require a linear relationship and is less sensitive to extreme numerical observations.

The analysis was conducted using two datasets:

1. All days with available geographical distance information.
2. Travel days with available geographical distance information.

This comparison helped investigate whether the overall distance relationship was partly associated with the distinction between travel and non-travel behavior.

### 8.3 Effect Size

Rank-biserial correlation was calculated alongside the Mann–Whitney U tests.

Effect size provides information about the direction and magnitude of an observed difference rather than relying exclusively on statistical significance.

### 8.4 Trip-Level Robustness Analysis

Daily observations belonging to the same trip may not be statistically independent.

Additionally, longer trips contribute more observations to daily-level analyses.

For example, Hamburg contributes 53 daily observations, whereas several other trips lasted only three or four days.

To reduce the influence of unequal trip lengths, each trip was represented by its mean daily photo count, including zero-photo days.

The novelty comparison was then repeated using individual trips as the observational units.

This robustness analysis allowed each trip to contribute one observation rather than contributing observations in proportion to its duration.

### 8.5 Significance Level

Statistical significance was evaluated using a significance level of 0.05.

P-values were interpreted together with descriptive statistics, effect sizes, sample sizes, and the limitations of the observational dataset.

## 9. Hypothesis Testing Results

### 9.1 Primary Hypothesis: Destination Novelty

**H0:** Daily photo counts do not tend to be higher at new destinations than at familiar destinations.

**H1:** Daily photo counts tend to be higher at new destinations than at familiar destinations.

| Metric | Familiar | New |
|---|---:|---:|
| Observation days | 72 | 22 |
| Median daily photo count | 5.0 | 75.5 |

Mann–Whitney U test results:

| Statistic | Value |
|---|---:|
| U statistic | 1231.5 |
| P-value | 0.00004255 |
| Rank-biserial correlation | 0.555 |
| Significance level | 0.05 |

The null hypothesis was rejected at the 5% significance level.

New destinations were associated with significantly higher daily photo counts than familiar destinations.

The positive rank-biserial correlation indicates a substantial difference in the observed photography behavior.

However, because daily observations within the same trip may be dependent, an additional trip-level robustness analysis was conducted.

### 9.2 Geographical Distance

Spearman rank correlation was used to investigate whether daily photo counts increase with geographical distance.

| Analysis | Sample Size | Spearman ρ | P-value |
|---|---:|---:|---:|
| All available days | 240 | 0.336 | 4.94e-08 |
| Travel days only | 80 | 0.158 | 0.08112 |

Across all days with available distance information, geographical distance showed a statistically significant positive association with photography frequency.

However, when the analysis was restricted to travel days, the relationship became weaker and was no longer statistically significant at the 5% level.

This suggests that the overall distance relationship may partly reflect the difference between travel and non-travel behavior.

The travel-only result does not establish that geographical distance has no relationship with photography frequency. Rather, the available data do not provide sufficient evidence of a statistically significant positive association within travel days.

### 9.3 Trip-Level Robustness Check

The destination novelty comparison was repeated using individual trips rather than individual days.

| Metric | Familiar | New |
|---|---:|---:|
| Number of trips | 6 | 5 |
| Median trip-average photo count | 14.7 | 70.5 |

Mann–Whitney U test results:

| Statistic | Value |
|---|---:|
| U statistic | 26 |
| P-value | 0.02597 |
| Rank-biserial correlation | 0.733 |

The novelty-related difference remained statistically significant at the trip level.

This result provides additional support for the observed relationship between destination novelty and photography frequency.

Nevertheless, the small number of trips limits the strength and generalizability of the evidence.

### 9.4 Travel vs. Non-Travel

An additional Mann–Whitney U test compared photography frequency between travel and non-travel days.

| Metric | Non-travel | Travel |
|---|---:|---:|
| Observation days | 255 | 94 |
| Median daily photo count | 2.0 | 7.5 |

| Statistic | Value |
|---|---:|
| P-value | 5.25e-12 |
| Rank-biserial correlation | 0.468 |

Photography frequency was significantly higher during travel.

This finding supports the initial exploratory observation that travelling is associated with increased photography activity.

### 9.5 Summary of Statistical Findings

| Analysis | P-value | Result at α = 0.05 |
|---|---:|---|
| Travel vs. Non-travel | 5.25e-12 | Significant |
| New vs. Familiar | 0.00004255 | Significant |
| Distance – All available days | 4.94e-08 | Significant |
| Distance – Travel only | 0.08112 | Not significant |
| Trip-level novelty | 0.02597 | Significant |

The statistical results suggest that destination novelty is an important factor associated with photography frequency.

However, these results do not establish a causal or independent effect of novelty.

## 10. Predictive Modeling

### 10.1 Modeling Objective

The statistical analysis identified associations between photography frequency, geographical distance, and destination novelty.

The modeling stage investigated whether these factors could also predict daily photo counts on previously unseen trips.

The objective was not to develop a highly complex predictive system, but to compare the predictive usefulness of distance and novelty using simple and interpretable models.

### 10.2 Modeling Dataset

Only travel days with available geographical distance information were included.

The modeling dataset consisted of 80 daily observations.

The target variable was:

- `Photo_Count`

The explanatory variables were:

- `Median_Distance_km`
- `Novelty`

All models were evaluated using the same observations to ensure that differences in performance were not caused by differences in sample composition.

### 10.3 Model Selection

Three linear regression models were constructed.

| Model | Explanatory Variables |
|---|---|
| Distance Only | Median_Distance_km |
| Novelty Only | Novelty |
| Distance + Novelty | Median_Distance_km, Novelty |

Linear regression was selected as a simple and interpretable modeling approach.

The models allow the predictive contribution of each factor to be examined separately and in combination.

Because daily photo counts are highly skewed count data, linear regression has important limitations. Its use in this project is primarily exploratory and comparative.

### 10.4 Baseline Model

A mean-based `DummyRegressor` was included as a reference model.

The baseline predicts daily photo counts using the average photo count of the training observations, without considering geographical distance or destination novelty.

Including a baseline is important because a predictive model should be evaluated against a simple alternative rather than interpreting its error in isolation.

The baseline was evaluated using the same cross-validation procedure as the regression models.

### 10.5 Leave-One-Trip-Out Cross-Validation

A random train-test split could place days from the same trip in both the training and testing datasets.

Since observations within a trip may share similar characteristics, this could produce an overly optimistic evaluation of predictive performance.

To address this issue, Leave-One-Trip-Out Cross-Validation was implemented using `LeaveOneGroupOut` from Scikit-learn.

During each validation iteration:

1. One entire trip was held out.
2. The model was trained using the remaining trips.
3. Predictions were generated for the held-out trip.
4. The procedure was repeated for every trip.

The final performance metrics were calculated using the out-of-sample predictions.

This approach evaluates whether the models can generalize to trips that were not included in their training data.

### 10.6 Evaluation Metrics

Two evaluation metrics were used.

**Mean Absolute Error (MAE)**

MAE measures the average absolute difference between predicted and observed daily photo counts.

Its unit is photographs per day.

Lower MAE values indicate better predictive performance.

**R-squared (R²)**

R² provides an additional measure of predictive performance.

Negative cross-validated R² values indicate that the predictions perform poorly relative to the mean-based reference used in the R² calculation.

Both metrics were considered when interpreting model performance.

### 10.7 Model Results

Hamburg was included in the main modeling analysis.

| Model | MAE (photos/day) |
|---|---:|
| Simple Average Baseline | 75.4 |
| Distance Only | 99.1 |
| Novelty Only | 53.6 |
| Distance + Novelty | 114.3 |

The novelty-only model achieved the lowest mean absolute error.

Compared with the other models:

- Novelty reduced prediction error by approximately 29% relative to the simple average baseline.
- Novelty reduced prediction error by approximately 46% relative to the distance-only model.
- Combining distance and novelty did not improve predictive performance.

However, the novelty-only model still produced considerable prediction errors, and its cross-validated R² indicated limited predictive performance.

Therefore, novelty should not be interpreted as a sufficient predictor of daily photography behavior.

## 11. Sensitivity Analysis

### 11.1 Why Examine Hamburg Separately?

Hamburg represents an unusually long familiar-destination trip compared with the other trips in the dataset.

Its duration and relatively low photography frequency may influence the estimated relationships and predictive performance.

However, removing Hamburg from the main analysis would exclude a genuine part of the observed travel experience.

For this reason, Hamburg was retained in the primary analysis, while a separate sensitivity analysis was conducted to examine how model performance changes when Hamburg is excluded.

### 11.2 Model Results Without Hamburg

| Model | MAE (photos/day) |
|---|---:|
| Distance Only | 74.8 |
| Novelty Only | 85.3 |
| Distance + Novelty | 91.1 |

The relative performance of distance and novelty changed when Hamburg was excluded.

The distance-only model achieved the lowest MAE among the three regression models in this sensitivity analysis.

This demonstrates that the predictive advantage of novelty in the full dataset is sensitive to the inclusion of individual trips, particularly Hamburg.

The sensitivity analysis does not invalidate the statistical association between novelty and photography frequency.

Instead, it highlights the distinction between identifying an association and developing a reliable predictive model.

## 12. Main Findings

The analysis produced the following findings:

1. Photography frequency was significantly higher during travel than during non-travel periods.

2. New destinations were associated with substantially higher daily photo counts than familiar destinations.

3. The novelty-related difference remained statistically significant when individual trips were used as the observational units.

4. Geographical distance showed a significant positive association with photography frequency across the overall dataset.

5. The distance relationship became weaker and statistically insignificant when only travel days were considered.

6. The novelty-only model achieved the lowest prediction error in the full modeling dataset.

7. Predictive performance was sensitive to the inclusion of individual trips, particularly Hamburg.

8. Neither geographical distance nor destination novelty alone provided sufficiently reliable predictions of daily photography behavior.

## 13. Conclusion

This project began with a simple assumption: the farther I travel, the more photographs I take.

The findings revealed a more complex relationship.

Although geographical distance was positively associated with photography frequency across the overall dataset, this relationship became considerably weaker when the analysis was restricted to travel days.

Destination novelty provided an additional perspective.

New destinations were associated with higher daily photo counts, and this difference remained statistically significant in the trip-level robustness analysis.

The predictive modeling results also showed that novelty can be more informative than geographical distance within the full observed dataset.

However, this predictive advantage was sensitive to the inclusion of Hamburg, and overall model performance remained limited.

Therefore, the findings suggest that destination novelty may be an important factor associated with photography behavior, but they do not establish that novelty independently explains photography frequency or consistently outperforms geographical distance.

Photography behavior is likely influenced by a combination of geographical, experiential, social, and personal factors.

The project demonstrates how an unexpected observation during exploratory analysis can lead to a more meaningful research question.

**Novelty may tell us more than distance — but not the whole story.**

## 14. Limitations

### 14.1 Individual-Level Dataset

The dataset represents the photography behavior of a single individual.

The findings cannot be directly generalized to other individuals or broader populations.

### 14.2 Limited Number of Trips

Although the dataset contains 5,586 photographs and 349 daily observations, only 11 individual trips were available.

This limits the amount of independent travel-level information and the reliability of predictive modeling.

### 14.3 Dependence Between Daily Observations

Days belonging to the same trip may share similar characteristics and cannot necessarily be considered independent.

Trip-level robustness analysis and grouped cross-validation were used to partially address this issue.

### 14.4 Unequal Trip Durations

Trip durations varied considerably.

Hamburg lasted 53 days, whereas several other trips lasted only three or four days.

Longer trips may involve more routine activities and may therefore differ systematically from shorter sightseeing-oriented trips.

Consequently, trip duration may be related to both destination novelty and photography frequency.

### 14.5 Missing GPS Information

Not all photographs contained geographical coordinates.

Although photographs without GPS information were retained for photo count analysis, they could not contribute to distance calculations.

The travel-only modeling dataset was therefore reduced from 94 to 80 daily observations.

### 14.6 Metadata-Based Filtering

The filtering method used to identify potentially imported photographs relies on missing device and geographical information.

It does not directly identify WhatsApp images or other externally received photographs.

Some valid photographs may have been excluded, while some imported photographs may have remained.

### 14.7 Destination Novelty Classification

Destination novelty was determined using personal travel history.

The binary classification does not capture different degrees of familiarity or changes in familiarity during longer trips.

### 14.8 Exploratory Nature of the Hypothesis

The destination novelty hypothesis emerged during exploratory data analysis, particularly after examining Hamburg.

Therefore, the hypothesis testing results should be interpreted as exploratory evidence rather than independent confirmation of a hypothesis established before observing the data.

### 14.9 Unobserved Explanatory Factors

Several potentially important factors were not included in the analysis:

- Travel purpose
- Daily activities
- Social context
- Number of attractions visited
- Weather conditions
- Time spent sightseeing
- Trip duration and stage of the trip
- Personal motivation to take photographs

These factors may contribute to the unexplained variation in daily photo counts.

### 14.10 Association and Causation

The project is based on observational data.

Statistical associations and predictive comparisons do not establish causal relationships.

The observed novelty-related differences may also be influenced by other characteristics of the trips.

## 15. Repository Structure

The project is organized into five Jupyter notebooks representing the main stages of the data science workflow.

| Notebook | Description |
|---|---|
| `01_data_preparation.ipynb` | Combining metadata, standardizing variables, and examining data quality |
| `02_feature_engineering.ipynb` | Distance calculations, photograph filtering, daily aggregation, and feature creation |
| `03_exploratory_data_analysis.ipynb` | Descriptive statistics, visualizations, and exploratory findings |
| `04_hypothesis_testing.ipynb` | Statistical tests, effect sizes, and trip-level robustness analysis |
| `05_modeling.ipynb` | Predictive modeling, baseline evaluation, cross-validation, and sensitivity analysis |

The notebooks follow the chronological workflow of the project.

Some initial analytical approaches and intermediate experiments were retained to document the development of the research process and explain how the final methodological decisions were reached.

The notebooks should be executed in numerical order with the required datasets available.

## 16. Technologies and Libraries

The project was developed using Python and Jupyter Notebook.

| Library | Purpose |
|---|---|
| Pandas | Data preparation, cleaning, and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| SciPy | Statistical hypothesis testing and correlation analysis |
| Scikit-learn | Regression models, baseline evaluation, and cross-validation |

## 17. Data Privacy

The dataset originates from a personal photo library and contains geographical metadata.

The analysis focuses on numerical metadata rather than the visual content of individual photographs.

Personal location information, particularly exact home coordinates and detailed location histories, should be handled carefully when sharing or reproducing the analysis.

---

**Beyond Distance**

DSA 210 – Data Science Project

2026–2027
