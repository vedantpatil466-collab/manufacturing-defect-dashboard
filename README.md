# 🏭 Manufacturing Defect Analytics Dashboard

> **Power BI · SQL · MySQL · DAX**

An end-to-end manufacturing analytics solution that transforms raw production data into actionable quality insights through interactive Power BI dashboards and optimized SQL queries.

---

## 📌 Project Overview

Manufacturing teams were spending **3 days** manually compiling defect reports across 5 production lines. This project automated that pipeline and built an interactive dashboard — cutting the reporting cycle to **4 hours**.

---

## 🎯 Key Results

| Metric | Before | After |
|--------|--------|-------|
| Reporting cycle time | 3 days | 4 hours |
| Records analyzed | — | 30,000+ |
| DAX measures created | — | 15+ |
| Lines covered | — | 5 manufacturing lines |

---

## 🛠️ Tools & Technologies

- **SQL (MySQL)** — Data extraction, CTEs, Window Functions
- **Power BI** — Dashboard design, Drill-through, RLS
- **DAX** — Custom measures and KPI calculations
- **Power Query** — Data transformation and ETL

---

## 📊 Dashboard Features

- **Defect Rate by Shift/Machine/Product** — drill-through navigation
- **PPM (Parts Per Million) Tracker** — rolling 30-day trend
- **First Pass Yield (FPY) KPI** — line-by-line comparison
- **Row-Level Security (RLS)** — plant manager role-based access
- **Top Defect Categories** — Pareto analysis view

---

## 🗃️ Dataset

- Source: Kaggle — Manufacturing Defects Dataset
- Records: 30,000+ production entries
- Fields: Line ID, Shift, Machine, Product, Defect Type, Quantity, Date

---

## 📁 Project Structure

```
manufacturing-defect-dashboard/
│
├── data/
│   └── sample_defects.csv
│
├── sql/
│   ├── defect_analysis.sql
│   └── shift_summary.sql
│
├── powerbi/
│   └── manufacturing_dashboard.pbix
│
├── screenshots/
│   ├── dashboard_overview.png
│   └── pareto_chart.png
│
└── README.md
```

---

## 🔍 Key SQL Query

```sql
WITH defect_summary AS (
    SELECT
        machine_id,
        shift,
        product_category,
        COUNT(*) AS total_parts,
        SUM(CASE WHEN is_defective = 1 THEN 1 ELSE 0 END) AS defects
    FROM production_data
    GROUP BY machine_id, shift, product_category
)
SELECT
    *,
    ROUND(defects * 1.0 / total_parts * 100, 2) AS defect_rate_pct,
    RANK() OVER (PARTITION BY shift ORDER BY defects DESC) AS defect_rank
FROM defect_summary;
```

---

## 📈 Key DAX Measures

```dax
Defect Rate (30D) =
CALCULATE(
    DIVIDE(SUM(Production[Defects]), SUM(Production[Total_Parts])),
    DATESINPERIOD('Date'[Date], LASTDATE('Date'[Date]), -30, DAY)
)

First Pass Yield =
DIVIDE(
    SUM(Production[Total_Parts]) - SUM(Production[Defects]),
    SUM(Production[Total_Parts])
)
```

---

## 🚀 How to Use

1. Clone the repo: `git clone https://github.com/vedantpatil/manufacturing-defect-dashboard`
2. Load `data/sample_defects.csv` into MySQL
3. Open `powerbi/manufacturing_dashboard.pbix` in Power BI Desktop
4. Update the data source connection and refresh

---

## 📬 Contact

**Vedant Patil** — [LinkedIn](https://linkedin.com/in/vedant-patil-1566a7386) · [Email](mailto:vedantpatil466@gmail.com)
