# UK Insurance Market Dashboard 🇬🇧

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2C2C2C?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

A 6-page Power BI dashboard analyzing the UK insurance market using real,
publicly available datasets from the FCA, ONS, and Kaggle — built on 6+ years
of hands-on experience analyzing performance, claims, and complaints data in
the insurance sector.

## ✅ Status: Complete

## Dashboard Pages
1. **Cover** — Project overview and data sources
2. **Inflation Tracker** — CPIH insurance price index, 2015–2026
3. **Value Measures** — FCA claims payout % by product, value ratings
4. **Insurer Complaints** — Top firms by complaint volume, group breakdown
5. **Motor Claims** — Risk analysis across 58k+ policies (age, fuel, vehicle)
6. **Market Trend** — UK-wide complaint volumes by financial sector, 2020–2025

## Key Insights
- Insurance prices have risen 73% since 2015 (CPIH Index)
- Travel add-on insurance pays out only 23% of premiums vs 129% for GAP insurance
- British Gas Services had 94.9% of complaints upheld in H1 2025
- Customers aged 65–75 file motor claims at more than double the rate of 35–44 year olds
- UK insurance complaints have fallen 34% from their 2020 peak

## Data Sources
- Financial Conduct Authority (FCA) — Value Measures & Complaints Data
- Office for National Statistics (ONS) — CPIH Insurance Index
- Kaggle — Insurance Claims Dataset

## Raw Data
The source datasets used to build the dashboard are available in [`data/`](data):
- `CPIH_INDEX_Insurance.xlsx` — ONS CPIH insurance price index
- `FCA_General_Insurance_Value_Measures_2024.xlsx` — FCA value measures by product
- `Firm_Level_Complaints_Data_2025H1.xlsx` / `Firm_Level_Complaints_Data_2025H2.xlsx` — FCA firm-level complaints data
- `Volume_of_Complaints_Received_2025H1.xlsx` / `Volume_of_Complaints_Received_2025H2.xlsx` — FCA complaint volumes by sector
- `Insurance_Claims_Data.xlsx` — Kaggle motor insurance claims dataset

## Tools
Power BI Desktop | Power Query | DAX

## Tech Highlights
- Built a normalized data model resolving multi-period (annual/quarterly/monthly)
  and duplicate-key source data
- Custom DAX measures: YoY change %, claim rate, value ratios, ranking functions
- Conditional formatting and custom theming across all 6 pages
- Resolved many-to-many relationship issues via Power Query merge strategy

## Skills Demonstrated
- **Data modeling & ETL** — Power Query transformations across seven heterogeneous
  FCA/ONS/Kaggle sources into a single, audit-ready star schema
- **DAX & analytics** — YoY trend, claims-payout ratio, and risk-segmentation
  measures used to support operational and strategic decision-making
- **Regulatory & quality-control reporting** — complaints and value-measures
  tracking modeled on real FCA compliance data, drawing on prior insurance
  audit and quality-assurance experience
- **Stakeholder-ready visualization** — a 6-page report designed for
  non-technical business audiences

## View the Dashboard
[Download .pbix](https://github.com/Susai23/UK-Insurance-Market-Dashboard/raw/main/UK_Insurance_Market_Dashboard.pbix) | [View PDF](https://github.com/Susai23/UK-Insurance-Market-Dashboard/blob/main/UK_Insurance_Market_Dashboard.pdf)

## Connect
[LinkedIn](https://www.linkedin.com/in/susairaj-anthony-692382169/) · [GitHub](https://github.com/Susai23) · susairaja24@gmail.com
