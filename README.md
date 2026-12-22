# Yulu Bike Sharing – Exploratory Data Analysis & Hypothesis Testing

## Project Overview

This project focuses on analyzing Yulu's bike-sharing dataset to understand bike rental patterns and identify the factors that influence customer demand.

The analysis explores how different variables, such as weather conditions, seasons, temperature, humidity, holidays, and working days, relate to bike rental activity.

Using Python, Exploratory Data Analysis (EDA), statistical techniques, and hypothesis testing, this project investigates rental behaviour, compares customer segments, and derives meaningful business insights and recommendations.

## Business Objective

The primary objective is to understand the factors influencing bike rental demand and identify how Yulu can improve its operational planning and bike availability.

The analysis aims to answer questions such as:

- How do weather conditions and seasons affect bike rental demand?
- Does bike rental activity differ between working days and non-working days?
- Is there a significant difference between casual and registered users?
- How are temperature and humidity related to bike rental activity?
- Can historical rental patterns help improve fleet allocation and demand planning?

## Dataset Overview

The dataset contains **10,886 observations and 16 variables**, representing bike-sharing activity and environmental conditions.

### Important Features

| Feature | Description |
|---|---|
| datetime | Date and time of the observation |
| season | Season classification |
| holiday | Indicates whether the day is a holiday |
| workingday | Indicates whether the day is a working day |
| weather | Weather condition category |
| temp | Actual temperature |
| atemp | Feeling temperature |
| humidity | Humidity level |
| windspeed | Wind speed |
| casual | Number of casual rentals |
| registered | Number of registered rentals |
| count | Total number of bike rentals |

The dataset also contains additional categorical features created during preprocessing to make the analysis easier.

## Project Structure

```text
Yulu-Bike-Sharing-Hypothesis-Testing/
│
├── Yulu_Hypothesis_Testing.ipynb
│
├── bike_sharing.csv
│
├── README.md
│
└── requirements.txt
```

*Note: Update the filenames in this structure if your actual repository uses different names.*

## Work Performed

### 1. Data Understanding and Exploration

- Examined the dataset structure, dimensions, and data types.
- Generated statistical summaries using descriptive statistics.
- Checked for missing values and examined the distribution of variables.
- Analysed continuous and categorical variables.

### 2. Data Preprocessing

- Converted the datetime column into an appropriate datetime format.
- Created meaningful categorical classifications for holidays and working days.
- Classified numerical season and weather codes into descriptive categories.
- Converted relevant classification columns into categorical data types.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to understand bike rental patterns across different dimensions:

- Distribution of continuous variables.
- Outlier identification using boxplots.
- Seasonal rental patterns.
- Weather-wise rental distribution.
- Monthly, daily, and yearly temperature trends.
- Comparison of casual and registered customers.
- Rental patterns across holidays and working days.

### 4. Statistical Analysis and Hypothesis Testing

Applied statistical tests to investigate whether observed differences in rental activity were statistically significant.

The techniques included:

| Statistical Technique | Purpose |
|---|---|
| Independent Two-Sample t-test | Compare average rentals between two groups |
| Paired t-test | Compare actual and feeling temperatures |
| One-Way ANOVA | Compare average rentals across multiple weather and seasonal categories |
| Two-Way ANOVA | Examine weather, season, and their interaction effects |
| Shapiro-Wilk Test | Examine normality of distributions |
| Levene's Test | Examine equality of variances |
| Pearson Correlation | Measure relationships between numerical variables |

A significance level of **0.05** was used for hypothesis testing.

## Key Insights

The following insights were derived from the analysis:

### Dataset and Distribution

1. The dataset contains 10,886 observations and 16 variables, with no missing values.
2. Several continuous variables, particularly rental-related variables, show skewed distributions.
3. Outliers are present in multiple continuous variables, especially bike rental counts.
4. Clear and favourable weather conditions account for the highest number of rental records.

### Rental Behaviour

5. Working days recorded 1,430,604 total rentals, compared with 654,872 on non-working days.
6. Non-holidays recorded 2,027,668 total rentals, considerably higher than the 57,808 rentals recorded on holidays.
7. Registered users contribute considerably more rentals than casual users.
8. Clear and favourable weather conditions recorded 1,476,063 rentals, while heavy rain, heavy snow, and fog recorded only 164.

### Temperature and Environmental Conditions

9. Average temperature increases from January and reaches approximately 30.84°C in July before declining.
10. The average temperature in 2012 (20.71°C) was higher than in 2011 (19.75°C).
11. Actual temperature and feeling temperature show a statistically significant difference.
12. Temperature has a positive correlation with total bike rentals (0.394).
13. Temperature has a stronger positive correlation with casual rentals (0.467) than registered rentals (0.319).
14. Humidity and temperature have a very weak negative correlation (-0.065).

### Hypothesis Testing Results

15. The holiday vs non-holiday comparison produced a p-value of 0.574, indicating no statistically significant difference in average bike rentals.
16. The working-day vs non-working-day comparison produced a p-value of 0.216, also indicating no statistically significant difference in average rentals.
17. Average bike rentals differ significantly across weather conditions (p ≈ 5.48 × 10⁻⁴²).
18. Average bike rentals differ significantly across seasons (p ≈ 6.16 × 10⁻¹⁴⁹).
19. Registered and casual users show a statistically significant difference in their rental counts.

## Business Recommendations

Based on the findings, the following recommendations can help Yulu improve its operations:

1. **Seasonal Demand Planning:** Increase bike availability during high-demand seasons and adjust fleet allocation during periods of lower demand.

2. **Weather-Based Fleet Allocation:** Maintain higher bike availability during clear and favourable weather conditions, as these are associated with greater rental activity.

3. **Temperature-Based Demand Planning:** Use temperature forecasts and historical rental patterns to anticipate changes in customer demand.

4. **Customer Segmentation:** Analyse registered and casual users separately because their rental behaviour and relationship with environmental factors differ.

5. **Demand Forecasting:** Consider multiple variables, including weather, season, temperature, humidity, and historical demand, rather than relying on a single factor.

6. **Operational Efficiency:** Use historical demand patterns to redistribute bikes across locations before expected periods of high demand.

7. **Outlier Investigation:** Investigate unusually high rental periods to identify possible causes such as special events, environmental conditions, or other external factors.

8. **Extreme Weather Planning:** Prioritize customer safety and operational reliability during unfavourable weather conditions.

9. **Continuous Monitoring:** Regularly monitor monthly and seasonal rental trends to improve fleet utilization and operational planning.

10. **Statistical Model Selection:** Account for non-normal distributions and unequal variances when selecting statistical methods for further analysis.

## Technologies and Libraries Used

- **Python** – Primary programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations and data classification.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **SciPy** – Statistical hypothesis testing.
- **Statsmodels** – ANOVA and statistical modelling.
- **Jupyter Notebook** – Interactive analysis and documentation.

## Conclusion

This project demonstrates how Exploratory Data Analysis and statistical hypothesis testing can be used to understand bike-sharing demand and customer behaviour.

The analysis highlights the importance of weather conditions, seasonal patterns, and temperature in understanding rental activity. It also identifies differences between registered and casual users and examines whether working-day and holiday status significantly influence average rental demand.

The findings can help Yulu make more informed decisions regarding demand planning, fleet allocation, customer segmentation, and operational efficiency.

Overall, this project provides a practical application of Python-based data analysis and statistical techniques to derive actionable business insights from real-world data.
