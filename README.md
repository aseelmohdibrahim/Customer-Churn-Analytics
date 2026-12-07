
# Customer Churn Analytics Dashboard

## 1. Project Overview

This project uses Microsoft Power BI to analyze customer churn and retention patterns. The dashboard provides an overview of customer behavior, service usage, billing, and churn-related factors to identify patterns associated with customer attrition.

The project focuses on transforming customer data into meaningful insights through calculated measures, interactive visualizations, and key performance indicators (KPIs).

## 2. Project Objectives

The main objectives of this project are to:

- Measure overall customer churn and retention.
- Identify the most frequently reported reasons and categories of churn.
- Explore the relationship between customer service interactions and churn.
- Examine variations in churn across customer demographics and geographical locations.
- Investigate the relationship between customer age and churn.
- Monitor key customer and billing metrics.

## 3. Dataset Description

The dataset contains customer-level information covering demographics, account details, service usage, billing, and churn.

The main variables include:

| Category | Variables |
|---|---|
| Customer Information | Customer ID, Gender, Age, Under 30, Senior |
| Account Information | Account Length, Group, Number of Customers in Group |
| Call Usage | Local Calls, Local Mins, Intl Calls, Intl Mins |
| International Services | Intl Active, Intl Plan, Extra International Charges |
| Data Usage | Avg Monthly GB Download, Unlimited Data Plan, Extra Data Charges |
| Customer Services | Customer Service Calls, Device Protection & Online Backup |
| Billing | Monthly Charge, Total Charges |
| Subscription | Contract Type, Payment Method |
| Geographical Information | State |
| Churn Information | Churn Label, Churn Category, Churn Reason |

## 4. Data Transformation

### Churn Label Transformation

The original `Churn Label` column contained categorical values (`Yes` and `No`).

To facilitate numerical calculations, a new calculated column was created to convert these values into binary indicators:

- Yes = 1
- No = 0

**DAX:**

```dax
Churn Flag =
IF('Data'[Churn Label] = "Yes", 1, 0)
```

This transformation allows churned customers to be identified and counted using DAX measures.

## 5. DAX Measures

The following measures were created to calculate the dashboard's key performance indicators.

### 5.1 Total Customers

Calculates the total number of unique customers using distinct Customer IDs.

```dax
Total Customers =
DISTINCTCOUNT('Data'[Customer ID])
```

### 5.2 Churned Customers

Calculates the number of customers who discontinued the service.

```dax
Churned Customers =
CALCULATE(
    [Total Customers],
    'Data'[Churn Flag] = 1
)
```

### 5.3 Churn Rate

Calculates the percentage of churned customers relative to the total customer base.

```dax
Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)
```

The measure is formatted as a percentage.

### 5.4 Monthly Charge

Calculates the sum of monthly charges across all customers.

```dax
Monthly Charge =
SUM('Data'[Monthly Charge])
```

This measure provides an overview of the aggregate monthly billing value.

### 5.5 Average Monthly Charge

Calculates the average monthly charge across customers.

```dax
Avg Monthly Charge =
AVERAGE('Data'[Monthly Charge])
```

### 5.6 Retained Customers

Calculates the number of customers who have not churned by subtracting churned customers from the total customer count.

```dax
Retained Customers =
[Total Customers] - [Churned Customers]
```

*Note: Replace `'Data'` with the actual table name used in the Power BI model if different.*

## 6. Dashboard Overview

The project features a one-page interactive dashboard designed to provide an executive overview of customer churn and retention.

### Dashboard Screenshot

<img width="1318" height="736" alt="Customer Churn Analytics Dashboard" src="https://github.com/user-attachments/assets/759a94f6-b2e0-4157-ac0c-c95bfafc451c" />


### 6.1 Key Performance Indicators (KPIs)

Six KPI cards summarize the main customer and billing metrics:

| KPI | Description |
|---|---|
| Total Customers | Total number of unique customers |
| Churned Customers | Number of customers who discontinued the service |
| Churn Rate | Percentage of customers who churned |
| Total Charge | Aggregate monthly charges across customers |
| Average Monthly Charge | Average monthly charge per customer |
| Retained Customers | Number of customers who did not churn |

### 6.2 Interactive Slicers

The dashboard includes three slicers to enable interactive exploration:

- Contract Type
- State
- Group

These filters allow users to examine customer churn and retention across different customer segments.

### 6.3 Dashboard Visualizations

The dashboard incorporates the following visualizations:

**1. Churn Rate by Customer Service Calls**

Examines how churn rates vary according to the number of customer service calls made by customers. This helps identify patterns between customer service interactions and churn.

**2. Churned Customers by Churn Category**

Illustrates the distribution of churned customers across different churn categories, highlighting the most frequently reported categories.

**3. Churn Rate by State**

Displays geographical variations in customer churn rates, allowing comparisons across different states.

**4. Churned Customers by Churn Reason**

Presents the reported reasons for customer churn, ranked by the number of affected customers. This helps identify the most frequently cited reasons for leaving.

**5. Total Customers and Churn Rate by Age**

A combination chart using clustered columns and a line to examine customer distribution and churn rates across different age groups.

- X-axis: Age (grouped into age intervals)
- Column Y-axis: Total Customers
- Line Y-axis: Churn Rate

This visualization helps identify age groups with higher churn rates and compare their representation within the overall customer base.

## 7. Key Analytical Questions

The dashboard is designed to explore several questions:

- What proportion of the customer base has churned?
- Which churn categories account for the largest share of customer departures?
- What are the most frequently reported reasons for leaving?
- How does churn rate vary with the number of customer service calls?
- Which states have higher customer churn rates?
- How does churn rate vary across different age groups?
- How do customer and billing metrics change when different segments are selected?

## 8. Tools and Technologies

- **Microsoft Power BI:** Data modeling, DAX calculations, and dashboard development.
- **DAX (Data Analysis Expressions):** Creation of calculated columns and measures.
- **Power BI Visualizations:** Development of interactive charts, KPI cards, and slicers.

## 9. Conclusion

This project demonstrates the use of Power BI to transform customer-level data into an interactive churn analytics dashboard.

By combining customer metrics, churn indicators, billing information, and service-related variables, the dashboard provides an overview of customer retention patterns and highlights areas that may require further investigation to support customer retention strategies.
