📊 Life Line Pharmacy — Weather-Driven Pharma Intelligence

Built using Power BI, DAX, Power Query, Python (Pandas/NumPy), and AI-assisted workflow design to simulate and analyze 5 locations × 35 medicines × 1,096 days — 5,480 climate records and 191,800 demand & inventory records.

## 📌 Project Overview
This project presents a 5-page Power BI Business Intelligence Dashboard built on an AI-assisted synthetic pharmacy business simulation (PriyaQubit Internship Project).

The objective was to model interconnected pharmacy operations and transform simulated transactional data into actionable business insights across:
- Revenue Leakage & Stockout Impact
- Weather-Driven Demand Intelligence
- Inventory Health & Expiry Exposure
- Supplier Reliability & Delay Risk
- Executive Operational Reporting

The simulation covers 5 locations, 35 medicines, 5 suppliers, and 1,096 days (2023–2025), analyzing 191,800 demand and inventory records alongside 5,480 daily climate records.

## 🛠 Tools & Technologies
- Power BI
- DAX (Data Analysis Expressions)
- Power Query
- Python (Pandas, NumPy)
- Data Modeling & Validation
- SQL (MySQL)
- AI-Assisted Design (ChatGPT, Claude)
- Data Visualization & BI Reporting

## 📈 Key Performance Indicators
- Total Potential Demand: 3.06M units
- Total Actual Sales: 2.96M units
- Total Lost Sales: 98.32K units
- Lost Revenue: ₹68.02L
- Network Stockout Rate: 3.61%
- Peak Season Demand (Jun–Aug): 858.9K (~28% of total)
- Vector Rain Demand Lift: +76.38%
- Average Days of Cover: 9 days
- Expired Units: 412
- Peak Supplier Delay Frequency: 8.32% (longest delay: 7 days)

## 📄 Dashboard Pages
## 1️⃣ Business Overview
Provides a high-level summary of potential vs. actual demand, revenue leakage, stockout impact, and operational health across the network.

![Business Overview](Screenshots/01_Business%20Overview.png)

## 2️⃣ Revenue Leakage
Analyzes lost revenue by location × category, stockout fulfillment breakdown, and the top loss pockets across cities.

![Revenue Leakage](Screenshots/02_Revenue%20Leakage.png)

## 3️⃣ Demand Intelligence
Evaluates seasonal demand patterns, peak-season concentration, and heavy-rain demand lift by medicine category.

![Demand Intelligence](Screenshots/03_Demand%20Intelligence.png)

## 4️⃣ Inventory Health
Monitors inventory coverage, stockout rates by city and category, expiry exposure, and lost sales units.

![Inventory Health](Screenshots/04_Inventory%20Health.png)

## 5️⃣ Supplier Risk
Provides insights into supplier delay frequency, longest delays, backup supplier usage, and supplier × category expiry exposure.

![Supplier Risk](Screenshots/05_Supplier%20Risk.png)

## 💡 Key Business Insights
- Stockouts caused 98.32K lost sales units and ₹68.02L lost revenue against 3.06M potential demand (3.61% network stockout rate).
- Of stockout-affected demand, 65.20% went unfulfilled, with Delhi–Dehydration (₹8.86L) and Kochi–Vector-related (₹5.60L) as the top loss pockets.
- Peak season (Jun–Aug) contributed 858.9K potential demand (~28% of total).
- Vector-related demand increased by 76.38% under heavy rain (14.5 vs. 8.2 avg units).
- Average inventory cover was 9 days; 412 expired units were flagged, with Vector-related accounting for 91.5% (377 units) and Dehydration 6.31% (26 units).
- Peak supplier delay frequency reached 8.32% (longest delay 7 days), with highest backup supplier usage at 6.78%.

## 🎯 Skills Demonstrated
- Business Intelligence Reporting
- Dashboard Design & KPI Development
- Synthetic Data Simulation & Business Rule Modeling
- Data Cleaning, Validation & Referential Integrity Checks
- DAX Measure Creation & Data Modeling
- AI-Assisted Workflow & Schema Design
- Business Storytelling & Interactive Data Visualization

## 📂 Repository Structure
- `dashboard/` — Complete dashboard PDF (`LifeLine_Pharmacy_Dashboard.pdf`)
- `Screenshots/` — 5 dashboard page screenshots used in this README
- `data/` — Master CSVs (`locations`, `medicines`, `suppliers`) and 500-row sample CSVs for schema review (`climate_sample`, `demand_sample`, `inventory_sample`)
- `data/data_dictionary.md` — Column definitions and grain notes

## 📥 Dashboard File
The complete dashboard PDF can be found in the `dashboard/` folder of this repository.

## 👤 Author

**Noor Akhtar**  
Aspiring Data Analyst | Power BI | SQL | Python

📧 Email: mohammadnoor3008@gmail.com  
💼 LinkedIn: https://www.linkedin.com/in/noorakhtar30/
