# Exploratory Data Analysis of the Titanic Dataset

## Overview

This project explores the Titanic dataset as part of Week 1 of the Machine Learning Winter Internship. The purpose is to understand the structure of a dataset, examine missing values, calculate descriptive statistics and identify patterns through data visualisation.

The analysis was performed using Python in Google Colab.

## Dataset

The Titanic dataset contains information about 891 passengers and 15 features, including:

- Passenger age and gender
- Passenger class
- Ticket fare
- Number of siblings, spouses, parents and children aboard
- Embarkation details
- Survival status

**Dataset source:** [Titanic Dataset – Seaborn Data Repository](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv)

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Work Performed

The following exploratory data analysis tasks were completed:

1. Loaded the Titanic dataset using Pandas.
2. Examined the first few rows and dataset dimensions.
3. Inspected column names and data types.
4. Identified missing values and calculated their percentages.
5. Generated descriptive statistics for numerical and categorical columns.
6. Created four visualisations to examine passenger information and survival patterns.

## Visualisations

Four charts were created:

1. **Age Distribution:** Histogram showing the distribution of passenger ages.
2. **Survival Count:** Comparison of passengers who survived and did not survive.
3. **Survival by Gender:** Comparison of survival counts among male and female passengers.
4. **Correlation Heatmap:** Visualisation of correlations between numerical features.

## Key Findings

- The dataset contains 891 rows and 15 columns.
- The `deck` column has the highest proportion of missing values (77.22%).
- The `age` column has 177 missing values (19.87%).
- More passengers did not survive than survived.
- Survival counts differed between male and female passengers.
- Passenger class and fare showed associations with survival in the correlation analysis.

## Project Structure

```text
titanic-dataset-exploratory-data-analysis/
│
├── images/
│   └── .gitkeep
│
├── notebooks/
│   └── titanic_eda.ipynb
│
├── reports/
│   └── .gitkeep
│
├── README.md
└── .gitignore
```

## Notebook

The complete analysis is available in the Google Colab notebook:

[Open Titanic Dataset EDA Notebook](https://colab.research.google.com/drive/1u-KMml2oDeiu_rdK9949XmKF55MeGkyR?usp=sharing)

## Author

**Md Imran Ansari**

BCA Student | Machine Learning Winter Internship

[GitHub Profile](https://github.com/md-imran-ansari)
