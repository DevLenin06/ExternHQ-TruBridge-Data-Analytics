# Data Cleaning Checklist - County Health Rankings 2023

**Author:** Devyani Lenin  
**Date Started:** December 3, 2025  
**Dataset:** analytic_data2023_0.csv

**Research Question:** Does the relationship between food insecurity and diabetes prevalence differ between rural and urban counties?

## Phase 1: Initial Dataset Inspection

- [ ] Load the dataset and check the number of rows and columns.
- [ ] Identify the number of counties.
- [ ] Identify the number of states and counties per state.
- [ ] Identify variable types.

## Phase 2: Variable Selection

Possible features for analysis:

- State variables
  - State abbreviation
  - State code
- County variables
  - County name
  - County code
- Rural variables
  - Rural raw values (%)
  - Numerator and denominator
  - Confidence intervals
- Diabetes prevalence variables
  - Raw values
  - Numerator and denominator
  - Confidence intervals
- Food insecurity variables
  - Raw values
  - Numerator and denominator
  - Confidence intervals
- Other possible control or confounding variables
  - Obesity
  - Child poverty
  - Median income

## Phase 3: Missing Data

- [ ] Identify counties with missing food insecurity values.
  - Calculate the percentage of missing values.
  - Determine an appropriate method for handling missing values.
  - Determine whether missing values can be calculated using the numerator and denominator.
- [ ] Identify counties with missing diabetes prevalence values.
  - Calculate the percentage of missing values.
  - Determine an appropriate method for handling missing values.
  - Determine whether missing values can be calculated using the numerator and denominator.
- [ ] Remove unnecessary feature columns.
- [ ] Evaluate columns containing missing values.

## Phase 4: Data Quality

- [ ] Check for duplicate counties.
- [ ] Verify state code formatting (2 digits).
- [ ] Verify county code formatting (3 digits).
- [ ] Verify FIPS code formatting (5 digits).
- [ ] Verify state abbreviations.
- [ ] Check that rates fall within their expected ranges.
- [ ] Check that binary variables contain only 0 and 1.
- [ ] Check county name capitalization.
- [ ] Verify rates using available numerators and denominators.
- [ ] Check for impossible outlier values.
- [ ] Verify raw values against available confidence intervals.
- [ ] Determine whether outliers should be removed or retained.
- [ ] Evaluate unranked counties and territories for exclusion.

## Phase 5: Feature Transformations / Feature Engineering

- [ ] Generate an Area Type column to classify counties as rural or urban.
- [ ] Use the percentage of rural population to classify counties:
  - Rural (1): Greater than 50%.
  - Urban (0): Less than or equal to 50%.

## Outlier Considerations

Counties with extremely high diabetes prevalence or food
insecurity rates may represent populations with serious
health needs rather than inaccurate data.

Outliers should be evaluated before removal to avoid
excluding counties that are particularly relevant to
the research question.
