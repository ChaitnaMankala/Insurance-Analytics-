# Insurance Analytics

**Project Overview**

This project explores a real-world Health Insurance dataset to uncover key factors influencing medical insurance charges in the United States. Using Exploratory Data Analysis (EDA), statistical visualization, and hypothesis testing, the analysis identifies relationships between attributes such as smoking habits, BMI, age, gender, and insurance costs.The project demonstrates how data analytics can support risk assessment, pricing strategy, and customer segmentation in the insurance industry.

**Objectives**

- Perform comprehensive Exploratory Data Analysis (EDA)
- Understand distributions and relationships between variables
- Identify key drivers of insurance charges
- Apply statistical hypothesis testing to validate business assumptions
- Generate actionable insights for insurance pricing and underwriting

**Dataset Information**

The dataset contains 1,338 insurance records with the following attributes:

| Feature  | Description                  |
| -------- | ---------------------------- |
| age      | Age of policyholder          |
| sex      | Gender                       |
| bmi      | Body Mass Index              |
| children | Number of dependents         |
| smoker   | Smoking status               |
| region   | Residential region in the US |
| charges  | Medical insurance cost       |

**Key Analysis Performed**

**- Data Cleaning & Preprocessing**
  - Checked missing values and data types
  - Converted categorical variables for analysis
  - Generated summary statistics

**- Exploratory Data Analysis**
  - Distribution analysis using histograms, KDE plots, boxplots, and violin plots
  - Correlation heatmaps
  - Pairplot analysis
  - Outlier detection
  - Feature relationship visualization

**- Statistical Hypothesis Testing**
  - Two-Sample T-Test
  - Proportion Z-Test
  - One-Way ANOVA
  - Tukey HSD Post-Hoc Analysis

**Statistical Findings**

**Hypothesis Testing Results:**

| Test                                            | Result                    |
| ----------------------------------------------- | ------------------------- |
| Smokers vs Non-Smokers Charges                  | Significant Difference    |
| Male vs Female BMI                              | No Significant Difference |
| Smoking Proportion Across Gender                | Significant Difference    |
| BMI Across Women with Different Children Counts | No Significant Difference |

**Business Impact**

This analysis can help insurance companies:
- Improve premium pricing strategies
- Enhance customer risk segmentation
- Identify high-risk customer groups
- Support data-driven underwriting decisions
- Optimize healthcare cost prediction models

**Future Improvements**

- Build predictive models for insurance charge estimation
- Deploy an interactive dashboard using Power BI or Tableau
- Apply advanced ML algorithms for cost prediction
- Integrate feature engineering and model explainability
