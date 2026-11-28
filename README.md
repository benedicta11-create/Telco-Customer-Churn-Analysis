
# Telco Customer Churn & Retention Analysis

## Project Overview

This project analyses customer churn within a telecommunications company to identify high-risk customer segments, investigate factors associated with customer attrition, and develop data-driven customer retention recommendations.

An interactive Power BI dashboard was developed to examine customer behaviour across contract types, internet services, customer tenure and monthly charges.

## Dashboard Preview

![Telco Customer Churn Dashboard](Telco_churn_dashboard.png)

## Business Objectives

- Determine the overall customer churn rate.
- Identify customer segments with the highest churn rates.
- Examine the relationship between contract duration and customer retention.
- Evaluate customer churn across internet service categories.
- Investigate the relationship between customer tenure, monthly charges and churn.
- Develop actionable customer retention recommendations.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Data Visualisation
- Business Intelligence
- GitHub

## Dataset

The project uses the IBM Telco Customer Churn dataset, containing 7,043 customer records and 21 variables.

The dataset includes:

- Customer demographics
- Contract types
- Internet and telephone services
- Customer tenure
- Monthly and total charges
- Payment methods
- Customer churn status

Source: [IBM Telco Customer Churn Dataset](https://github.com/IBM/telco-customer-churn-on-icp4d)

## Data Cleaning and Preparation

Data preparation was performed using Power Query.

The following activities were completed:

- Reviewed column data types and data quality.
- Checked for missing values and data errors.
- Identified 11 missing values in the TotalCharges column.
- Confirmed that all 11 affected customers had zero months of tenure.
- Replaced missing TotalCharges values with zero based on the assumption that these customers had not accumulated charges.
- Created customer tenure groups for segmentation.
- Created monthly charge bands for comparative analysis.
- Developed DAX measures for key performance indicators.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Customers | 7,043 |
| Customers Lost | 1,869 |
| Overall Churn Rate | 26.54% |
| Customers Retained | 5,174 |
| Customer Retention Rate | 73.46% |

## DAX Calculations

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT('Telco-Customer-Churn'[customerID])
```

### Customers Lost

```dax
Customers Lost =
CALCULATE(
    DISTINCTCOUNT('Telco-Customer-Churn'[customerID]),
    'Telco-Customer-Churn'[Churn] = "Yes"
)
```

### Churn Rate

```dax
Churn Rate =
DIVIDE([Customers Lost], [Total Customers], 0)
```

### Customer Tenure Segmentation

```dax
Tenure Group =
SWITCH(
    TRUE(),
    'Telco-Customer-Churn'[tenure] <= 12, "0-12 Months",
    'Telco-Customer-Churn'[tenure] <= 24, "13-24 Months",
    'Telco-Customer-Churn'[tenure] <= 48, "25-48 Months",
    "49+ Months"
)
```

### Monthly Charge Segmentation

```dax
Monthly Charge Group =
SWITCH(
    TRUE(),
    'Telco-Customer-Churn'[MonthlyCharges] < 30, "Under 30",
    'Telco-Customer-Churn'[MonthlyCharges] < 60, "30-59.99",
    'Telco-Customer-Churn'[MonthlyCharges] < 90, "60-89.99",
    "90 and Above"
)
```

## Key Findings

### 1. Contract Type and Customer Churn

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

Month-to-month customers have approximately 15 times the churn rate of customers on two-year contracts.

This suggests a strong association between longer contractual commitments and customer retention.

### 2. Internet Service and Customer Churn

| Internet Service | Churn Rate |
|---|---:|
| Fiber optic | 41.89% |
| DSL | 18.96% |
| No internet service | 7.40% |

Fiber optic customers recorded the highest churn rate among internet service categories, highlighting an opportunity to investigate service reliability, customer satisfaction and pricing.

### 3. Customer Tenure and Churn

| Customer Tenure | Churn Rate |
|---|---:|
| 0-12 months | 47.44% |
| 13-24 months | 28.71% |
| 25-48 months | 20.39% |
| 49+ months | 9.51% |

Customers within their first 12 months have approximately five times the churn rate of customers with more than 48 months of tenure.

Early customer engagement represents an important opportunity for improving retention.

### 4. Monthly Charges and Churn

| Monthly Charge Group | Churn Rate |
|---|---:|
| Under 30 | 9.80% |
| 30-59.99 | 26.08% |
| 60-89.99 | 33.74% |
| 90 and above | 32.86% |

Customers in higher monthly charge bands generally experience higher churn rates than customers paying under 30.

However, churn does not increase consistently across every price band, suggesting that pricing alone may not explain customer attrition.

## Business Recommendations

### Strengthen Customer Onboarding

Introduce structured onboarding, proactive customer support and regular satisfaction checks during the first 12 months of the customer relationship.

### Encourage Long-Term Customer Commitment

Explore targeted incentives, loyalty rewards and flexible upgrade options to encourage month-to-month customers to transition to longer-term contracts.

### Investigate Fiber Optic Customer Experience

Conduct further analysis of service reliability, technical support, customer complaints and perceived value among fiber optic customers.

### Review Pricing and Customer Value

Evaluate pricing structures and service bundles for customers in higher monthly charge bands to identify opportunities to improve perceived value.

### Develop Targeted Retention Campaigns

Use customer tenure, contract type and service characteristics to identify priority customer segments for retention interventions.

## Project Limitations

- The analysis is based on a historical sample dataset.
- Identified relationships represent associations rather than proven causal relationships.
- Individual customer cancellation reasons are not available.
- Replacing missing TotalCharges values with zero is a documented data preparation assumption.
- Further multivariate analysis would be required to establish the independent contribution of each factor to customer churn.
- Proposed retention strategies would require testing before implementation.

## Skills Demonstrated

- Data cleaning and validation
- Data transformation using Power Query
- DAX measure development
- Calculated columns and customer segmentation
- KPI development
- Dashboard design and visual storytelling
- Customer behaviour analysis
- Business insight generation
- Data-driven decision-making

## Project Files

- Power BI (.pbix) report
- Dashboard preview (.png)
- Project documentation (README.md)

## Conclusion

The analysis identified customer tenure, contract type, internet service and monthly charges as important characteristics associated with customer churn.

The findings provide a foundation for developing targeted customer retention strategies and demonstrate how business intelligence tools can transform raw customer data into meaningful business insights.

## Author

Benedicta Weke

MSc Applied Instrumentation & Control | MIET

Data Analytics | Power BI | SQL | Business Intelligence
