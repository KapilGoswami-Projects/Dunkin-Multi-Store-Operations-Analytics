
# Dunkin’ | Multi-Store Operations Analytics

![Executive Operations Dashboard](Executive_Operations_Dashboard.png)

## Video Demonstration

[Watch the narrated Power BI dashboard demonstration on LinkedIn](https://lnkd.in/p/g7QuPcgu)

## Project Overview

An end-to-end business intelligence portfolio project developed to analyze the operational and financial performance of five simulated Dunkin’ store locations.

This project combines my business operations experience with data analytics to demonstrate how business intelligence can support effective decision-making.

## Tools & Technologies

- Microsoft Power BI Desktop
- MySQL
- SQL
- Power Query
- DAX
- Relational Data Modeling
- Data Visualization

## Business Objectives

- Monitor sales and profitability.
- Compare store-level performance.
- Analyze labor costs and employee productivity.
- Identify bakery waste reduction opportunities.
- Evaluate drive-thru service efficiency.
- Support data-driven operational decisions.

## Executive Dashboard Results

| Key Performance Indicator | Result |
|---|---:|
| Net Sales | $2.57M |
| Gross Profit | $1.83M |
| Total Orders | 399,509 |
| Gross Margin | 71.51% |
| Sales vs Target | 109.75% |
| Average Ticket | $6.42 |
| Labor Cost | 36.29% |
| Bakery Waste Rate | 5.76% |
| Average Drive-thru Service Time | 134.6 seconds |

## Power BI Report Pages

1. Executive Operations Dashboard
2. Executive Overview
3. Sales & Channel Analysis
4. Product Performance
5. Labor & Productivity
6. Bakery Inventory & Waste
7. Drive-thru Performance
 
## Dashboard Gallery

| Executive Overview | Sales & Channel Analysis |
|:---:|:---:|
| [![Executive Overview](Executive_Overview.png)](Executive_Overview.png) | [![Sales & Channel Analysis](Sales_Channel_Analysis.png)](Sales_Channel_Analysis.png) |

| Product Performance | Labor & Productivity |
|:---:|:---:|
| [![Product Performance](Product_Performance.png)](Product_Performance.png) | [![Labor & Productivity](Labor_Productivity.png)](Labor_Productivity.png) |

| Bakery Inventory & Waste | Drive-thru Performance |
|:---:|:---:|
| [![Bakery Inventory & Waste](Bakery_Inventory_Waste.png)](Bakery_Inventory_Waste.png) | [![Drive-thru Performance](Drive_Thru_Performance.png)](Drive_Thru_Performance.png) |

*Click any dashboard image to view it individually.*



## Data Architecture

MySQL → Power Query → Data Model → DAX Measures → Interactive Power BI Reports

The relational data model consists of four fact tables and five dimension tables.

## Key Features

- Interactive date and store slicers
- Synchronized filters
- Dynamic KPI cards
- Conditional formatting
- Executive performance scorecard
- Cross-filtering and report navigation
- Store-level performance comparisons

## Key Business Insights

- Overall sales exceeded the simulated target by 9.75%.
- Demo Store 01 generated the highest net sales.
- Demo Store 04 presented opportunities to improve labor efficiency, bakery waste and drive-thru service time.
- Demo Store 03 achieved the fastest average drive-thru service time.

## Project Files

| File | Description |
|---|---|
| [Power BI Report](Dunkin_Operations_Analytics_V1.pbix) | Interactive Power BI report and data model |
| [MySQL Database](Dunkin_Operations_Database.sql) | Database structure and synthetic data |
| [PDF Report](Dunkin_Operations_Analytics_V1.pdf) | Complete seven-page Power BI report |
| [Portfolio Presentation](Dunkin_Operations_Analytics_Portfolio_Illustrated.pdf) | Professional illustrated project presentation |

## Dataset Overview

- 5 simulated store locations
- 9 relational database tables
- 199,326 total database records
- 178,118 sales records
- 20 products
- 4 sales channels
- Analysis period: June–November 2026

## How to Run This Project

1. Download or clone this GitHub repository.
2. Install MySQL Server and Microsoft Power BI Desktop.
3. Create a new, empty MySQL database:

   ```sql
   CREATE DATABASE dunkin_operations_demo;
   ```

4. Import the provided SQL file into the new database.
5. Open the PBIX file in Power BI Desktop.
6. Update the data source connection and enter your own MySQL credentials if required.
7. Refresh the data and explore the interactive dashboards.

**Note:** The SQL file contains synthetic data only. Do not import it into an existing production database. No database credentials are included.

## Project Author

**Kapil Goswami**

Business Operations | Data Analytics | Business Intelligence

## Disclaimer

This is an independent educational and professional portfolio project using synthetic data for demonstration purposes. It does not contain confidential or official Dunkin’ business data and is not affiliated with Dunkin’.
