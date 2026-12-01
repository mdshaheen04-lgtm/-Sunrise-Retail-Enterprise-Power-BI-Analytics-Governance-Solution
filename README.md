 Sunrise Retail — Enterprise Power BI Analytics & Governance Solution

Executive Summary
An end-to-end Business Intelligence implementation developed for "Sunrise Retail", a multi-region retail chain. This project demonstrates the full Power BI lifecycle—from raw transactional ingestion and star-schema semantic modeling in **Power BI Desktop** to executive dashboarding, app distribution, automated refresh, dataflows, and stage-gated deployment pipelines in "Power BI Service".

Business Problem & Objectives
Retail leadership needed a centralized, self-service analytics solution to track revenue, gross margin, and store performance across regions without relying on static spreadsheets. Key objectives included:
* Establishing a "single source of truth" through a reusable star-schema semantic model.
* Delivering an interactive "Sales Overview Report** for granular operational slicing by product category, customer segment, and store region.
* Deploying a high-level "Sunrise Executive Dashboard** and governed **Power BI App" with automated data refresh and Dev/Test/Prod lifecycle controls.

 

## Implementation Lifecycle

 1. Semantic Modeling & DAX Engineering (Power BI Desktop)
* Star Schema Design: Configured one-to-many (`1:*`) single-direction relationships from dimension tables (`Customers`, `Products`, `Stores`, `Calendar`) to the central `Sales` fact table.
 
* Business Logic (DAX): Engineered reusable measures for net revenue (`Total Sales`), cost of goods sold, gross profit, and margin performance (`Profit %`).
  
* Sales Overview Report:  Built an interactive multi-visual report featuring executive KPI cards, monthly revenue trend lines, category and regional breakdowns, and dynamic cross-filtering slicers.

 
 

 
 
