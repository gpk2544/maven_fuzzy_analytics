# Maven Fuzzy Factory | E-Commerce Business Analytics

An end-to-end e-commerce business analytics project developed using Microsoft Excel to analyse website traffic, customer behaviour, marketing acquisition, conversion funnels, product performance and profitability.

## 📌 Project Overview

This project analyses the business performance of Maven Fuzzy Factory, an e-commerce business, using multiple datasets covering website sessions, orders, products, order items and refunds.

The objective is to transform raw e-commerce data into actionable business insights by examining customer acquisition, website engagement, conversion performance, revenue generation and product profitability.

The project follows a structured data analytics workflow involving **data cleaning and transformation using Power Query, relational data modelling using Excel Data Model, exploratory analysis, KPI development and interactive dashboard creation.**

The final workbook contains four interactive dashboards supported by analytical worksheets and structured data tables.

---

## 🔗 GitHub Repository

**Repository:** [Maven Fuzzy Factory – E-Commerce Analytics](https://github.com/gpk2544/maven_fuzzy_analytics)

**Workbook:** `Excel_Project_E-Commerce.xlsb`

The Excel workbook is hosted using Git Large File Storage (Git LFS) because of its large file size.

### Repository Structure

```text
Maven_Fuzzy_Analytics/
│
├── Excel_Project_E-Commerce.xlsb
│
├── .gitattributes
│
└── README.md
```

### How to Access the Project

1. Clone the GitHub repository.
2. Ensure Git LFS is installed.
3. Download the Excel workbook.
4. Open `Excel_Project_E-Commerce.xlsb` using Microsoft Excel.
5. Navigate through the four dashboards and supporting analytical worksheets.

**Clone the repository:**

```bash
git lfs install
git clone https://github.com/gpk2544/maven_fuzzy_analytics.git
```

If the workbook appears as a small text pointer instead of the actual Excel file, execute:

```bash
git lfs pull
```

---

# 📊 Project Work & Methodology

## 🎯 Business Objectives

The analysis focuses on answering the following business questions:

- How effectively does website traffic convert into paying customers?
- At which stages of the purchasing journey do customers drop off?
- Which devices generate the highest conversion rates and revenue?
- Which marketing channels and campaigns generate the most valuable traffic?
- How do search engines compare in terms of acquisition and conversion?
- What is the difference in purchasing behaviour between new and returning customers?
- Which products contribute most to revenue and profitability?
- How do cross-selling relationships influence product performance?
- What is the financial impact of refunds on overall profitability?
- How can A/B testing help improve website performance?

## 🛠️ Tools & Technologies

| Tool / Technology | Application |
|---|---|
| Microsoft Excel | Data analysis and dashboard development |
| Power Query | Data cleaning, transformation and preparation |
| Excel Data Model | Relational data modelling and connecting multiple datasets |
| Excel Tables | Structured data management |
| PivotTables | Business metric aggregation and analysis |
| PivotCharts | Data visualization |
| Excel Formulas | KPI and business metric calculations |
| Interactive Filters | Exploring different analytical dimensions |
| Git & GitHub | Version control and project documentation |
| Git LFS | Hosting the large Excel workbook |

## 📂 Dataset Description

The project works with multiple related e-commerce datasets covering website activity, transactions, products and refunds.

### Data Tables

| Table | Description |
|---|---|
| `website_sessions` | Website traffic, session information, traffic sources, campaigns and device types |
| `orders` | Customer order and transaction information |
| `order_items` | Individual products purchased within orders, including revenue and cost information |
| `order_item_refunds` | Refund transactions and refund amounts |
| `products` | Product information and product-level attributes |

These five tables form the foundation of the Excel Data Model and are used throughout the analytical process.

**Analysis Period:** 2012–2015, as reflected in the workbook's year-level analysis.

## ⚙️ Data Preparation & Modelling

Before conducting the business analysis, the raw datasets were cleaned, transformed and organized into a relational data model.

### 1. Data Cleaning & Transformation using Power Query

Power Query was used to prepare the raw datasets for analysis.

Key activities included:

- Importing multiple raw datasets into Power Query.
- Inspecting dataset structures and column data types.
- Cleaning and transforming the datasets.
- Preparing structured tables for analytical use.
- Loading the transformed datasets into the Excel Data Model.

This process established a consistent data foundation for subsequent analysis and dashboard development.

### 2. Relational Data Modelling using Excel Data Model

An Excel Data Model was developed to connect the five related datasets.

The model incorporates:

- Website Sessions
- Orders
- Order Items
- Order Item Refunds
- Products

Relationships between these tables allow information from different datasets to be analysed together.

The data model provides a centralized analytical foundation for building PivotTables, calculating business metrics and developing interactive dashboards.

### 3. Analytical Workflow

The project follows a structured end-to-end analytics workflow:

1. **Data Import:** Import raw e-commerce datasets.
2. **Data Cleaning:** Clean and transform datasets using Power Query.
3. **Data Modelling:** Establish relationships between datasets using Excel Data Model.
4. **Data Analysis:** Perform business analysis using PivotTables and Excel formulas.
5. **Data Visualization:** Develop PivotCharts and interactive dashboards.
6. **Business Insights:** Interpret analytical findings and identify business opportunities.

**Overall Workflow:**

`Raw Data → Power Query → Data Model → PivotTables → Dashboards → Business Insights`

## 📈 Data Analysis & Methodology

The analysis is organized into six major business-focused areas.

### 1. Executive Summary

A consolidated overview of the business's key performance indicators.

**Metrics include:**

- Total Revenue
- Total Website Sessions
- Total Orders
- Conversion Rate
- Revenue Per Session
- Average Order Value
- Gross Profit
- Total Refund Amount
- Net Profit
- Gross Margin

This dashboard provides a high-level understanding of overall business performance.

### 2. Website Performance Analysis

Evaluates how users interact with the website and progress through the purchasing journey.

**Key analytical areas:**

- Device-based traffic and conversion analysis.
- Website landing-page performance.
- Customer retention and repeat-session behaviour.
- Bounce rate analysis.
- Page-level engagement.
- Conversion funnel analysis.

**Conversion Funnel**

The purchasing journey is divided into seven stages:

1. Landing
2. Products
3. Product Detail
4. Cart
5. Shipping
6. Billing
7. Order Complete

The analysis measures the number of sessions reaching each stage and identifies customer drop-offs between consecutive stages.

### 3. Marketing Acquisition Analysis

Examines the effectiveness of different customer acquisition channels.

**Key dimensions:**

- Marketing channel performance.
- Search engine comparison.
- Campaign performance.
- New versus returning customers.
- Sessions, orders, revenue and conversion rates by acquisition source.

Marketing channels analysed include:

- Paid Search Brand
- Paid Search Non-Brand
- Socialbook
- Direct / Unattributed Traffic

The objective is to understand which acquisition sources generate traffic that translates into actual business revenue.

### 4. Product Performance Analysis

Evaluates individual product contributions to overall business performance.

**Key analytical areas:**

- Product-wise revenue.
- Product-wise profit.
- Profit margins.
- Revenue contribution.
- Pareto analysis.
- Primary product versus cross-sell performance.
- Product interdependency.
- Refund rates.

This analysis helps identify high-performing products and understand how product combinations influence purchasing behaviour.

### 5. A/B Testing Analysis

Includes a separate analytical section dedicated to A/B testing.

The purpose is to examine website experimentation and evaluate differences in performance between test variations.

### 6. Refund & Profitability Analysis

Evaluates the financial impact of product refunds.

**Metrics include:**

- Total number of refunds.
- Total refund amount.
- Average refund amount per item.
- Gross profit.
- Net profit.
- Gross margin.

This provides a more complete picture of business performance beyond gross revenue alone.

## 📊 Key Performance Indicators

The following KPIs are calculated and presented in the workbook.

| KPI | Result |
|---|---:|
| Total Revenue | $1,938,509.75 |
| Total Website Sessions | 472,871 |
| Total Orders | 32,313 |
| Conversion Rate | 6.83% |
| Revenue Per Session | $4.10 |
| Average Order Value | $59.99 |
| Gross Profit | $1,216,139.50 |
| Total Refund Amount | $85,338.69 |
| Net Profit | $1,130,800.81 |
| Gross Margin | 63% |

## 🔍 Key Business Insights

### 1. Device Performance

Desktop traffic accounts for 69.16% of website sessions and 86.05% of orders.

| Metric | Desktop | Mobile |
|---|---:|---:|
| Sessions | 69.16% | 30.84% |
| Orders | 86.05% | 13.95% |
| Conversion Rate | 8.50% | 3.09% |

Desktop visitors demonstrate a considerably higher conversion rate than mobile visitors.

**Business Implication:** Improving the mobile purchasing experience could provide an opportunity to increase conversions.

### 2. Marketing Channel Performance

Paid Search Non-Brand generates the largest volume of sessions and revenue among the listed acquisition channels.

| Marketing Channel | Sessions | Orders | Revenue |
|---|---:|---:|---:|
| Paid Search Brand | 41,243 | 3,212 | $194,839.70 |
| Paid Search Non-Brand | 337,615 | 22,640 | $1,349,977.69 |
| Socialbook | 10,685 | 343 | $22,259.93 |
| Direct / Unattributed | 83,328 | 6,118 | $371,433.03 |

Paid Search Brand has a conversion rate of 7.79%, while Paid Search Non-Brand has a conversion rate of 6.71%.

**Business Implication:** Marketing performance should be evaluated using both acquisition volume and conversion efficiency rather than traffic volume alone.

### 3. Conversion Funnel

The website records 472,871 landing sessions, of which 32,313 eventually result in completed orders.

The largest absolute customer drop-off occurs between the Landing and Products stages.

The analysis also tracks conversion between each consecutive stage to identify potential friction in the purchasing journey.

**Business Implication:** Identifying stages with significant customer drop-offs can help prioritize website optimization opportunities.

### 4. Customer Retention

The workbook distinguishes between new and returning customers.

| Customer Type | Sessions | Orders | Conversion Rate |
|---|---:|---:|---:|
| New | 394,318 | 26,164 | 6.64% |
| Returning | 78,553 | 6,149 | 7.83% |

Returning visitors demonstrate a higher conversion rate than new visitors.

**Business Implication:** Retention initiatives and repeat-customer engagement may help improve overall conversion performance.

### 5. Product Performance

The four products analysed are:

- The Original Mr. Fuzzy
- The Forever Love Bear
- The Birthday Sugar Panda
- The Hudson River Mini Bear

The Original Mr. Fuzzy contributes the largest share of product revenue.

The workbook also examines product-level profit, margins, refunds and primary versus cross-sell relationships.

**Business Implication:** Understanding product-level revenue and profitability can help identify high-performing products and opportunities for cross-selling.

## 📊 Dashboards & Visualizations

The workbook contains four main interactive dashboard views.

| Dashboard | Focus | Description |
|---|---|---|
| DB1 | Executive Summary | Overall business performance and KPIs |
| DB2 | Website Performance | Traffic, engagement, conversion and customer behaviour |
| DB3 | Marketing Acquisition | Acquisition channels, campaigns and marketing performance |
| DB4 | Product Analysis | Product revenue, profitability and cross-selling |

### Supporting Analytical Worksheets

The dashboards are supported by additional analytical worksheets:

- D1
- D2
- D3
- D4
- Bounce Rate
- Marketing Analysis
- A/B Testing

These worksheets contain supporting calculations and summarized data used throughout the dashboards.

## 💡 Skills Demonstrated

**Data Preparation & Management**

- Data Cleaning
- Data Transformation
- Power Query
- Relational Data Modelling
- Excel Data Model
- Structured Data Management

**Data Analysis**

- Exploratory Data Analysis
- E-commerce Business Analytics
- KPI Development
- Data Aggregation
- Conversion Funnel Analysis
- Marketing Performance Analysis
- Customer Behaviour Analysis
- Product Profitability Analysis
- Refund Analysis

**Business Intelligence & Visualization**

- PivotTables
- PivotCharts
- Interactive Dashboards
- Data Visualization
- Business Performance Monitoring
- Business Insight Generation

**Version Control & Documentation**

- Git
- GitHub
- Git Large File Storage (Git LFS)
- Project Documentation

## 👨‍💻 Author

**Krishnesh GP**

B.Tech – Artificial Intelligence and Data Science

GitHub: [@gpk2544](https://github.com/gpk2544)

---

*This project demonstrates an end-to-end application of Microsoft Excel for transforming raw e-commerce data into structured analytical models, interactive dashboards and actionable business insights.*
