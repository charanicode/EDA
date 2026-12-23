# Exploratory Data Analysis (EDA) – Day 2

## Overview

Today, I continued learning **Exploratory Data Analysis (EDA)** and explored statistical concepts and different techniques used to understand relationships, patterns, and variations in datasets.

The main objective was to understand how to analyze individual variables, relationships between multiple variables, and use statistical measures to generate meaningful business insights.

## Topics Covered

### 1. Steps to Perform EDA

1. Understand the business problem and available data.
2. Understand the dataset structure, including rows, columns, and data types.
3. Perform data quality checks:
   - Null and missing values
   - Duplicate records
   - Data profiling
4. Perform univariate analysis (single variable).
5. Perform bivariate analysis (two variables).
6. Perform multivariate analysis (two or more variables).
7. Identify patterns and outliers and perform statistical tests where appropriate.
8. Generate meaningful insights.
9. Help businesses make informed decisions.

### 2. Univariate Analysis

- Analyzing a single variable or column.
- Understanding the distribution and characteristics of individual variables.
- Identifying patterns and variations in data.

### 3. Bivariate Analysis

- Analyzing two variables together.
- Understanding relationships between two columns.
- Using correlation and covariance to study relationships.

### 4. Multivariate Analysis

- Analyzing two or more variables simultaneously.
- Understanding relationships among multiple columns.
- Identifying complex patterns and dependencies in data.

### 5. Variance and Standard Deviation

**Variance:**

Variance measures how far the data values are spread from their mean.

**Standard Deviation:**

Standard deviation measures the amount of variation or dispersion in a dataset.

- Higher standard deviation → More variation in data.
- Lower standard deviation → Less variation in data.
- Standard deviation = 0 → All values are equal.

**Example:**

Dataset: 2, 3, 5, 7, 8

- Mean = 5
- Sum of squared differences = 26
- Population Variance = 26 / 5 = 5.2
- Population Standard Deviation = √5.2 = 2.28

**Python Function:**

```python
df['column_name'].std()
```

### 6. Correlation

- Correlation measures the strength and direction of the relationship between two variables.
- Positive correlation: Both variables tend to increase together.
- Negative correlation: One variable tends to decrease when the other increases.
- Zero correlation: No linear relationship is indicated.

### 7. Covariance

- Covariance measures how two variables change together.
- Positive covariance indicates that variables tend to move in the same direction.
- Negative covariance indicates that variables tend to move in opposite directions.
- Covariance helps understand the direction of relationships between variables.

## Key Learnings

- Understood the overall EDA process.
- Learned the differences between univariate, bivariate, and multivariate analysis.
- Understood variance and standard deviation.
- Learned correlation and covariance.
- Understood how statistical analysis helps identify patterns and generate business insights.

## Conclusion

EDA is an important step in the data analytics process. It helps understand data, identify patterns, explore relationships, detect unusual observations, and generate insights that support better business decisions.

**Learning Journey: EDA Day 2 – Continuous Learning in Data Analytics 🚀**
