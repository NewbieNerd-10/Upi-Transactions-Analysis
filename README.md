# UPI Transactions Analysis Dashboard

### Dashboard Link: https://app.powerbi.com/groups/me/reports/5ae3d8e0-505b-4d36-b8f6-0549fd130038/80ebb4154bd7e1b2cca0?experience=power-bi&bookmarkGuid=472e35b8d448620242df

## Problem Statement

This dashboard helps banks, fintech companies, and payment service providers analyze UPI transaction performance across different banks, cities, devices, payment methods, and transaction types. It enables decision-makers to monitor transaction volumes, identify high-performing regions, evaluate customer payment behavior, and detect transaction failures.

The dashboard also provides insights into transaction values, success rates, payment trends, and customer preferences, helping organizations improve digital payment services and enhance customer experience.

Using interactive filters and visualizations, stakeholders can easily compare transaction patterns across multiple dimensions and make data-driven business decisions.

---

# Steps Followed

* **Step 1:** Loaded the UPI Transactions dataset (CSV/Excel) into Power BI Desktop.

* **Step 2:** Opened Power Query Editor and enabled **Column Quality**, **Column Distribution**, and **Column Profile** for data profiling.

* **Step 3:** Changed profiling to **Based on Entire Dataset** for complete data validation.

* **Step 4:** Verified data types and handled missing or null values where necessary.

* **Step 5:** Removed duplicate records (if present) and cleaned inconsistent values.

* **Step 6:** Applied an appropriate Power BI theme to improve dashboard appearance.

* **Step 7:** Created slicers for interactive filtering. Typical slicers include:

  * Bank Name
  * Transaction Type
  * Payment Method
  * Device Type
  * City
  * Gender
  * Transaction Status
  * Month/Year

* **Step 8:** Created KPI Cards to display:

  * Total Transactions
  * Total Transaction Amount
  * Average Transaction Value
  * Successful Transactions
  * Failed Transactions
  * Success Rate

* **Step 9:** Created bar and column charts to analyze:

  * Transactions by Bank
  * Transactions by City
  * Transactions by Payment Method
  * Transactions by Device Type

* **Step 10:** Created line charts to visualize monthly transaction trends.

* **Step 11:** Created pie/donut charts showing:

  * Transaction Status Distribution
  * Transaction Type Distribution
  * Gender-wise Transactions

* **Step 12:** Added report title, company logo, and dashboard branding.

* **Step 13:** Created calculated columns where required (for example, Month Name, Quarter, Age Group).

Example DAX:

```DAX
Month Name = FORMAT('UPI Transaction'[Transaction Date],"MMMM")
```

* **Step 14:** Created measures for dashboard KPIs.

Example:

```DAX
Total Transactions =
COUNT('UPI Transaction'[Transaction ID])
```

```DAX
Total Transaction Amount =
SUM('UPI Transaction'[Amount])
```

```DAX
Average Transaction Value =
AVERAGE('UPI Transaction'[Amount])
```

```DAX
Success Rate =
DIVIDE(
CALCULATE(COUNT('UPI Transaction'[Transaction ID]),
'UPI Transaction'[Status]="Success"),
COUNT('UPI Transaction'[Transaction ID])
)*100
```

* **Step 15:** Published the report to Power BI Service.

<img width="1920" height="905" alt="Image" src="https://github.com/user-attachments/assets/e481dcf2-836b-4586-9c7d-2cf76fab5ec3" />

<img width="1920" height="906" alt="Image" src="https://github.com/user-attachments/assets/b6d025d2-2a56-45ee-98f2-3812d447ea7f" />

<img width="1920" height="896" alt="Image" src="https://github.com/user-attachments/assets/ac6058c7-9f8a-46b6-9f4d-6a35121537c1" />

<img width="1920" height="909" alt="Image" src="https://github.com/user-attachments/assets/10317861-c5ab-468d-9ae3-a4b9f7dc6f4e" />

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/7b07192c-39ef-4c97-9d71-5576259b926a" />

---

# Report Snapshot (Power BI Desktop)

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/51ceaf3a-1f38-40f6-8f3b-baf751c65460" />

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/3b2a9f72-0711-41b5-83ea-4b88d83508b5" />

---

# Insights

A two-page interactive dashboard was created using Power BI Desktop and published to Power BI Service.

The dashboard provides the following business insights:

## [1] Transaction Overview

* Total Number of Transactions
* Total Transaction Amount
* Average Transaction Value
* Success Rate
* Failed Transactions

These KPIs provide a quick overview of overall UPI transaction performance.

---

## [2] Bank-wise Analysis

* Identifies banks processing the highest number of transactions.
* Compares transaction value across different banks.
* Highlights top-performing financial institutions.

---

## [3] Transaction Status Analysis

* Percentage of Successful Transactions
* Percentage of Failed Transactions
* Pending Transactions (if available)

This helps monitor transaction reliability.

---

## [4] Payment Method Analysis

The dashboard compares transactions performed using different payment methods such as:

* UPI ID
* QR Code
* Mobile Number
* Bank Account

This identifies the most preferred payment option among users.

---

## [5] Device-wise Analysis

The dashboard shows transaction distribution across:

* Android
* iOS
* Web

This helps understand customer device preferences.

---

## [6] City-wise Analysis

Displays transaction volume and transaction amount by city.

Business users can identify:

* High transaction cities
* Emerging digital payment markets
* Regional transaction patterns

---

## [7] Monthly Transaction Trend

A line chart visualizes monthly growth in:

* Number of Transactions
* Transaction Amount

This helps identify seasonal payment trends.

---

## [8] Customer Analysis

The dashboard provides customer insights including:

* Gender-wise transactions
* Age Group analysis (if available)
* Customer payment behavior

---

## [9] Interactive Filters

Users can dynamically analyze data using filters such as:

* Bank
* City
* Transaction Type
* Payment Method
* Device
* Gender
* Month
* Transaction Status

All visuals update automatically based on selected filters.

---

## Business Benefits

* Monitor UPI transaction performance in real time.
* Identify leading banks and payment methods.
* Analyze customer payment behavior.
* Track transaction success and failure rates.
* Support strategic decisions using interactive analytics.
* Improve digital payment services through data-driven insights.

