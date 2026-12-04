# 🛒 Maven Fuzzy Factory | E-Commerce Business Analytics

### End-to-End Data Analytics Project | Microsoft Excel, Power Query & Data Model

An end-to-end e-commerce business analytics project developed using **Microsoft Excel** to analyse website traffic, customer behaviour, marketing acquisition, conversion funnels, product performance, and profitability.

The project uses multiple related datasets to transform raw e-commerce data into actionable business insights through data cleaning, relational data modelling, exploratory analysis, KPI development, and interactive dashboard creation.

The final workbook contains four interactive dashboards supported by analytical worksheets and structured data tables.

---

## 🌐 GitHub Repository

**Repository:** [gpk2544/maven_fuzzy_analytics](https://github.com/gpk2544/maven_fuzzy_analytics)

**Workbook:** `Excel_Project_E-Commerce.xlsb`

The Excel workbook is hosted using **Git Large File Storage (Git LFS)** because of its large file size.

---

## 📸 Dashboard Preview

### DB1 | Executive Summary

![Executive Summary](images/db1.png)

### DB2 | Website Performance

![Website Performance](images/db2.png)

### DB3 | Marketing Acquisition

![Marketing Acquisition](images/db3.png)

### DB4 | Product Analysis

![Product Analysis](images/db4.png)

---

## 📂 Project Structure

```text
Maven_Fuzzy_Analytics/
│
├── images/
│   ├── db1.png
│   ├── db2.png
│   ├── db3.png
│   └── db4.png
│
├── Excel_Project_E-Commerce.xlsb
├── .gitattributes
└── README.md
```

---

## 📌 Project Overview

This project analyses the business performance of Maven Fuzzy Factory, an e-commerce business, using data covering website sessions, orders, products, order items, and refunds.

The objective is to understand how effectively the business attracts visitors, converts them into customers, generates revenue, and maintains profitability.

The analysis is organized into four interactive dashboards:

1. **Executive Summary:** Overall business performance through revenue, orders, conversion, and profitability KPIs.
2. **Website Performance:** Website engagement, landing-page performance, customer behaviour, and conversion funnel analysis.
3. **Marketing Acquisition:** Marketing channel, campaign, search engine, and customer acquisition performance.
4. **Product Analysis:** Product-level revenue, profitability, cross-selling, and refund analysis.

---

## 📊 Key Performance Indicators

| Metric | Result |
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

---

## 🏗️ Project Architecture & Methodology

The project follows a structured Excel analytics workflow:

```text
Raw E-Commerce Datasets
          |
          ▼
      Power Query
   Data Cleaning & Transformation
          |
          ▼
    Excel Data Model
  Relational Data Modelling
          |
          ▼
      PivotTables
   Analysis & KPI Calculations
          |
          ▼
      PivotCharts
          |
          ▼
  Interactive Dashboards
          |
          ▼
     Business Insights
```

**Data Preparation:** Power Query was used to import, clean, transform, and prepare the raw datasets.

**Data Modelling:** Excel Data Model was used to establish relationships between the five related datasets, enabling analysis across multiple business dimensions.

**Data Analysis:** PivotTables and Excel formulas were used to calculate KPIs, aggregate business metrics, and explore performance patterns.

**Visualization:** PivotCharts and interactive filters were used to develop four dashboards for business performance monitoring.

---

## 📚 Dataset & Data Sources

**Dataset:** Maven Fuzzy Factory E-Commerce Database

The project uses five related datasets representing different parts of the e-commerce business.

| Dataset | Description |
|---|---|
| `website_sessions` | Website traffic, session information, traffic sources, campaigns, and device types |
| `orders` | Customer orders and transaction information |
| `order_items` | Products purchased within orders, including revenue and cost information |
| `order_item_refunds` | Refund transactions and refund amounts |
| `products` | Product information and product-level attributes |

These datasets form the foundation of the Excel Data Model and allow website activity, customer transactions, product performance, and refunds to be analysed together.

**Analysis Period:** 2012–2015, based on the workbook's year-level analysis.

**Dataset Source:** [Maven Analytics](https://www.mavenanalytics.io/)

---

## 📈 Data Analysis

The project covers six major business analysis areas.

### 1. Executive Summary

Provides a consolidated view of overall business performance.

Key metrics include:
- Total Revenue and Gross Profit
- Website Sessions and Orders
- Conversion Rate
- Revenue Per Session
- Average Order Value
- Total Refund Amount
- Net Profit and Gross Margin

### 2. Website Performance Analysis

Evaluates how users interact with the website and progress through the purchasing journey.

Key analytical areas:
- Device-based traffic and conversion analysis
- Landing-page performance
- Customer retention and repeat-session behaviour
- Bounce rate analysis
- Page-level engagement
- Conversion funnel analysis

**Conversion Funnel**

The purchasing journey is divided into seven stages:

1. Landing
2. Products
3. Product Detail
4. Cart
5. Shipping
6. Billing
7. Order Complete

The analysis measures sessions reaching each stage and identifies customer drop-offs between consecutive stages.

### 3. Marketing Acquisition Analysis

Examines the effectiveness of different customer acquisition channels.

Key analytical areas:
- Marketing channel performance
- Search engine comparison
- Campaign performance
- New versus returning customers
- Sessions, orders, revenue, and conversion rates by acquisition source

Marketing channels include Paid Search Brand, Paid Search Non-Brand, Socialbook, and Direct / Unattributed Traffic.

### 4. Product Performance Analysis

Evaluates individual product contributions to overall business performance.

Key analytical areas:
- Product-wise revenue and profit
- Profit margins and revenue contribution
- Pareto analysis
- Primary product versus cross-sell performance
- Product interdependency
- Refund rates

### 5. A/B Testing Analysis

Includes a separate analytical section dedicated to website experimentation and evaluating performance differences between test variations.

### 6. Refund & Profitability Analysis

Examines the financial impact of refunds on overall business performance.

Key metrics include:
- Total number of refunds
- Total refund amount
- Average refund amount per item
- Gross profit
- Net profit
- Gross margin

---

## 🛠️ Tools & Technologies

| Category | Technologies |
|---|---|
| Spreadsheet & Analysis | Microsoft Excel |
| Data Cleaning | Power Query |
| Data Modelling | Excel Data Model |
| Data Aggregation | PivotTables |
| Visualization | PivotCharts |
| Calculations | Excel Formulas |
| Interactivity | Dashboard Filters |
| Version Control | Git & GitHub |
| Large File Management | Git LFS |

---

## 🎯 Skills Demonstrated

- Data cleaning and transformation using Power Query
- Relational data modelling using Excel Data Model
- Exploratory Data Analysis
- KPI development and business metric calculations
- E-commerce and marketing analytics
- Customer behaviour and conversion funnel analysis
- Product performance and profitability analysis
- Interactive dashboard development
- Business insight generation
- Git, GitHub, and Git LFS

---

## ⚙️ How to Access the Project

### 1. Clone the repository

```bash
git lfs install
git clone https://github.com/gpk2544/maven_fuzzy_analytics.git
```

### 2. Download the workbook

If the workbook appears as a small text pointer instead of the actual Excel file, execute:

```bash
git lfs pull
```

### 3. Open the workbook

Open `Excel_Project_E-Commerce.xlsb` using Microsoft Excel.

Navigate through the four dashboards and supporting analytical worksheets to explore the analysis.

---
## 📚 Dataset & Data Sources

**Dataset:** Maven Fuzzy Factory (Toy Store E-Commerce Database)

**Source:** Maven Analytics Data Playground

**Dataset Link:** [Toy Store E-Commerce Database](https://mavenanalytics.io/data-playground/toy-store-e-commerce-database)

The dataset contains related e-commerce tables covering website sessions, pageviews, orders, products, order items, and refunds. It provides data for analysing customer acquisition, website conversion, marketing performance, product sales, and profitability.

**Analysis Period:** March 2012 – March 2015.

---
## 👨‍💻 Project Information

| Detail | Description |
|---|---|
| Project Name | Maven Fuzzy Factory |
| Project Type | End-to-End Data Analytics Project |
| Domain | E-Commerce Analytics |
| Dataset | Maven Fuzzy Factory E-Commerce Database |
| Analysis Period | 2012–2015 |
| Primary Tool | Microsoft Excel |
| Data Preparation | Power Query |
| Data Modelling | Excel Data Model |
| Dashboards | 4 Interactive Dashboards |
| Primary Focus | Business Analytics & Data Visualization |

This project demonstrates how Microsoft Excel can be used beyond basic spreadsheets to clean and model relational datasets, perform business analysis, develop interactive dashboards, and generate actionable e-commerce insights.
