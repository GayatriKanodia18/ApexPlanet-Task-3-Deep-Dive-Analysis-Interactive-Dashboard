# ApexPlanet Task 3 – Deep-Dive Analysis & Interactive Dashboarding

## Project Overview

This project was completed as part of the **ApexPlanet Data Analytics Internship – Task 3**.

The objective of this task was to perform a **deep-dive business analysis** and build an **interactive Power BI dashboard** capable of presenting key business performance indicators, customer segmentation insights, trends, and actionable business findings.

The project focuses on **Sales Performance Analysis and Customer Segmentation** using transactional sales data.

---

## Objective

The main objectives of this project were:

- Define and calculate key business KPIs.
- Perform deep-dive customer segmentation analysis.
- Identify customer groups based on their sales contribution.
- Analyze sales trends across different business dimensions.
- Build an interactive Power BI dashboard.
- Present meaningful business insights and recommendations.
- Document the complete analysis and dashboard development process.

---

## Dataset Overview

The dataset contains **1,000 sales transaction records** with **12 variables**.

### Dataset Columns

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the transaction |
| Customer_ID | Customer identifier |
| Customer_Name | Customer name |
| Age | Customer age |
| Gender | Customer gender |
| City | Customer city |
| Product | Purchased product |
| Category | Product category |
| Quantity | Quantity purchased |
| Unit_Price | Price per unit |
| Total_Sales | Total transaction sales value |

---

## Key Performance Indicators (KPIs)

Five core KPIs were defined for business performance monitoring.

### 1. Total Sales

**Formula:**

`Total Sales = SUM(Total_Sales)`

**Result:**

**₹139.40 Million**

**Business Rationale:**  
Measures the overall revenue generated from sales transactions.

---

### 2. Total Orders

**Formula:**

`Total Orders = DISTINCTCOUNT(Order_ID)`

**Result:**

**992**

**Business Rationale:**  
Measures the number of unique orders generated during the analysis period.

---

### 3. Average Order Value (AOV)

**Formula:**

`AOV = Total Sales / Total Orders`

**Result:**

**₹140.52K**

**Business Rationale:**  
Measures the average revenue generated per order and helps evaluate purchasing value.

---

### 4. Total Customers

**Formula:**

`Total Customers = DISTINCTCOUNT(Customer_ID)`

**Result:**

**947**

**Business Rationale:**  
Measures the number of unique customers represented in the dataset.

---

### 5. Total Quantity Sold

**Formula:**

`Total Quantity Sold = SUM(Quantity)`

**Result:**

**5,435**

**Business Rationale:**  
Measures the total number of product units sold.

---

# Deep-Dive Analysis – Customer Segmentation

## Segmentation Approach

Customer segmentation was selected as the key deep-dive business area.

Customers were classified according to their **total sales contribution**.

### Customer Segments

| Customer Segment | Sales Threshold |
|---|---:|
| High Value | ₹500,000 and above |
| Medium Value | ₹100,000 – ₹499,999 |
| Standard Value | Below ₹100,000 |

This approach helps identify high-value customers and understand how revenue is distributed across customer groups.

---

## Customer Segmentation Results

| Customer Segment | Customers | Sales Contribution |
|---|---:|---:|
| High Value | 9 | ₹54.28M |
| Medium Value | 167 | ₹57.49M |
| Standard Value | 771 | ₹76.48M |

### Key Findings

- **Standard Value customers** represent the largest customer base with **771 customers**.
- **Medium
