# Supply Chain Quarterly Review & Performance Dashboard
[![Microsoft Excel](https://img.shields.io/badge/Data%20Analysis-Excel-217346?logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Tableau](https://img.shields.io/badge/Dashboard-Tableau-5C4B8A?logo=tableau&logoColor=white)](https://www.tableau.com/)

An executive Tableau dashboard and quarterly review summary designed to align **Supply Chain**, **Quality**, and **Commercial** teams around a single source of truth across **100 beauty product SKUs** (*Skincare*, *Haircare*, and *Cosmetics*) and **5 suppliers**.

---
## Dashboard & Executive Summary

<img width="1239" height="665" alt="Final Tableau Dashboard 1" src="https://github.com/user-attachments/assets/51dce5a8-fa5e-4b35-a2b7-f60733256811" />

---
### Headline KPIs
* **Total Revenue:** `$577.6K` (`$577,605`)
* **Units Sold:** `46.1K` (`46,099` units)
* **Total Transporting / Logistics Cost:** `~$52.9K` (`$52,925`) — *note: check dashboard cost filter/calculation before publishing so the figure matches across both views*
* **Average Defect Rate:** `2.28%`

---
## Key Analytical Findings

* **Supplier Quality & Risk Concentration:** **Supplier 4** shows severe quality risk with **12 failed inspections and 0 passed** (`>66%` fail rate among inspected items), whereas **Supplier 1** demonstrates the strongest reliability (**13 passed** inspections and the lowest average defect rate at `1.80%`).
* **Transportation Mode Trade-offs:** **Road** delivers faster average shipping (`4.72` days; avg. shipping cost `$5.54/unit`) than **Air** (`5.12` days; avg. shipping cost `$6.02/unit`), making default premium Air shipments harder to justify when Road is faster and lower cost.
* **Category & SKU Concentration:** **Skincare** leads category performance with **`$241.6K`** in revenue (`20,731` units sold), with top SKUs such as **SKU2** and **SKU90** driving a major share of revenue alongside high-priority stock/replenishment risk on key SKUs (**SKU68**, **SKU2**, **SKU34**).

---
## Actionable Recommendations

1. **Supplier Audit & Reallocation:** Pause or freeze new allocations to **Supplier 4** pending quality remediation, shift volume toward reliable suppliers such as **Supplier 1**, and enforce strict quality/SLA terms.
2. **Logistics Optimization:** Restrict **Air** shipping to true exceptions, prioritize **Road** where it matches or beats transit time at lower cost, and reserve **Sea** for high-volume, lower-urgency replenishment.
3. **Proactive Stock Replenishment:** Prioritize reorder planning and lead-time monitoring for high-revenue, high-risk SKUs (**SKU68**, **SKU2**, **SKU34**).

---
## Dashboard Views & Interactive Filters

* **KPI Cards:** Total Revenue, Total Unit Sold, Total Costs, and Average Defect Rate.
* **Visuals:** Supplier Scorecard, Inspection Results by Supplier, Cost vs. Time (Transportation Mode), Stock Risk, and Revenue by Product Type & SKU.
* **Filters:** Product Type, Supplier Name, and Transportation Mode.

---
## Repository Contents

* `data/supply_chain_data_cleaned.xlsx` — Cleaned supply chain dataset (100 SKUs, 24 columns).
* `tableau/Supply_Chain_Dashboard.twbx` — Interactive Tableau workbook.
* `visuals/` — Dashboard screenshot and executive review infographic.
* `docs/project_scenario.pdf` — Business scenario and stakeholder requirements.

---
## Author
* **Ahmed Bayoumy** — Data Analyst | Power BI Developer
* [LinkedIn Profile](www.linkedin.com/in/ahmed-mahmoud-bayoumy) | [GitHub Portfolio](## Author
* **Ahmed Bayoumy** — Data Analyst | Power BI Developer
* [LinkedIn Profile](www.linkedin.com/in/ahmed-mahmoud-bayoumy) | [GitHub Portfolio]([https://github.com/](https://github.com/mr-ahmed-bayoumy]))
