# Smart-City-Bike-Sharing-Availability-Utilization-Analysis

<p align="center">
  <img src="<img width="606" height="340" alt="bike-sharing-data DASHBOARD" src="https://github.com/user-attachments/assets/d742664b-5b2c-44f2-9706-712b01cb773a" />" width="100%" alt="Smart City Bike Sharing Dashboard">
</p>

## Project Overview
This project focuses on analyzing Smart City Bike Sharing data using Microsoft Power BI. The main objective is to understand bike availability, station capacity, station utilization, and station performance through interactive dashboards.

The project uses Power BI to transform raw bike-sharing data into meaningful insights that help understand bike distribution, station status, contract-wise performance, and availability trends over time.

## Project Objectives
- Import and explore the Excel dataset.
- Clean and transform data using Power Query.
- Extract Latitude and Longitude from the Position column.
- Extract Date and Time from the Last Update column.
- Create a Fact Table and Dimension Tables.
- Establish one-to-many relationships.
- Develop DAX measures for availability, capacity, and utilization.
- Design interactive dashboards to analyze bike-sharing performance.

## Tools & Technologies
- Microsoft Excel
- Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)

## Dataset Description
The dataset contains bike-sharing station information and availability details.

### Important Columns
- Number
- Name
- Address
- Position
- Banking
- Bonus
- Status
- Contract Name
- Bike Stands
- Available Bike Stands
- Available Bikes
- Last Update

## Data Cleaning & Transformation
The following operations were performed using Power Query:

- Removed blank and invalid records.
- Checked duplicate station identifiers.
- Handled missing values.
- Corrected column data types.
- Cleaned and standardized text columns.
- Split Position into Latitude and Longitude.
- Extracted Update Date and Update Time from Last Update.
- Prepared the data for analysis.

## Data Modeling
A star-schema data model was created using one fact table and three dimension tables.

### Fact Table
**Fact_Bike_Availability**
- Number
- Last Update
- Update Date
- Update Time
- Available Bikes
- Available Bike Stands
- Bike Stands
- Contract Name

### Dimension Tables
**Dim_Station**
- Number
- Name
- Address
- Latitude
- Longitude
- Banking
- Bonus
- Status
- Contract Name

**Dim_Contract**
- Contract Name

**Dim_Date**
- Date
- Year
- Quarter
- Month
- Month Number

### Relationships
- Dim_Station (1) → Fact_Bike_Availability (*)
- Dim_Contract (1) → Fact_Bike_Availability (*)
- Dim_Date (1) → Fact_Bike_Availability (*)

## DAX Measures
The following measures were developed:

- Total Available Bikes
- Total Available Bike Stands
- Total Bike Capacity
- Total Stations
- Average Available Bikes per Station
- Bike Utilization %
- Bike Occupancy %
- Open Stations
- Closed Stations

## Dashboard Features

### Key Performance Indicators (KPIs)
- Total Stations
- Total Available Bikes
- Total Bike Capacity
- Average Available Bikes
- Bike Utilization %

### Data Visualizations
1. Station Count by Capacity Category – Column Chart
2. City-wise Bike Utilization – Treemap
3. Bike Availability Trend Over Time – Area/Line Chart
4. Station-wise Available Bikes and Available Bike Stands – Stacked Bar Chart
5. Station Status Distribution – Doughnut Chart
6. Bike Availability by City – Map

### Interactive Features
- Status Slicer
- Year Slicer
- City Slicer
- Clear Slicers Button
- Interactive filtering and cross-highlighting

## Key Analysis
The dashboard helps to:
- Identify stations with high and low bike availability.
- Understand station capacity and utilization.
- Compare bike availability across cities and contracts.
- Monitor open and closed station distribution.
- Analyze bike availability trends over time.
- Identify stations that may require better bike distribution.

## Conclusion
This project demonstrates how Power BI can transform raw bike-sharing data into meaningful business insights. The interactive dashboard supports better understanding of station performance, bike availability, capacity utilization, and operational efficiency in smart-city transportation systems.

## Project Title
**SMART CITY BIKE SHARING – AVAILABILITY & UTILIZATION ANALYSIS**

** Prepared By: Anitha (Data Analyst)



