# ApexPlanet Task 3 – Deep-Dive Analysis & Interactive Dashboarding

## 📊 Project Overview

This project was completed as part of the **ApexPlanet Data Analytics Internship – Task 3**.

The objective of this task was to perform a **deep-dive business analysis** and build an **interactive Power BI dashboard** capable of presenting key business performance indicators, customer segmentation insights, trends, and actionable business findings.

The project focuses on **Sales Performance Analysis and Customer Segmentation** using transactional sales data.

---

## 🎯 Objective

The main objectives of this project were to:

- Define and calculate key business KPIs.
- Perform deep-dive customer segmentation analysis.
- Identify customer groups based on their sales contribution.
- Analyze sales trends across different business dimensions.
- Build an interactive Power BI dashboard.
- Present meaningful business insights and recommendations.
- Document the complete analysis and dashboard development process.

---

## 📁 Dataset Overview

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

## 🔑 Key Performance Indicators (KPIs)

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

# 🔍 Deep-Dive Analysis – Customer Segmentation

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

## 📈 Customer Segmentation Results

| Customer Segment | Customers | Sales Contribution |
|---|---:|---:|
| High Value | 9 | ₹54.28M |
| Medium Value | 167 | ₹57.49M |
| Standard Value | 771 | ₹76.48M |

### Key Findings

- **Standard Value customers** represent the largest customer base with **771 customers**.
- **Medium Value customers** include **167 customers** and contribute significant revenue.
- Only **9 High Value customers** were identified.
- The High Value segment generates substantial sales despite representing a very small customer base.
- The analysis highlights the importance of retaining high-value customers while developing strategies to increase the value of medium and standard customers.

---

# 📊 Power BI Dashboard

The project includes an interactive Power BI dashboard designed to provide a consolidated view of sales performance and customer segmentation.

### Dashboard KPIs

The dashboard displays:

- Total Sales
- Total Orders
- Average Order Value
- Total Customers
- Total Quantity Sold

### Dashboard Analysis

The dashboard includes visual analysis of:

- Monthly Sales Trend
- Sales by City
- Sales by Age Group
- Total Customers by Customer Segment
- Sales by Category
- Sales by Product
- Sales by Gender
- Customer Sales by Customer Segment

---

## 📌 Dashboard Preview

![Final Dashboard](Final%20Dashboard.png)

---

## 💡 Key Business Insights

### 1. Strong Overall Sales Performance

The business generated approximately **₹139.40M in total sales**, indicating significant overall transaction value.

### 2. Customer Base

The dataset contains **947 unique customers**, providing a broad customer base for segmentation and targeted marketing.

### 3. Customer Segmentation

The customer base is concentrated in the Standard Value segment, while the High Value segment contains only a small number of customers.

### 4. High-Value Customer Opportunity

Although the High Value segment contains only **9 customers**, these customers generate substantial sales. This indicates that customer retention and relationship management for this segment should be a priority.

### 5. Category Performance

**Electronics** is the highest-performing product category in terms of sales, making it an important contributor to overall revenue.

### 6. Product Performance

Products such as **Laptop, Mobile, and Book** demonstrate strong sales performance compared with several other products.

### 7. Gender Analysis

The dashboard allows comparison of sales performance between male and female customers and supports targeted customer engagement strategies.

---

# 💼 Business Recommendations

Based on the deep-dive analysis, the following recommendations can be considered:

### 1. Retain High-Value Customers

Develop loyalty programs, personalized offers, and relationship management strategies for High Value customers.

### 2. Convert Medium-Value Customers

Identify Medium Value customers with increasing purchase activity and provide targeted offers to encourage them to move into the High Value segment.

### 3. Increase Standard Customer Value

Use personalized promotions, cross-selling, and product recommendations to increase the average spending of Standard Value customers.

### 4. Focus on High-Performing Categories

Continue monitoring high-performing categories such as Electronics and identify opportunities for additional product expansion.

### 5. Monitor Sales Trends

Use the monthly sales trend to identify periods of high and low performance and support better campaign and inventory planning.

---

# 🛠️ Tools & Technologies

The project was developed using:

- **Microsoft Excel** – Data analysis and customer segmentation
- **Power BI** – Interactive dashboard and visualization
- **DAX** – KPI calculations and analytical measures
- **GitHub** – Project documentation and version management

---

# 📂 Project Files

| File | Description |
|---|---|
| `ApexPlanet_Task-3_Deep-Dive-Analysis_Interactive-Dashboard.pbix` | Power BI interactive dashboard |
| `ApexPlanet_Task3.xlsx` | Excel-based analysis and customer segmentation |
| `ApexPlanet_Task_3_Deep-Dive_Analysis_Report.docx` | Detailed Task 3 analysis report |
| `Final Dashboard.png` | Final Power BI dashboard preview |

---

# 📋 Task 3 Deliverables

### Completed Deliverables

- [x] Define 3–5 Core KPIs
- [x] Define KPI formulas
- [x] Document KPI business rationale
- [x] Perform deep-dive business analysis
- [x] Select Customer Segmentation as deep-dive area
- [x] Build interactive Power BI dashboard
- [x] Create KPI cards
- [x] Analyze customer segments
- [x] Document business insights
- [x] Provide business recommendations
- [x] Create deep-dive analysis report
- [x] Upload project files to GitHub

---

# 📊 Dashboard Structure

The final dashboard follows a structured business intelligence layout:

### KPI Layer

- Total Sales
- Total Orders
- Average Order Value
- Total Customers
- Total Quantity Sold

### Trend & Performance Layer

- Monthly Sales
- Sales by City
- Sales by Age Group

### Customer & Product Analysis Layer

- Customer Segmentation
- Sales by Category
- Sales by Product
- Sales by Gender
- Customer Sales by Segment

---

# 🔄 Analytical Process

```text
Raw Sales Dataset
        ↓
Data Cleaning & Validation
        ↓
KPI Definition
        ↓
KPI Calculation
        ↓
Customer-Level Sales Aggregation
        ↓
Customer Segmentation
        ↓
Deep-Dive Analysis
        ↓
Power BI Dashboard
        ↓
Business Insights
        ↓
Recommendations
