# 🛒 Order & Sales Performance Dashboard

An interactive, end-to-end business intelligence project utilizing **Microsoft Excel** and **Microsoft Power BI** to analyze shipment, sales, and profit performance. The project transforms raw e-commerce order data into a multi-dimensional analytics solution, resolving shipping bottlenecks, tracking seasonal trends, and isolating high-value customer segments to empower data-driven decisions.

 🎯 Project Goals & Objectives
The core objective of this project is to model, visualize, and analyze order and shipment data to provide actionable recommendations for maximizing profit margins, optimizing shipping channels, and refining regional marketing efforts. 

By running two distinct phases—an **Exploratory Data Analysis (EDA) Phase in Excel** and an **Interactive Visualization Phase in Power BI**—the project demonstrates a professional BI pipeline that validates static aggregates before migrating to dynamic, cloud-ready dashboards.

 💼 The Business Problem
Modern e-commerce and logistics organizations handle thousands of shipments daily. Without structured analysis, businesses suffer from key challenges:
* **Profitability Blindspots**: Certain high-revenue categories generate high sales but incur negative profit due to excessive discounts.
* **Shipping Bottlenecks**: Ineffective shipping modes (e.g., standard vs. express) lead to delayed deliveries and lower customer satisfaction.
* **Regional Disparities**: Revenue varies heavily by geography, but marketing spend is rarely allocated based on true regional margins.
* **Lack of Self-Service BI**: Decision-makers are overwhelmed by raw sheets and need interactive, dynamic dashboards to answer custom queries instantly.

 🛠️ Technology Stack
* **Exploratory Analysis**: **Microsoft Excel** (Pivot Tables, Pivot Charts, VLOOKUP, Power Query) for initial data hygiene and verification.
* **Dynamic Visualization**: **Microsoft Power BI Desktop** (Data Modeling, Report Builder) for high-performance interactive storytelling.
* **Analytics Engine**: **DAX (Data Analysis Expressions)** for calculated metrics and custom business logic.
* **Data Source**: A rich Kaggle shipment dataset containing critical transactional attributes.

📈 Analytical Questions Addressed
To guide our BI architecture, the following four central business questions were formulated and answered across both platforms:

1. **Product Performance**: *Which product categories and sub-categories generate the highest sales and profit?*
2. **Customer Segmentation**: *Which customer segments (Consumer, Corporate, Home Office) contribute the most to overall revenue and profitability?*
3. **Logistics & Shipping**: *How do sales, profits, and discounts vary across regions and shipping modes?*
4. **Time & Seasonality**: *How do sales and profit trends change over time, and what are the seasonal peak periods?*

🔄 Data Preparation & EDA (Excel)
Before moving into Power BI, Excel was utilized as a sandbox environment to clean the data and verify initial hypotheses:
* **Data Auditing**: Checked order and shipping dates for format consistency, ensured logical correctness of positive values, and handled null/missing records.
* **Exploratory Modeling**: Constructed multiple **Pivot Tables** to cross-reference dimensions (Product Category vs. Segment vs. Ship Mode) and validated metrics against raw table totals.
* **Initial Plotting**: Generated clustered column charts, pie charts, and line graphs to establish a baseline of visual expectations.

| Step | Technique | Goal |
| :--- | :--- | :--- |
| **1** | Date Formatting | Standardized `Order Date` & `Ship Date` formats to enable time intelligence. |
| **2** | Value Integrity | Verified mathematical calculations for `Sales`, `Discount`, and `Profit` fields. |
| **3** | Pivot Analysis | Created multi-dimensional tables to identify preliminary customer behaviors. |

📊 Interactive Visualizations (Power BI)
The verified data model was imported into **Power BI Desktop** to design an executive-level single-page dashboard. The design uses high-contrast visuals, premium palettes, and intuitive interactive elements:

* **Executive KPI Cards**: Instant access to global KPIs: **Total Sales**, **Total Profit**, **Total Quantity Sold**, **Average Discount**, and **Average Delivery Days**.
* **Sales & Profit by Category**: Clustered column charts contrasting revenue against net profit.
* **Sub-Category Profitability Analysis**: Identifies top profit-contributing lines and highlights margin-draining sub-categories.
* **Customer Segment Breakdown**: A visual analysis of segment contributions (Consumer, Corporate, Home Office).
* **Interactive Regional Sales Map**: Geographic mapping of state-level sales, enabling fast regional insights.
* **Shipping Mode Assessment**: Examines total sales and discounts across Standard Class, Second Class, First Class, and Same Day shipping.
* **Temporal Sales & Profit Trend Lines**: Shows changes over months and years, pinpointing seasonal peaks.
* **Region/State Slicers**: Interactive dynamic filters allowing users to filter the entire dashboard by any region with a single click.

