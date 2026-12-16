### The Telehealth Access Paradox

Using Explainable Machine Learning (XGBoost and SHAP) to Identify U.S. Counties Facing Overlapping Broadband Deserts, Mental Health Provider Shortages, and High Depression Prevalence

### Project Overview

This project investigates geographic disparities in mental health access across U.S. counties. It examines the relationships between broadband subscription gaps, mental health provider shortages, poverty, and depression prevalence.

Using public health datasets, statistical analysis, and explainable machine learning, the project identifies counties experiencing overlapping access barriers and explores which factors contribute most to predicting county-level depression prevalence.

### Research Question

Is there an association between limited broadband subscriptions, mental health provider shortages, poverty, and depression prevalence across U.S. counties?

### Objectives

* Identify counties experiencing overlapping broadband and mental health provider access barriers.
* Examine the relationship between access barriers, poverty, and depression prevalence.
* Use statistical testing to compare counties with and without overlapping access barriers.
* Develop an XGBoost regression model to predict county-level depression prevalence.
* Apply SHAP to interpret the relative influence of model predictors.
* Identify geographic patterns that may help inform public health research and resource planning.

### Data Sources

## This project uses three primary public datasets:

## Source	Data Used
CDC PLACES	County-level age-adjusted depression prevalence
U.S. Census Bureau ACS 2024 (5-year estimates)	Household broadband subscriptions and poverty rates
Health Resources and Services Administration (HRSA)	Mental Health Health Professional Shortage Area (HPSA) designations and scores

The datasets were merged using county Federal Information Processing Standards (FIPS) codes.

The final analytical dataset contains 2,956 U.S. counties with available depression estimates and corresponding data.

### Technologies and Libraries

* Python
* Google Colab
* pandas
* NumPy
* Matplotlib
* Seaborn
* scikit-learn
* XGBoost
* SHAP
* statsmodels
* SciPy

### Methodology

## 1. Data Collection and Preparation

Public datasets were downloaded and processed using Python. County identifiers were standardized, missing depression estimates were excluded, and the datasets were merged using county FIPS codes.

Broadband subscription gaps were calculated as the percentage of households without a broadband internet subscription. Poverty rates were calculated as the percentage of the population living below the poverty level.

## 2. Identification of Overlapping Barriers

Counties in the highest 25% of depression prevalence and broadband subscription gaps were classified as having high depression prevalence and high broadband gaps.

Counties meeting both criteria and having a whole-county geographic mental health HPSA designation were classified as having all three barriers.

A separate access-barrier group was defined using high broadband subscription gaps and whole-county HPSA designations, without using depression prevalence as a selection criterion.

## 3. Statistical Analysis

The analysis included:

* Descriptive statistics
* Correlation analysis
* Welch’s independent-samples t-tests
* Cohen’s d effect sizes
* Multiple linear regression
* Data visualization

## 4. Machine Learning

An XGBoost regression model was trained to predict county-level depression prevalence.

Model performance was evaluated using:

* Mean Absolute Error (MAE)
* R-squared
* Five-fold cross-validation

## 5. Explainable Machine Learning

SHAP (SHapley Additive exPlanations) was used to examine how individual predictors influenced model predictions.

SHAP summary and feature-importance plots were created to identify the predictors with the greatest influence on the model.

### Key Findings

## Geographic Overlap

* 2,956 counties were included in the final analysis.
* 109 counties (3.69%) met all three criteria: high depression prevalence, high broadband subscription gaps, and a whole-county mental health HPSA designation.
* 511 counties experienced overlapping broadband and mental health provider access barriers.
* Louisiana had the largest number of counties in the three-way overlap group, with 29.

### Poverty and Access Barriers

Counties with overlapping access barriers had a mean poverty rate of 18.87%, compared with 13.09% among counties without overlapping access barriers.

The difference was approximately 5.78 percentage points, with a large effect size (Cohen’s d = 1.06).

### Depression and Access Barriers

Counties with overlapping access barriers had a mean depression prevalence of approximately 23.59%, compared with 24.16% among counties without overlapping access barriers.

The difference was statistically significant, but the effect size was small (Cohen’s d = -0.164).

### Regression Analysis

The simplified multiple linear regression model explained approximately 4.4% of the variation in county-level depression prevalence (R-squared = 0.044).

Poverty and broadband subscription gaps had positive associations with depression prevalence. The HPSA score had a negative association in this model.

### XGBoost and SHAP

## The XGBoost model achieved:

## Evaluation Metric	Result
Test MAE	2.496 percentage points
Test R-squared	0.151
Five-fold cross-validation mean R-squared	0.1395

SHAP analysis identified the broadband subscription gap as the most influential predictor, followed by the whole-county HPSA score and whole-county HPSA designation indicator.

The model demonstrated modest predictive performance.

### Limitations

* The analysis uses county-level observational data and cannot establish causation.
* Broadband subscription data measure household subscription and adoption, not physical broadband infrastructure availability.
* HRSA geographic HPSA designations do not capture every type of mental health provider shortage.
* The datasets represent different reporting periods.
* Counties without a recorded HPSA designation may still experience provider shortages.
* The 75th-percentile thresholds are relative to the counties included in the analysis.
* The XGBoost model explained a limited proportion of depression prevalence variation.

### Conclusion

This project identified geographic patterns of overlapping broadband and mental health provider access barriers across the United States. Although counties with overlapping access barriers did not have higher average depression prevalence in this analysis, they had substantially higher average poverty rates.

Poverty and broadband subscription gaps were positively associated with depression prevalence in the regression analysis. SHAP analysis also identified broadband subscription gaps as the most influential predictor in the XGBoost model.

The findings demonstrate the value of combining public health data, statistical analysis, and explainable machine learning to investigate geographic disparities and support further public health research.

### Project Files

* README.md — Project documentation.
* Google Colab notebook — Data collection, cleaning, statistical analysis, machine learning, and visualizations.
* telehealth_access_paradox_results.csv — Final county-level analytical dataset.

### Reproducibility

## The analysis was developed in Google Colab. To reproduce it:

1. Open the Google Colab notebook.
2. Install the required Python libraries.
3. Configure a Census API key using Google Colab Secrets under the name CENSUS_API_KEY.
4. Run the notebook cells in order.
5. Review the generated statistical results, visualizations, and model evaluations.

### Disclaimer

This project is an independent educational research project using publicly available datasets. Its findings describe statistical associations and predictive patterns, not causal relationships or individual-level health outcomes.
