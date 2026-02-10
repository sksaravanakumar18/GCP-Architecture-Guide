# Looker - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Looker** (Looker Studio / Looker platform) is Google's business intelligence and data exploration platform that connects to BigQuery and other SQL warehouses, uses LookML (a modeling language) to define metrics and relationships centrally, supports embedded analytics, scheduled deliveries (schedules & alerts), row-level access control, dashboarding, and integrates with Data Studio/Looker Studio for visualization and self-serve analytics.

---

## 2. Plain English Meaning

Looker is a BI layer that sits on top of your data warehouse, exposes curated metrics, and lets analysts build dashboards and explore data without writing raw SQL each time.

---

## 3. Why This Exists

- Prevents metric divergence (each analyst building their own SQL).  
- Centralized metric definitions (LookML) for consistent KPIs.  
- Fast ad-hoc queries directly on BigQuery with user-friendly visualizations.

---

## 4. Core Components

- LookML model and view definitions  
- Explores (predefined datasets)  
- Looks (saved queries) and Dashboards  
- Schedules & Alerts  
- Embedded analytics APIs  
- Row-level security and access controls

---

## 5. How It Works

- Model the data: Author LookML to represent tables, joins, and metrics.  
- Publish models: Version control with Git integration (dev/stage/prod).  
- Explore data: Analysts use Explores to build charts; queries run on BigQuery.  
- Schedule/report: Built-in scheduling and emailing of dashboard PDFs or CSV extracts.

---

## 6. Advantages

- Single source of truth for metrics.  
- Scalability (queries executed by BigQuery).  
- Embedded analytics and governed self-service.

---

## 7. Comparison with Alternatives

- Looker vs native BI in BigQuery: Looker provides modeling (LookML) and governance; other tools may be faster to stand up but risk metric drift.

---

## 8. Real Cloud Usage

- Finance: Monthly revenue dashboards with row-level access per region.  
- Product: Feature usage funnels built on BigQuery events.  
- Embedded: Customer portals with integrated analytics.

---

## 9. Real-World Analogy

Looker is the corporate KPI handbook + interactive report generator.

---

## 10. When To Use

- Need governed metrics, self-serve analytics, and BI embedding.

---

## 11. When NOT To Use

- Lightweight ad-hoc analysis where a simple query tool suffices.

---

## 12. Interview Perspective

Junior: Explain LookML's purpose and how dashboards query BigQuery.  
Senior: Discuss model governance, performance best practices (aggregate tables, persistent derived tables), cost controls and query optimization.

---

## 13. Memory Trick

"MODEL-LOOK": Model (LookML), Optimize (aggregates), Govern, Explore, Look (dashboards), Observe (alerts), Optimize cost (PDTs)

---

Key takeaway: Looker centralizes metric definitions and delivers governed, performant analytics directly on BigQuery for enterprise reporting and embedded analytics.