📐 Calculated Fields & DAX Formulas
To enrich the analytical capabilities of the Power BI dashboard, custom DAX measures and columns were created:

### 1. Profit Margin (%)
Measures the overall profitability percentage of sales transactions.
```dax
Profit Margin = DIVIDE(SUM('Sales Data'[Profit]), SUM('Sales Data'[Sales]), 0)
```

### 2. Shipping Days (Calculated Column)
Determines the processing time in days between when an order was placed and when it shipped.
```dax
Shipping Days = DATEDIFF('Sales Data'[Order Date], 'Sales Data'[Ship Date], DAY)
```

### 3. Average Delivery Days (Measure)
Aggregates the delivery duration column to show the overall logistics efficiency.
```dax
Avg Delivery Days = AVERAGE('Sales Data'[Shipping Days])
```

## 💡 Key Business Insights
Combining the Excel and Power BI analytical engines revealed consistent, high-value insights:

* **👑 High-Performing Categories**: **Office Supplies** emerged as the highest volume category. Among sub-categories, **Storage** showed strong performance across all customer segments.
* **✈️ Shipping Mode Dominance**: **Standard Class** shipping generated the vast majority of sales revenue, totaling **$1.4M**, proving to be the most popular logistical option.
* **📅 Seasonal Surges**: A dramatic sales peak occurred in **December 2021**, demonstrating the massive influence of holiday seasonality on purchase volume.
* **📍 Regional Goldmines**: **California** recorded the highest combined sales and profit of all states, representing a primary geography for marketing and expansion.
* **📈 Strategic Summary**: Office Supplies drives consistent volume, Standard Class shipping anchors logistical revenue, December brings crucial seasonal spikes, and California stands as the most profitable geography.


🚀 How to Get Started

### 📋 Prerequisites
* **For Excel Workbooks**: [Microsoft Excel 2016+](https://products.office.com/excel)
* **For Power BI Dashboards**: [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download)

### 📥 Run the Project Locally
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/order-sales-dashboard.git
   cd order-sales-dashboard
   ```
2. **Explore the Excel Model**:
   - Open `excel dashboard.xlsx`.
   - Click on the sheet tabs to inspect the **EDA**, **Pivot Tables**, and charts representing category and shipping analyses.
3. **Open the Power BI Dashboard**:
   - Open `sales dashboard.pbix` inside Microsoft Power BI Desktop.
   - Click **Refresh** to load the visual queries if required.
   - Use the **Region Slicer** on the left to dynamically filter and inspect specific state metrics.
4. **Watch the Demos**:
   - Watch `demo dashboard.mp4` for a rapid 1-minute visual guide of dashboard features.
   - Watch the [Full Video Presentation on YouTube](https://youtu.be/oPDj6z7v5Ok) for a detailed walkthrough of the business insights and dashboard functionality.

   [![Watch the Presentation](https://img.youtube.com/vi/oPDj6z7v5Ok/0.jpg)](https://youtu.be/oPDj6z7v5Ok)

---

## 🛡️ Social & Technological Considerations
* **Data Bias & Cleanliness**: Business intelligence results are only as good as the incoming data. This project highlights the critical importance of regular data audits, validating datatypes, and identifying outliers.
* **Privacy & Security**: In a commercial setting, transactional dashboards containing customer names or exact address coordinates must respect privacy laws (such as GDPR or CCPA) and implement Row-Level Security (RLS) to restrict view permissions.
* **Ethical Interpretation**: Dashboard storytelling should represent margins honestly—ensuring scales, axes, and discount rates are mapped accurately to prevent misleading stakeholders.


## 👥 Project Team & Contributions
* **Member 1 (Data Prep & Sales)**: Handled raw data import, verification, and exploratory pivot table creation for product sales.
* **Member 2 (Customer Segment)**: Formulated customer segment comparison charts, identifying core revenue drivers.
* **Member 3 (Regional & Logistics)**: Developed geographical state analysis and examined profit variation across shipping modes.
* **Member 4 (Trend Analysis & Storytelling)**: Modeled temporal sales trends, wrote the custom DAX measures, and compiled the final Power BI dashboard layout.

## 🏁 Conclusion
The **Order Sales Dashboard** successfully bridges exploratory analysis in Microsoft Excel with interactive visual storytelling in Microsoft Power BI. The dashboard isolates Standard Class as the primary shipping channel, pinpoints December as a peak seasonal bottleneck, and designates California as the most profitable market. This tool serves as a foundational resource for strategic business planners to optimize products, shipping routes, and marketing budgets.
