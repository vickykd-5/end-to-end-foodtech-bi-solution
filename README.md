# Zomato Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production--Ready-success?style=for-the-badge)

---

## Table of Contents

*   [1. Project Overview](#1-project-overview)
    *   [Business Objective](#business-objectives)
*   [2. Dashboard Preview Section](#2-dashboard-preview-section)
*   [3. Key Features](#3-key-features)
*   [4. Tools & Technology](#4-tools--technology)
*   [5. Data Cleaning & Transformatio](#5-data-cleaning--transformation)
*   [6. Data Modeling](#6-data-modeling)
*   [7. Business Insights](#7-business-insights)
*   [8. KPIs](#8-kpis)
*   [9. Business Value](#9-business-value)
*   [10. Installation & Usage](#10-installation--usage)
*   [11. Author & Contact](#11-author--contact)

## 1. Project Overview

This production-grade Business Intelligence solution transforms raw operational data from a multi-city food delivery ecosystem into actionable strategic insights. By integrating granular metrics across order volumes, restaurant networks, user demographics, and regional menus, this dashboard addresses a critical business problem: **optimizing supply-demand dynamics and maximizing gross merchandise value (GMV) in a highly competitive market.**

### Business Objectives
* **Identify Revenue Drivers:** Uncover top-performing culinary categories, cuisines, and high-value restaurant partners.
* **Optimize Operational Efficiencies:** Surface geographic order patterns and detect friction points like underperforming restaurants or negative margins.
* **Enhance Customer Segmentation:** Analyze demographic groups, marital statuses, and occupational trends to tailor localized marketing strategies.
* **Menu Engineering:** Evaluate menu pricing vs. localized demand to maximize average order value (AOV).

---

## 2. Dashboard Preview Section

### Executive Overview Page
![Executive Overview Dasboard](Screenshots/overview_dashboard.JPG)

### User Performance Dashboard
![User Performance Dasboard](Screenshots/user_performance_dashboard.JPG)

### City Performance Dashboard
![City Performance Dasboard](Screenshots/city_performance_dashboard.JPG)

---

## 3. Key Features

* **Dynamic Executive KPI Workspace:** High-impact metric cards tracking Total Revenue, Total Order Volume, and Average Order Value (AOV) with cross-filtered context.
* **Interactive Spatial & Categorical Filtering:** Multi-layer slicers for City, Cooking Category (Veg/Non-Veg), and Marital Status/Occupation to support quick root-cause analysis.
* **Advanced Data Cleaning via Power Query:** Automated ETL pipeline handles missing rating values and standardizes nested, multi-valued string variables (e.g., combined cuisine listings).
* **Robust Star-Schema Modeling:** A clean relational architecture that enforces optimal filtering paths and ensures lightning-fast visual rendering speeds.
* **Advanced DAX Measures:** Implements a dedicated measure repository utilizing decoupled metrics for precise execution of business logic.

---

## 4. Tools & Technology

* **BI & Visualization Platform:** Microsoft Power BI Desktop (Production Grade)
* **Data Transformation Engine:** Power Query (M Language) for ETL processes
* **Analytical Calculations:** Data Analysis Expressions (DAX) for robust measure engineering
* **Data Architecture:** Star Schema Data Modeling
* **Underlying Storage Format:** Flat CSV Datasets

---

## 5. Data Cleaning & Transformation

A comprehensive data quality assurance process was executed inside Power Query prior to visual report development:
* **Anomaly Correction:** Handled structural data errors, specifically filtering out negative transactional exceptions (e.g., anomalous entries like `sales_amount = -1`) to protect KPI validity.
* **Missing Value Handling:** Handled inconsistent textual strings within the restaurant ratings attributes by mapping placeholder terms like `"Too Few Ratings"` and non-numeric characters to standardized indices.
* **Structural Standardization:** Mapped relationships across conflicting primary keys across the structural datasets (`orders` to `restaurant` via surrogate identifiers).
* **Data Type Strictness:** Coerced all financial fields into Fixed Decimal Currency types and order timestamps into rigorous `YYYY-MM-DD` standard ISO date configurations.

---

## 6. Data Modeling

The analytical model uses a performance-optimized **Star Schema** architecture to ensure fast query times and accurate context propagation.

* **Fact Table:** `orders` houses core quantitative metrics (`sales_amount`, `sales_qty`).
* **Dimension Tables:** `users`, `restaurant`, `menu`, `food`, and `orders_Type` filter the core transactions table.
* **Relationship Cardinality:** 1:N (One-to-Many) uni-directional relationships ensure strict lookup validation and avoid ambiguity in calculated totals.

---

## 7. Business Insights

* **Demographic Target Core:** Data indicates that single students and corporate employees represent the highest transaction frequency cohorts. Marketing campaigns should focus budget spend on hyper-targeted mobile notifications during late-afternoon periods.
* **Geographic High-Performers:** Core metropolitan areas drive the majority of consistent order volume. However, Tier-2 cities demonstrate a higher Average Order Value (AOV), showing potential for regional delivery-network expansion.
* **Menu & Diet Preferences:** Structural cross-filtering highlights that items under the standard "Veg" category maintain high order stability across domestic regions, whereas specialty fusion cuisines drive premium single-order values.

---

## 8. KPIs

* **Total Gross Revenue:** Instant metric calculation aggregating global platform transactional billing figures.
* **Total Volume Ordered:** Absolute operational throughput counting consumer fulfillment actions.
* **Average Order Value (AOV):** Vital operational efficiency gauge calculating proportional ticket size across discrete consumer transactions.

---

## 9. Business Value

By providing clear visibility into operational data, this dashboard helps stakeholders make data-driven decisions:
* **Regional Operations Managers** can identify underperforming regions and optimize delivery coverage.
* **Marketing Directors** can target specific customer segments based on spending habits and preferences.
* **Procurement and Partnership Teams** can identify top-tier restaurant partners to negotiate better commission structures.

---

## 10. Installation & Usage

1.  **Prerequisites:** Install the latest desktop version of [Microsoft Power BI Desktop](https://powerbi.microsoft.com/).
2.  **Clone the Repository:**
    git clone [https://github.com/yourusername/food-delivery-analytics-powerbi.git](https://github.com/yourusername/food-delivery-analytics-powerbi.git)
3.  **Launch:** Navigate to the project directory and open `Zomato_Analysis_Dashboard.pbix`.
4.  **Data Refresh:** Ensure the underlying CSV files are located in the mapped source directory, or update the file paths within the Power Query Power BI interface to point to your local storage paths.

---

## 11. Author & Contact

**Author:** Vivek Deore

📧 Email: vivekkdeore001@gmail.com

🔗 LinkedIn: https://linkedin.com/in/your-profile

🔗 GitHub: https://github.com/yourusername

`#powerbi` `#dataanalytics` `#businessintelligence` `#datavisualization` `#dax` `#powerquery` `#etl` `#dashboards` `#analytics` `#datamodeling`
