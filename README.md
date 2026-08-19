# Industrial Market Demographics & Employment Dashboard

An interactive Power BI dashboard tracking macroeconomic trends, establishment lifecycles, and employment metrics across industrial manufacturing sectors. Built using a multi-dimensional snowflake data model for optimized cross-filtering and deep-dive analytical reporting.

---

## 📌 Dashboard Overview
<img width="1484" height="646" alt="Untitledwww" src="https://github.com/user-attachments/assets/5571c7c2-d047-4983-9990-7468657212c5" />


* **Macro KPIs:** Dynamic summaries tracking overall workforce size, active business locations, and total operating firms.
* **Subsector Employment Breakdown:** Visual comparison of employee volume distribution across subsectors (e.g., Food, Nonmetallic Mineral, and Apparel Manufacturing).
* **Firm Size Density:** Correlation metrics evaluating total operational firms against workforce capacity.
* **Establishment Dynamics (1980–2020):** Historical trend tracking annual establishment births vs. exits over a 40-year period.
* **Longevity Profiles:** Demographic breakdown categorizing operational establishments by age brackets.

---

## 🛠️ Data Architecture & Schema

The data model uses a **Snowflake Schema** optimized for high-performance aggregations and hierarchical industry navigation (Sector ➔ Subsector ➔ Industry Group ➔ NAICS Code).

```text
                  +-------------------+
                  |      DimAge      |
                  +---------+---------+
                            | (1)
                            | 
                            | (*)
+-------------------+     +-+-----------------------+
|      DimAge       |     |  factEstablishment      |
+---------+---------+     |        Survey           |
          | (1)           +------------+------------+
          |                            | (*)
          | (*)                        |
          +--------------->            | (1)
                          +------------+------------+
                          |        Naics code       |
                          +------------+------------+
                                       | (*)
                                       | 
                                       | (1)
                          +------------+------------+
                          |     industry group      |
                          +------------+------------+
                                       | (*)
                                       | 
                                       | (1)
                          +------------+------------+
                          |        subsector        |
                          +------------+------------+
                                       | (*)
                                       | 
                                       | (1)
                          +------------+------------+
                          |         sector          |
                          +-------------------------+
