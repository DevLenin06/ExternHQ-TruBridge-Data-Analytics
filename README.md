# Food Insecurity and Diabetes: Rural vs. Urban Counties

**Author:** Devyani Lenin  
**Program:** Data Analytics Externship through Extern HQ  
**Project Company:** TruBridge Healthcare  
**Duration:** November 2025 - January 2026

## Project Overview

This project was completed as part of a Data Analytics
Externship through Extern HQ, focused on TruBridge Healthcare.

The purpose of this project was to investigate the
relationship between food insecurity and diabetes
prevalence in rural and urban counties across the
United States.

I independently reviewed datasets from over 30 databases
to identify a dataset appropriate for the research question.
I then performed data cleaning, feature engineering,
exploratory data analysis, and statistical analysis.

## Research Question

Does the relationship between food insecurity and diabetes
prevalence differ between rural and urban counties?

## Dataset

The dataset was obtained from the 2023 County Health
Rankings analytic data.

Source: [County Health Rankings & Roadmaps](https://www.countyhealthrankings.org/)

| Dataset | Rows | Columns |
| --- | ---: | ---: |
| Original dataset | 3,195 | 720 |
| Cleaned dataset | 3,183 | 12 |
| Dataset used for analysis | 3,131 | 12 |

### Selected Features

- Diabetes prevalence
- Food insecurity
- Percentage of rural population
- Children in poverty
- Population aged 65 and older
- Uninsured population
- County and state identifiers
- County ranking indicator

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Missingno

## Methodology

### 1. Data Cleaning

- Inspected dataset dimensions and variable types.
- Selected features relevant to the research question.
- Identified and handled missing values.
- Checked for duplicate county records.
- Converted analytical variables to numerical data types.
- Evaluated outliers using boxplots and the IQR method.

Potential outliers were retained when they represented
meaningful observations rather than inaccurate data.

### 2. Feature Engineering

Generated an Area Type variable using the percentage
of rural population within each county.

- Rural (1): Greater than 50% rural population.
- Urban (0): Less than or equal to 50% rural population.

### 3. Exploratory Data Analysis

- Calculated descriptive statistics for rural and urban counties.
- Examined distributions of diabetes prevalence and food insecurity.
- Created scatterplots, histograms, boxplots, and correlation heatmaps.
- Evaluated relationships between the primary variables.

### 4. Statistical Analysis

- Conducted a Welch's independent two-sample t-test to evaluate
  differences in mean diabetes prevalence.
- Calculated Pearson correlation coefficients for the
  overall dataset and each area type.
- Compared the strength of the relationship between
  food insecurity and diabetes prevalence.

## Results

| Metric | Rural | Urban |
| --- | ---: | ---: |
| Number of records | 1,875 | 1,256 |
| Mean diabetes prevalence | 10.62% | 10.27% |
| Pearson correlation | 0.7364 | 0.7550 |

The overall correlation between food insecurity and
diabetes prevalence was approximately 0.743.

Welch's independent two-sample t-test was conducted to evaluate 
the difference in mean diabetes prevalence between rural and 
urban counties without assuming equal population variances.
The test produced a t-statistic of 4.431 and a p-value of 
0.0000097656, indicating a statistically significant difference 
in mean diabetes prevalence between the two groups.

Food insecurity and diabetes prevalence exhibited
a strong positive correlation in both area types.
The correlation was slightly stronger in urban counties,
with a difference of approximately 0.019.

## Limitations

- Correlation does not establish causation.
- The analysis was conducted at the county level.
- Potential confounding variables were not controlled
  for in a statistical model.
- The difference between the two correlation
  coefficients was not formally tested.
- The rural and urban classification was based on
  a project-specific population threshold.

## Repository Contents

| File | Description |
| --- | --- |
| DATA_CLEANING_CHECKLIST.md | Data cleaning plan and methodology |
| TruBridge_Data_Cleaning.ipynb | Data cleaning and feature engineering |
| TruBridge_ExploratoryDataAnalysis.ipynb | Exploratory and statistical analysis |
| ExternData_analytic_data2023_0 (1).xlsx | Original dataset |
| County_Health_Data_2023_cleaned (1).xlsx | Cleaned dataset |
| Pandas_Assignment_TruBridge.ipynb | Supplementary Pandas exercises |
| StatisticalConcepts_Review.ipynb | Supplementary statistical exercises |

## Reproducing the Analysis

1. Open the data cleaning notebook in Google Colab.
2. Obtain the original dataset in CSV format and upload
   it as analytic_data2023_0.csv.
3. Run the data cleaning notebook.
4. Export County_Health_Data_2023_cleaned.csv.
5. Upload the cleaned CSV to the exploratory data
   analysis notebook.
6. Verify the rural and urban group labels and run
   the statistical analysis.

## Acknowledgments

This project was completed through Extern HQ as part
of a TruBridge Healthcare-focused Data Analytics
Externship.
