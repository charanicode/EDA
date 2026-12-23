# Exploratory Data Analysis (EDA)

## Overview

This section documents my learning journey in **Exploratory Data Analysis (EDA)** as part of my Python and Data Analytics learning journey.

EDA is an important step in the Data Analytics process. It helps us understand the structure, characteristics, quality, patterns, distributions, and relationships within a dataset before performing deeper analysis or building visualizations.

The objective of these learning sessions was to understand the fundamentals of EDA, explore different types of data, learn statistical concepts, and understand how data analysis helps generate meaningful business insights.

---

# Day 1 – EDA Fundamentals

## Topics Covered

### 1. What is EDA?

Exploratory Data Analysis (EDA) is the process of examining and understanding a dataset to identify patterns, missing values, inconsistencies, distributions, and relationships between variables.

### 2. Types of EDA

- **Univariate Analysis:** Analyzing one variable at a time.
- **Bivariate Analysis:** Analyzing the relationship between two variables.
- **Multivariate Analysis:** Analyzing relationships among three or more variables.

### 3. Understanding Data Types

Learned about different data types used in data analysis.

**Numerical Data:**
- Discrete Data
- Continuous Data

**Categorical Data:**
- Nominal Data
- Ordinal Data

### 4. Nominal and Ordinal Data

**Nominal Data:**

Categorical data with no specific order or ranking.

Examples: Gender, City, Department.

**Ordinal Data:**

Categorical data with a meaningful order or ranking.

Examples: Low, Medium, High.

### 5. Sampling

Learned the basic concept of sampling and how a subset of data can be selected from a larger population for analysis.

### 6. Data Exploration

Explored important techniques used to understand dataset quality and structure.

- **Fill Rate:** Measures how much of a column contains non-missing values.
- **Data Range:** Identifies the minimum and maximum values in numerical data.
- **Numerical Data Exploration:** Understanding numerical columns, their ranges, and distributions.
- **Categorical Data Exploration:** Understanding unique categories, frequencies, and category distributions.

### 7. Importance of EDA

EDA helps identify:

- Missing values
- Duplicate records
- Incorrect data types
- Outliers
- Inconsistent values
- Unusual patterns
- Data quality issues

### 8. What Happens Without EDA?

Without performing EDA, we may:

- Make decisions based on incomplete or incorrect data.
- Miss important patterns and trends.
- Overlook missing or duplicate values.
- Misinterpret numerical and categorical variables.
- Perform incorrect analysis.
- Generate misleading visualizations and business insights.

EDA helps ensure that our analysis is based on a better understanding of the data.

## Key Learning Outcomes

Through this learning session, I understood:

- Why EDA is an essential step in data analysis.
- Different types of exploratory data analysis.
- The difference between numerical and categorical data.
- The difference between nominal and ordinal variables.
- The basic concept of sampling.
- How fill rates and data ranges help assess data quality.
- Why understanding data before analysis is important.

---

# Day 2 – Statistical Analysis and EDA Techniques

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

## Key Learning Outcomes

Through this learning session, I understood:

- The overall EDA process.
- The differences between univariate, bivariate, and multivariate analysis.
- Variance and standard deviation.
- Correlation and covariance.
- How statistical analysis helps identify patterns and generate business insights.

---

## Overall Learning Outcomes

After completing these two learning sessions, I gained an understanding of:

- The fundamentals and importance of EDA.
- Different types of data and their characteristics.
- Data sampling and exploration techniques.
- Data quality checks and profiling.
- Univariate, bivariate, and multivariate analysis.
- Statistical measures such as variance and standard deviation.
- Correlation and covariance.
- How EDA supports meaningful data analysis and business decision-making.

## Conclusion

Exploratory Data Analysis is an essential part of the Data Analytics process. It helps us understand data, identify potential issues, discover patterns, explore relationships, and generate meaningful insights.

These sessions helped me build a foundation in EDA and understand how statistical concepts contribute to better data analysis.

I will continue exploring EDA using Python, Pandas, NumPy, and statistical techniques as part of my Data Analytics learning journey.

**Learning step by step, one day at a time! 🚀**
