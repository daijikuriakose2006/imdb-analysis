# Titanic Dataset Analysis Report

## Objective

The objective of this project is to perform data preprocessing, exploratory data analysis (EDA), and basic statistical analysis on the Titanic dataset using Python in Google Colab.

## Dataset

The dataset contains information about Titanic passengers, including age, gender, passenger class, fare, and survival status.

## Data Preprocessing

* Loaded the dataset using Pandas.
* Checked the dataset structure and data types.
* Identified missing values.
* Filled missing values in the **Age** column using the mean.
* Filled missing values in the **Embarked** column using the mode.
* Removed the **Cabin** column because it contained many missing values.
* Removed duplicate records.

## Exploratory Data Analysis (EDA)

The following analyses were performed:

* Displayed the first few rows of the dataset.
* Examined dataset dimensions and column information.
* Generated descriptive statistics.
* Counted male and female passengers.
* Counted survivors and non-survivors.
* Visualized age distribution, fare distribution, gender distribution, survival count, and the relationship between age and fare.

## Basic Analysis

* Calculated the average passenger age.
* Calculated the average fare.
* Found the maximum and minimum fare values.
* Calculated the number of male and female passengers.
* Computed the overall survival percentage.

## Conclusion

The dataset was successfully cleaned and analyzed. Missing values were handled appropriately, duplicate records were removed, and several visualizations helped understand the data distribution. The statistical analysis provided useful insights into passenger demographics and survival patterns.
