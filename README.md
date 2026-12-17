<div align="center">

# 🛍️ MYNTRA SALES & INVENTORY ANALYTICS
## POWER BI INTERACTIVE DASHBOARD

### ✨ Transforming E-Commerce Data into Business Insights ✨

<br>

![Power BI](https://img.shields.io/badge/POWER%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/DOMAIN-E--COMMERCE-FF4B91?style=for-the-badge)
![Project](https://img.shields.io/badge/PROJECT-DATA%20ANALYTICS-6C63FF?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge)

<br>

# 👨‍🎓 PROJECT SUBMITTED BY
# **SUMIT KASWALA**

### 👨‍🏫 PROJECT GUIDED BY
# **GIRISH SIR**

<br>

| PROJECT DETAILS | INFORMATION |
|:---|:---|
| **Project Title** | Myntra Sales & Inventory Analytics Dashboard |
| **Student Name** | **Sumit Kaswala** |
| **Guide Name** | **Girish Sir** |
| **Main Technology** | Microsoft Power BI |
| **Project File** | `project2.pbix` |
| **Project Domain** | E-Commerce & Business Intelligence |
| **Report Pages** | 2 |
| **Project Type** | Interactive Data Analytics Dashboard |

<br>

### 📊 EXPLORE DATA • DISCOVER TRENDS • GENERATE INSIGHTS

</div>

---

# 📌 TABLE OF CONTENTS

1. [Introduction](#-introduction)
2. [About the Project](#-about-the-project)
3. [Project Vision](#-project-vision)
4. [Project Objectives](#-project-objectives)
5. [Dashboard Overview](#-dashboard-overview)
6. [Key Dashboard Features](#-key-dashboard-features)
7. [Data Model & Tables](#-data-model--tables)
8. [Business Questions](#-business-questions)
9. [Tools & Technologies](#-tools--technologies)
10. [Development Workflow](#-development-workflow)
11. [Data Analysis Concepts](#-data-analysis-concepts)
12. [How to Open the Project](#-how-to-open-the-project)
13. [Repository Structure](#-repository-structure)
14. [Learning Outcomes](#-learning-outcomes)
15. [Future Improvements](#-future-improvements)
16. [Challenges & Considerations](#-challenges--considerations)
17. [Acknowledgement](#-acknowledgement)
18. [About the Developer](#-about-the-developer)

---

# 🌟 INTRODUCTION

In today's digital world, e-commerce platforms generate large amounts of information through customer orders, product catalogs, seasonal sales, and inventory records. Understanding this information is important for evaluating business performance and identifying useful trends.

The **Myntra Sales & Inventory Analytics Dashboard** is an interactive Business Intelligence project developed using **Microsoft Power BI**. It brings different e-commerce data areas into a visual reporting environment.

The purpose of this project is to make business information easier to explore. Instead of depending only on raw data tables, users can review KPI cards, charts, category comparisons, brand analysis, order information, and inventory details.

This project demonstrates the practical use of data visualization and reporting techniques in an e-commerce business context.

# 🧾 ABOUT THE PROJECT

The project file, `project2.pbix`, contains a Power BI report with two report pages and a data model that includes multiple Myntra-related tables.

The report includes analysis based on order, brand, category, revenue, product, date, and inventory fields. It also contains a dedicated measure table for report calculations and KPI values.

The report structure includes visuals for:
- Total revenue
- Total orders
- Order growth text
- Data-as-of information
- Brand-based order analysis
- Category-based order analysis
- Product distribution
- Order status
- Revenue by brand
- Revenue by city tier
- Inventory by product size

The exact values displayed by the dashboard depend on the data loaded in the PBIX file and the filters selected by the user.

# 🎯 PROJECT VISION

The vision of this project is to demonstrate how business data can be converted into clear, interactive, and useful visual information.

The dashboard aims to connect different parts of e-commerce reporting, including:
- Sales and revenue performance
- Order volume and order status
- Brand comparisons
- Product category distribution
- Seasonal order information
- Product catalog and inventory details

# 🚀 PROJECT OBJECTIVES

The major objectives of this project are:

1. **Understand E-Commerce Data** — explore order, product, brand, revenue, and inventory information.
2. **Build an Interactive Report** — present business information through Power BI visuals.
3. **Analyze Revenue** — provide a visual way to examine revenue measures.
4. **Explore Orders** — analyze order volume and order status.
5. **Compare Brands** — view brand-related order and revenue information.
6. **Study Product Categories** — understand the distribution of products across categories.
7. **Review Inventory** — explore inventory information by product size.
8. **Use Time-Based Analysis** — work with calendar and date fields.
9. **Improve Data Presentation** — make information easier to understand through visual reporting.
10. **Develop Practical Skills** — gain experience with Power BI and Business Intelligence concepts.

# 📊 DASHBOARD OVERVIEW

The PBIX file contains **two report pages**. The pages are named Page 1 and Page 2 in the report definition.

## 1️⃣ Sales & Order Overview

The first report page contains sales and order-related visuals.

### Main elements identified in the report

| Element | Purpose |
|:---|:---|
| Total Revenue | Displays the revenue measure |
| Total Orders | Displays the order-count measure |
| Order Growth Text | Displays a growth-related text measure |
| Data As of | Shows the report's data reference indicator |
| Brand Analysis | Explores orders by brand |
| Category Analysis | Explores orders by product category |
| Date Analysis | Uses calendar dates and sales-related fields |

### Brand analysis

The report uses a brand field from the festive orders table. The brand values visible in the report include:
- Levis
- Nike
- Puma
- Roadster

This analysis provides a way to compare the brands represented in the available data.

### Category analysis

The category field includes values such as:
- Perfume
- School Shoes
- Shirts
- Sneakers

The category visual helps users explore the product categories represented in the report.

### Date-based analysis

The report model includes a Calendar table with a Date field. Date-related visuals use calendar information alongside sales or quantity fields.

## 2️⃣ Product, Order & Inventory Analysis

The second report page contains product and order-related reporting elements.

### Order status

The report includes an Order_Status field and a Total Orders measure. This allows order information to be explored by status.

### Product distribution

The report includes a product distribution visual using Category and a Total Products measure.

### Product details

A table visual uses fields including:
- Product_Name
- Brand_Name
- Category
- Order_ID
- Net_Revenue

This provides a more detailed view of product and order information.

### Inventory by size

The report includes an inventory visual using:
- Size
- Inventroy

The field spelling `Inventroy` is retained as it appears in the report metadata. Consider renaming it to `Inventory` in the model if that is the intended field name and doing so will not break existing report references.

# ✨ KEY DASHBOARD FEATURES

## 💰 1. Revenue KPI

A Total Revenue measure is included in the report. It provides a headline view of revenue based on the model and current report context.

## 🛒 2. Order KPI

A Total Orders measure is included to summarize order volume.

## 📈 3. Order Growth Indicator

The report contains a measure named `order Groth Text`. It is used in the report as a growth-related text indicator.

## 🏷️ 4. Brand Comparison

Brand-based visuals use the available brand field to explore the brands represented in the order data.

## 🧩 5. Category Distribution

Category-based reporting helps users understand how products are distributed among the available categories.

## 📦 6. Product Details

The product detail visual brings together product, brand, category, order, and revenue fields.

## 📐 7. Inventory View

The inventory visual provides a way to inspect inventory values by product size.

## 📅 8. Calendar-Based Reporting

The model contains a Calendar table and Date field for time-related analysis.

# 🗂️ DATA MODEL & TABLES

The Power BI model contains the following table names, identified from the project model metadata.

| Table Name | Role / Available Information |
|:---|:---|
| `myntra_festive_orders` | Festive order information, including brand, category, city tier, order ID, order status, product name, and net revenue fields |
| `myntra_summer_orders` | Summer order data; the report references Quantity with calendar dates |
| `myntra_winter_orders` | Winter order data |
| `myntra_orders_master` | Master order information; report visuals reference Brand_Name, City_Tier, and Revenue Cr |
| `myntra_product_catalog` | Product catalog information |
| `myntra_product_catalog (2)` | Additional product catalog model table |
| `myntra_web_catalog` | Web catalog information |
| `Calendar` | Date table used for time-related reporting |
| `Measure Table` | Stores report measures such as Total Revenue, Total Orders, Total Products, Data As of, and order growth text |

### Important fields referenced by report visuals

| Field | Description |
|:---|:---|
| `Brand_Name` | Brand information |
| `Category` | Product category |
| `City_Tier` | City tier grouping |
| `Order_ID` | Order identifier |
| `Order_Status` | Order status |
| `Product_Name` | Product name |
| `Net_Revenue` | Net revenue field |
| `Revenue Cr` | Revenue measure/field used in a visual |
| `Selling_Price` | Selling price field |
| `Quantity` | Quantity field |
| `Date` | Calendar date |
| `Size` | Product size |
| `Inventroy` | Inventory field as named in the model |

*This section describes fields referenced by the report and model metadata. It does not assume that every listed field appears on every report page.*

# 🔍 BUSINESS QUESTIONS

The dashboard can help users explore questions such as:

1. What total revenue is shown under the current report filters?
2. How many orders are represented in the selected data?
3. How do the available brands compare?
4. Which product categories are included in the report?
5. How are orders distributed across order statuses?
6. What product information is available for detailed analysis?
7. How does revenue vary by brand?
8. How does revenue vary by city tier?
9. What inventory values are recorded for different sizes?
10. How can date fields be used to explore seasonal or time-based information?

# 🧰 TOOLS & TECHNOLOGIES

| Tool / Technology | How It Supports the Project |
|:---|:---|
| **Microsoft Power BI Desktop** | Creating and viewing the interactive report |
| **Power Query** | Data preparation and transformation, where used |
| **DAX** | Creating measures and calculations, where used |
| **Data Modeling** | Organizing tables and relationships |
| **Data Visualization** | Presenting information through report visuals |
| **Calendar Table** | Supporting date-based reporting |

# ⚙️ DEVELOPMENT WORKFLOW

The following workflow explains the typical stages involved in building and maintaining a Power BI dashboard like this one. It is a project guide, not a claim that every action is recorded in the PBIX file.

### STEP 1 — Understand the Business Requirement

Identify the main reporting areas:
- Sales and revenue
- Orders and order status
- Brands and categories
- Products and inventory
- Seasonal and date-based information

### STEP 2 — Review the Data

Understand the available tables and fields. Identify which fields describe orders, products, brands, dates, revenue, and inventory.

### STEP 3 — Prepare the Data

In Power Query, review:
- Column names
- Data types
- Blank or missing values
- Duplicate records
- Date formats
- Number formats
- Consistency of category and brand values

### STEP 4 — Organize the Data Model

Review the model tables and establish appropriate relationships where required. A calendar table can support consistent date-based reporting.

### STEP 5 — Create Measures

Create or review measures required for the report, such as:
- Total Revenue
- Total Orders
- Total Products
- Order Growth Text
- Data As of

The PBIX model contains measures with these names or related labels. Their exact DAX formulas should be reviewed in Power BI before documenting their calculation logic.

### STEP 6 — Create Visualizations

Choose suitable visuals for the information:
- KPI cards for headline measures
- Bar or column charts for comparisons
- Category visuals for product distribution
- Tables for detailed records
- Date visuals for time-based exploration

### STEP 7 — Design the Report Pages

Arrange the report visuals into clear sections. Use consistent titles, spacing, alignment, and formatting to make the report easier to read.

### STEP 8 — Validate the Dashboard

Check that:
- KPI values match the underlying data.
- Filters affect the intended visuals.
- Brand and category labels are readable.
- Date selections work correctly.
- Revenue and order measures use the intended fields.
- Inventory values are represented correctly.

### STEP 9 — Save and Share

Save the completed report as a `.pbix` file. Share the file with the intended audience using an appropriate method.

# 📚 DATA ANALYSIS CONCEPTS USED

### Business Intelligence

Business Intelligence helps convert business data into information that supports reporting and decision-making.

### Key Performance Indicators (KPIs)

KPIs summarize important business measures, such as revenue and order volume.

### Data Visualization

Charts, cards, and tables make it easier to identify patterns and compare values.

### Data Modeling

Data modeling organizes related information into tables and relationships so that report calculations can work consistently.

### Time-Based Analysis

Calendar dates allow users to explore information over a selected period.

# 💻 HOW TO OPEN THE PROJECT

Follow these steps to open the Power BI project:

1. Download the repository to your computer.
2. Install Microsoft Power BI Desktop.
3. Open the project folder.
4. Find `project2.pbix`.
5. Double-click the file or open it from Power BI Desktop.
6. Wait for the report and model to load.
7. Explore both report pages.
8. Select available filters and interact with the visuals.
9. If a data source warning appears, reconnect the required source or update its path.
10. Refresh the report if the required data sources are available.

> **Important:** A Power BI report may rely on imported data or external source paths. If a source is unavailable on another computer, the report may open without being able to refresh until the source is reconnected.

# 📁 REPOSITORY STRUCTURE

```text
Myntra-Sales-Inventory-Analytics/
│
├── project2.pbix
│   └── Power BI report and data model
│
└── README.md
    └── Project documentation
```

# 🏆 LEARNING OUTCOMES

By developing and exploring this project, I gained practical exposure to:

- Understanding an e-commerce reporting requirement.
- Exploring multiple related data tables.
- Working with sales and order-related fields.
- Understanding KPI-based reporting.
- Comparing brands and product categories.
- Exploring product and inventory information.
- Using date fields for time-based reporting.
- Understanding the role of Power BI measures.
- Designing interactive report pages.
- Presenting business information in a visual format.

# 🔮 FUTURE IMPROVEMENTS

The project can be extended with additional analysis and documentation:

1. **Monthly Revenue Trends** — add detailed month-wise revenue comparisons.
2. **Seasonal Comparison** — compare festive, summer, and winter order performance.
3. **Order Status Insights** — add more detailed status comparisons.
4. **Inventory Monitoring** — introduce clearly defined low-stock indicators.
5. **Product-Level Analysis** — add deeper product comparisons where data is available.
6. **Date Filters** — provide convenient year, quarter, and month selections.
7. **Customer Analysis** — add customer-level reporting if suitable customer data is available.
8. **Profit Analysis** — include cost and profit fields if those values are available.
9. **Documentation** — add a data dictionary and verified DAX measure definitions.
10. **Report Optimization** — review model relationships, measure efficiency, and visual performance.

# ⚠️ CHALLENGES & CONSIDERATIONS

Some important considerations when working with an e-commerce Power BI report include:

- Keeping brand and category names consistent.
- Ensuring that date fields use the correct data type.
- Checking relationships between order and product tables.
- Avoiding incorrect totals when combining multiple seasonal datasets.
- Confirming that KPI calculations match the business definition.
- Making sure that filters behave as expected.
- Maintaining readable report layouts.
- Checking the source connection before refreshing the report.

# 🙏 ACKNOWLEDGEMENT

I would like to express my sincere gratitude to **Girish Sir** for valuable guidance, support, and encouragement throughout this project.

His guidance helped me understand the practical importance of data analytics and business intelligence. Working on this project gave me an opportunity to explore Power BI report development and understand how business information can be presented through interactive visualizations.

I am also thankful to everyone who supported and encouraged me during the completion of this project.

# 👨‍💻 ABOUT THE DEVELOPER

<div align="center">

## **SUMIT KASWALA**

### Aspiring Data Analyst | Power BI Learner

Interested in data analysis, business intelligence, data visualization, and transforming raw information into meaningful insights.

**Project Guide: Girish Sir**

</div>

---

# ⭐ FINAL WORD

The **Myntra Sales & Inventory Analytics Dashboard** represents a practical learning journey into the world of Business Intelligence.

It demonstrates how e-commerce data can be organized and explored through interactive Power BI reports. By bringing together order, brand, category, revenue, product, date, and inventory information, the project provides a foundation for understanding business performance through data.

<div align="center">

## 🛍️ THANK YOU FOR VISITING!

### **CREATED BY SUMIT KASWALA**
### **GUIDED BY GIRISH SIR**

**DATA • INSIGHTS • VISUALIZATION • BUSINESS INTELLIGENCE**

</div>
