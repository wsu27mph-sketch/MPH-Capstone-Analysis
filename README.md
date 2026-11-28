# NHANES Capstone: Adiposity Indicators and Stroke

## Project Overview

This project investigates the association between different adiposity indicators and self-reported stroke among adults aged 60 years and older using data from the National Health and Nutrition Examination Survey (NHANES).

The study explores whether alternative measures of adiposity, beyond conventional BMI, may provide additional insights into the relationship between body fat distribution and stroke.

## Data Source

- **Source:** National Health and Nutrition Examination Survey (NHANES)
- **Survey Cycles:** 2011–2012, 2013–2014, and 2015–2016
- **Study Population:** Adults aged 60 years and older
- **Data Type:** Publicly available demographic, examination, laboratory, and questionnaire data

## Technical Skills and Tools

- **Programming Language:** R
- **Data Management:** Data cleaning, data merging, variable construction, missing data assessment, and data quality checks
- **Statistical Analysis:** Survey-weighted logistic regression using `svyglm()`
- **Data Processing:** Multiple imputation using `missRanger`
- **Key R Packages:** `dplyr`, `tidyverse`, `survey`, and `broom`

## Key Variables

Seven adiposity indicators were examined:

- Body Mass Index (BMI)
- Waist Circumference (WC)
- A Body Shape Index (ABSI)
- Waist-to-Height Ratio (WHtR)
- Visceral Adiposity Index (VAI)
- Relative Fat Mass (RFM)
- Sagittal Abdominal Diameter (SAD)

The outcome variable was self-reported history of stroke. Additional covariates included demographic characteristics, socioeconomic factors, lifestyle behaviors, and cardiovascular risk factors.

## Analytical Workflow

1. **Data Acquisition and Integration:** Retrieved and combined relevant datasets across multiple NHANES survey cycles.
2. **Data Cleaning:** Assessed missing values, handled inconsistent responses, and applied eligibility criteria.
3. **Variable Construction:** Derived adiposity indicators and recoded demographic and health-related variables.
4. **Missing Data Management:** Evaluated missingness and applied imputation methods where appropriate.
5. **Statistical Modeling:** Conducted survey-weighted logistic regression to examine associations between adiposity indicators and stroke.
6. **Sensitivity and Subgroup Analyses:** Evaluated the robustness of findings under alternative model specifications and across population subgroups.

## Research Objectives

- Compare conventional and alternative adiposity indicators in relation to stroke.
- Assess associations after accounting for demographic, socioeconomic, and health-related factors.
- Examine the robustness of findings through sensitivity and subgroup analyses.

## Repository Structure

```text
NHANES-Capstone-Analysis/
│
├── README.md
├── R/
│   ├── data_cleaning.R
│   ├── variable_construction.R
│   ├── missing_data.R
│   └── statistical_analysis.R
│
└── docs/
    └── methodology.md
```

*Note: The repository structure should be updated to reflect the actual uploaded files.*

## Reproducibility and Data Availability

NHANES data are publicly available through the [CDC NHANES website](https://wwwn.cdc.gov/nchs/nhanes/).

This repository contains analysis scripts and documentation. Raw datasets are not included. Users should obtain the corresponding NHANES datasets independently and ensure that the required R packages are installed before running the scripts.

## Acknowledgment

This project was conducted as part of the Master of Public Health program in Epidemiology and Biostatistics at the University of California, Berkeley.
