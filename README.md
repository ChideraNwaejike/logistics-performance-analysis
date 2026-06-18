# Logistics Operations & Performance Analysis Dashboard

##  Author
Chidera Nwaejike
Data Analyst

##  Project Overview
This repository houses a comprehensive data analytics project focused on evaluating the operational efficiency, financial health, and safety metrics of a large-scale logistics portfolio. By analyzing over *85,000 historical trips* spanning a three-year period (*2022–2024*), this interactive Power BI dashboard provides executive stakeholders with actionable insights to optimize fleet performance, reduce maintenance costs, and resolve supply chain bottlenecks.

The analysis provides both a macro-level overview of the entire 3-year performance (\$298M+ in revenue) and a micro-targeted evaluation of the year 2024 to isolate recent operational shifts.

---

## 🛠️ Tech Stack & Skills Demonstrated

* *Business Intelligence & Visualization:* Power BI Desktop (Built complex multi-page reports utilizing corporate color themes, glassmorphism card highlights, and user-friendly navigation)
* *Data Transformation & ETL:* Power Query (Data cleaning, handling missing values, standardizing column data types, and merging operational data with financial records)
* *Analytical Calculations:* Advanced DAX (Time-Intelligence formulas, dynamic KPI cards, conditional profiling, and custom data labels for Prior Year vs PY percentage metrics)
* *Data Modeling:* Star Schema design (Optimized relationship links between high-volume Fact tables and structured Dimension tables for seamless cross-filtering)

---

##  Dashboard Gallery

### 1. Project Cover Page
Description: The professional visual entrance and case study mockup for the logistics analysis framework.
![Logistics Operation Cover page](Logistics%20Operation%20Cover%20page.png)

### 2. Executive Performance Overview
Description: Displays business health across revenue, profit, and core margins, showcasing dynamic KPI cards filtering for historical and active slicer states.
![Executive Overview](Executive%20Overview.png)

### 3. Fleet Operations & Maintenance
Description: Deep dive into truck model efficiencies, fuel consumption metrics, maintenance expenditures, and vehicle idle hours.
![Fleet Operations and Maintenance](Fleet%20Operations%20and%20Maintenance.png)

### 4. Drivers & Safety Incidents
Description: Risk analysis layer tracking driver safety performance, DOT violations, and accident trends over time.
![Drivers and Safety Incidents](Drivers%20and%20Safety%20Incidents.png)

### 5. Operational Insights Summary
Description: Key analytical take-aways compiled directly from data-driven performance metrics.
![Logistics_Operation_Insights](Logistics_Operation_Insights.png)

### 6. Data Modeling Framework
Description: The underlying Star Schema architectural design engineered in Power BI to connect operational data facts with dimension lookups.
![Logistics Operation Data Modelling](Logistics%20Operation%20Data%20Modelling.png)


>  Note: To review the high-resolution report documentation file directly, check the repository folder for:
> * Chidera Nwaejike Logistics Performance.pdf

---

##  Deep-Dive Insights

### 1. Financial Performance & Margin Expansion
* *Revenue Growth:* Total business revenue grew steadily from *\$98.91M in 2023* to *\$99.79M in 2024, culminating in a 3-year historical total of *\$298.62M**.
* *Profit Margin Success:* While 2024 saw a minor dip against the overall prior-year baseline ($vs~PY\bullet0.89\%$), the business achieved its highest efficiency in 2024 with a *68.03% profit margin, outperforming the 3-year historical average of **66.07%* (totaling *\$197.30M* in profit).

### 2. Fleet Maintenance Efficiency vs. Fuel Paradox
* *Maintenance Savings:* Successfully identified a *\$150K cost reduction* in fleet maintenance year-over-year, dropping from *\$1.97M in 2023* down to *\$1.82M in 2024* (out of a 3-year total of *\$5.73M*).
* *The Fuel Efficiency Gap:* Discovered an unexpected asset performance issue: older *2016 truck models averaged 6.51 MPG, while newer **2021 models dropped to 6.43 MPG. This reduction in fuel economy runs parallel to an alarming **200.71K vehicle idle hours* recorded in 2024 alone.

### 3. Supply Chain Delivery Bottlenecks
* *The On-Time Floor:* Across both the 3-year macro timeline and the isolated 2024 view, the *On-Time Delivery rate remained stagnant at a low 44.61%*. 
* *High-Value Exposure:* This systemic bottleneck directly threatens customer retention on premium routes, such as the Charlotte, NC to Portland, OR corridor, which stands as the highest-grossing route bringing in *\$11.23M* over 3 years.

### 4. Risk Analysis & Safety Trend Escalation
* *The 2024 Incident Spike:* The data uncovered a severe safety risk trend. Out of *170 cumulative incidents* recorded across 3 years, *60 of them occurred entirely within 2024*. 
* *The Culprits:* 2024 alone swallowed up *35.3% of all historical incidents, with **DOT Violations (22.94%)* and *Accidents (20.59%)* acting as the primary drivers of liability despite a fixed fleet size of 92 active trucks.

---

##  Strategic Recommendations

1. *Optimize Fleet Turnaround & Idle Times:* Reinvest the \$150K saved from the 2024 maintenance budget into implementing automated engine idle-shutdown features and optimizing terminal warehouse loading sequences to address the 44.61% on-time delivery floor.
2. *Audit New Fleet Assets:* Launch a targeted mechanical evaluation of the 2021 truck models to diagnose the causes behind the fuel economy drop (6.43 MPG) compared to older models.
3. *Deploy Targeted Driver Compliance Programs:* Address the rapid 2024 incident acceleration (60 incidents) by establishing mandatory safety workshops and stricter driver compliance checks focusing heavily on mitigating DOT violations and route accidents.

---

##  Repository Structure
```text
├── Data/                   # Documented data schemas and lookup sources
├── Dashboards/             # Power BI dashboard exports and source images
│   ├── Chidera Nwaejike Logistics Performance.pdf
│   ├── Logistics Operation Cover page.png
│   ├── Executive Overview.png
│   ├── Fleet Operations and Maintenance.png
│   ├── Drivers and Safety Incidents.png
│   ├── Logistics_Operation_Insights.png
│   └── Logistics Operation Data Modelling.png
└── README.md               # Project documentation and case study overview