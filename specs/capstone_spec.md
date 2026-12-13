# Capstone Specification — Support & Incident Analytics (Day 19)

- **Business Domain:** Customer & Internal Support Tickets
- **Fact Table Grain:** One row per cleaned support ticket
- **Medallion Layers:**
  - **Bronze (`bronze_tickets`):** Raw ingested ticket records with run metadata
  - **Silver (`silver_tickets` & `quarantine_tickets`):** Standardized types, deduplicated by `ticket_id`, and split by data-quality rules
  - **Gold (`gold_fact_tickets`, `gold_dim_date`, `gold_dim_channel`, `gold_dim_priority`, `gold_dim_user_scope`):** Star schema for reporting and AI Q&A
- **Data Quality Rules:**
  - `ticket_id` and `created_ts` must not be null
  - `region` must be one of `North`, `South`, `East`, `West`
  - `resolution_mins` must not be null and must be `>= 0`
- **Security & Governance:**
  - Dynamic RLS filtering rows by `USERPRINCIPALNAME()` against `gold_dim_user_scope`
  - Lineage checked in Fabric/Power BI and endorsement applied
- **AI & Performance:**
  - Clear descriptions on tables, columns, and DAX measures
  - Copilot / Data Agent tested if licensed; otherwise fallback Q&A accuracy test + licensing note documented
  - Baseline and post-tuning timings recorded using Performance Analyzer / DAX Studio
