# Chocolate Company Sales Analysis

## Project Overview

The **Chocolate Company Sales Analysis** project is an interactive Power BI dashboard designed to explore sales performance across products, sales teams, salespeople, categories, customers, boxes sold and geographic markets. It also includes a second report page that presents sales and customer trends with short-term forecast visuals.

The report is organized into two pages:

- **Chocolate Sales Performance Analysis** – summarizes sales performance and compares salespeople, teams, products, categories and geographic markets.
- **Chocolate Sales Trend & Forecast** – examines the sales and customer trends over time and presents forecast visuals for the following three months.

## Project Objectives

- Monitor overall sales performance and box sales.
- Compare sales performance across teams and individual salespeople.
- Identify leading products and product categories.
- Compare sales and box volumes across geographic markets.
- Explore sales and customer trends over time.
- Use report filters to explore performance across teams, categories, countries and dates.

## Dashboard Preview

### Page 1 – Chocolate Sales Performance Analysis

![Chocolate Sales Performance Analysis](screenshots/Chocolate_Sales_Performance_Analysis.png)

This page presents several complementary views of sales performance:

- **Top Sales Persons** – a table comparing salespeople by sales amount, boxes sold and amount per box, with profile pictures.
- **Sales by Team** – compares sales amounts across the four sales teams.
- **Total Boxes by Geography** – compares box volumes across countries.
- **Top-selling Products** – visualizes the contribution of leading products.
- **Sales by Category** – compares sales across product categories.
- **Sales by Geography** – compares sales across geographic markets.

The page includes date controls and team-selection buttons to support interactive exploration.

### Page 2 – Chocolate Sales Trend & Forecast

![Chocolate Sales Trend and Forecast](screenshots/Chocolate_Sales_Trend_Forecast.png)

The second page focuses on time-based analysis:

- **Sales Trend & Forecast of Next 3 Months** – displays historical sales trend and a forecast visual extending into the following three months.
- **Customer Trend & Forecast of Next 3 Months** – displays the historical customer trend and its forecast visual.
- **Filters** – team, category, country and date filters support focused analysis.

The forecast visuals are presented as they appear in the dashboard. The forecast algorithm and configuration are not independently documented in the supplied screenshots.

## Data Model

The model consists of four tables:

- **sales** – transaction-level sales information, including amount, boxes, customers, date, geography, product and salesperson.
- **people** – salesperson attributes, including salesperson name, team and picture.
- **products** – product attributes, including product, category and size.
- **locations** – geographic attributes, including geography and region.

The model screenshot shows the supporting tables connected to the sales table through relationships.

![Power BI Data Model](screenshots/Chocolate_Sales_Data_Model.png)

## Data Structure

### sales table

Visible fields include:

- Amount
- Boxes
- Customers
- Date
- Geography
- Product
- Sales Person
- Total Amount
- Total Boxes
- Amount per Boxes

### people table

- Picture
- Sales person
- Team

### products table

- Category
- Product
- Size

### locations table

- Geo
- Region

## Power BI Fields

The screenshots below document the fields available in the Power BI data pane.

![Power BI Fields](screenshots/Chocolate_Sales_Fields.png)

## Source Data

The project source screenshots show the sales dataset and supporting lookup data used by the report.

### Sales data

![Sales Source Data](screenshots/Chocolate_Sales_Source_Data.png)

The visible sales source data includes salesperson, geography, product, date, amount, customers and boxes.

### Supporting data

![Supporting Data](screenshots/Chocolate_Sales_Other_Data.png)

The supporting dataset contains product attributes, geographic information, sales-team assignments and image URLs associated with salespeople.

## DAX Measures

Three measures were created for the dashboard.

### 1. Amount per Boxes

```DAX
Amount per Boxes = [Total Amount]/[Total Boxes]
```

Calculates the amount per box using the total amount and total boxes measures.

### 2. Total Amount

```DAX
Total Amount = SUM(sales[Amount])
```

Calculates the sum of sales amount.

### 3. Total Boxes

```DAX
Total Boxes = SUM(sales[Boxes])
```

Calculates the total number of boxes sold.

## Analytical Use Cases

The dashboard can help explore questions such as:

- Which salespeople generate the highest sales amounts?
- How do sales teams compare with one another?
- Which products contribute the most to sales?
- How do product categories compare?
- Which geographic markets generate the highest sales amounts or box volumes?
- How do sales and customer counts change over time?
- What direction do the dashboard's forecast visuals suggest for the next three months?

## Tools & Technologies

- **Microsoft Power BI** – dashboard development, report visuals, interactive filtering and data-model presentation.
- **DAX** – calculated measures for sales amount, box volume and amount per box.
- **Data Modeling** – organizing sales data and supporting lookup tables.

## Repository Structure

```text
Chocolate_Company_Sales_Analysis/
├── dashboard/
│   └── Chocolate Company Sales Analysis Dashboard.pbix
├── documentation/
│   └── Chocolate_Company_Sales_Analysis_Case_Study.pdf
├── screenshots/
│   ├── Chocolate_Sales_Performance_Analysis.png
│   ├── Chocolate_Sales_Trend_Forecast.png
│   ├── Chocolate_Sales_Data_Model.png
│   ├── Chocolate_Sales_Source_Data.png
│   ├── Chocolate_Sales_Other_Data.png
│   └── Chocolate_Sales_Fields.png
└── README.md
```

## Case Study Report

A detailed case study describing the dashboard, visual analysis, data model, source-data structure, DAX measures and analytical use cases is available in the `documentation` folder.

## Author

**Kazi Mahfujur Rahman**
