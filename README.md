# End-to-End Snowflake Project: Swiggy Food Delivery Analytics
 
An end-to-end data engineering project built in **Snowflake** for a food-delivery business modelled on Swiggy. It loads source CSV files through a **three-layer medallion architecture** (stage → clean → consumption), tracks changes incrementally with **Streams**, keeps dimension history with **SCD Type 2**, protects PII with **object tags and masking policies**, and serves revenue KPIs through a **Streamlit in Snowflake** dashboard.
 
> 📄 The full walkthrough, with all SQL scripts, lineage screenshots and the Streamlit code, is in the Word document in this repository.
 
---
 
## Business Context
 
Swiggy is an online food-ordering platform. It handles more than 1.4 million orders a day (about 1,000 per minute) and operates in more than 500 cities.
 
**Objective:** build a Snowflake-based data platform that supports customer promotions, to retain users and grow spend on the platform.
 
**Expected impact:** higher revenue, higher revenue per order and per customer, and better delivery performance.
 
**Scope:** the OLTP extraction step is not part of this project. The source data comes as CSV files that mirror a 10-table OLTP model (location, restaurant, menu, customer, customer address, delivery agent, orders, order items, delivery and login audit).
 
---
 
## Architecture
 
```mermaid
flowchart LR
    A[CSV files] -->|upload| B[Internal stage<br/>CSV_STG]
    B -->|COPY INTO| C[STAGE_SCH<br/>raw text tables<br/>+ audit columns]
    C -->|append-only stream<br/>+ MERGE| D[CLEAN_SCH<br/>typed, enriched,<br/>de-duplicated]
    D -->|standard stream<br/>+ MERGE SCD2| E[CONSUMPTION_SCH<br/>SCD2 dimensions<br/>+ fact table]
    E --> F[KPI views]
    F --> G[Streamlit<br/>Revenue Dashboard]
```
 
| Schema | Purpose |
|---|---|
| `STAGE_SCH` | As-is copy of the source CSVs. Every column is `TEXT`, plus audit columns: source file name, file load time, file MD5 and copy timestamp. |
| `CLEAN_SCH` | Correct data types, business enrichment and `NOT NULL` / `UNIQUE` constraints. Loaded incrementally with `MERGE`. |
| `CONSUMPTION_SCH` | Star schema: SCD2 dimensions with hash keys, an order-item fact table and KPI views. |
| `COMMON` | Shared governance objects: tags and masking policies. |
 
A dedicated `ADHOC_WH` warehouse (X-Small, auto-suspend after 60 s, initially suspended) keeps compute cost low.
 
---
 
## Incremental Processing Pattern
 
Each entity goes through the same three-step, stream-driven flow:
 
```
CSV ─COPY INTO─▶ stage table ─▶ [append-only stream] ─MERGE─▶ clean table ─▶ [standard stream] ─MERGE (SCD2)─▶ dimension
```
 
1. **Stage**: `COPY INTO` with `METADATA$FILENAME`, `METADATA$FILE_LAST_MODIFIED` and `METADATA$FILE_CONTENT_KEY` for lineage. `ON_ERROR = ABORT_STATEMENT`, and loads are checked with `INFORMATION_SCHEMA.COPY_HISTORY`.
2. **Clean**: an **append-only stream** on the stage table feeds a `MERGE` that casts types, standardises values and derives new attributes. For locations, for example, it adds the state code, a union-territory flag, a capital-city flag and the city tier (Tier-1/2/3).
3. **Consumption**: a **standard stream** on the clean table captures inserts, updates and deletes. A `MERGE` uses `METADATA$ACTION` and `METADATA$ISUPDATE` to apply **SCD Type 2**:
   - when a record changes, the current version is closed (`eff_end_dt = CURRENT_TIMESTAMP()`, `current_flag = FALSE`);
   - the new version is inserted with a fresh `eff_start_dt` and `current_flag = TRUE`;
   - the surrogate key is a **hash key** built from the business attributes (`HASH(SHA1_HEX(CONCAT(...)))`).
 
---
 
## Data Model (Consumption Layer)
 
**SCD2 dimensions**
`restaurant_location_dim`, `restaurant_dim`, `customer_dim`, `customer_address_dim`, `menu_dim`, `delivery_agent_dim`
 
**Static dimension**
`date_dim`: year, quarter, month, week, day and day-name attributes
 
**Fact**
`order_item_fact` has one row per order item. It references every dimension through its hash key and holds the `quantity`, `price` and `subtotal` measures, plus `delivery_status` and `estimated_time`. It is loaded with a `MERGE` from the order-item, order and delivery streams.
 
```mermaid
erDiagram
    order_item_fact }o--|| customer_dim : customer_dim_key
    order_item_fact }o--|| customer_address_dim : customer_address_dim_key
    order_item_fact }o--|| restaurant_dim : restaurant_dim_key
    order_item_fact }o--|| restaurant_location_dim : restaurant_location_dim_key
    order_item_fact }o--|| menu_dim : menu_dim_key
    order_item_fact }o--|| delivery_agent_dim : delivery_agent_dim_key
    order_item_fact }o--|| date_dim : order_date_dim_key
```
 
**KPI views** (only delivered orders are counted)
- `vw_yearly_revenue_kpis`
- `vw_monthly_revenue_kpis`
- `vw_daily_revenue_kpis`
- `vw_monthly_revenue_by_restaurant`
 
Each view reports total revenue, total orders, average revenue per order, average revenue per item and maximum order value.
 
---
 
## Data Governance: PII Tagging and Masking
 
```sql
CREATE OR REPLACE TAG common.pii_policy_tag
    ALLOWED_VALUES 'PII', 'PRICE', 'SENSITIVE', 'EMAIL';
 
CREATE OR REPLACE MASKING POLICY common.email_masking_policy AS (email_text STRING)
    RETURNS STRING -> TO_VARCHAR('** EMAIL **');
```
 
- Sensitive customer columns are tagged where they are defined, in every layer. Mobile, gender and DOB are tagged `PII`, and email is tagged `EMAIL`:
  ```sql
  email STRING(100) WITH TAG (common.pii_policy_tag = 'EMAIL')
  ```
- Masking policies for PII, email and phone are kept centrally in the `COMMON` schema.
 
---
 
## Streamlit Dashboard
 
A **Streamlit in Snowflake** app (`get_active_session()`, so it needs no external credentials) reads the KPI views and shows:
- overall KPI cards: total revenue, total orders and maximum order value
- a year selector with yearly KPIs
- a monthly revenue trend chart (Altair)
- the top 10 restaurants by revenue for a selected year and month
 
---
 
## Key Concepts Demonstrated
 
| Concept | Where |
|---|---|
| Internal stage with a directory table, CSV file format | Stage |
| `COPY INTO` with file metadata and audit columns | Stage |
| Append-only vs standard **Streams** for change data capture | Stage → Clean → Consumption |
| `MERGE`-based incremental upserts | Clean / Consumption |
| **SCD Type 2** with `METADATA$ACTION` / `METADATA$ISUPDATE` | Consumption |
| Hash-based surrogate keys | Consumption |
| Star schema and KPI views | Consumption |
| Object **tags** and **masking policies** for PII | All layers |
| **Streamlit in Snowflake** dashboard | Serving |
 
---
 
## Next Steps
- Attach the masking policies to the PII tag (`ALTER TAG ... SET MASKING POLICY ...`) so that tagged columns are masked automatically for non-privileged roles
- Schedule the stream-to-`MERGE` steps with **Tasks** (or a task DAG) for hands-off incremental loads
- Add role-based access (for example, an analyst role that sees masked PII)
 
---
 
## Tech Stack
**Snowflake** (Stages, `COPY INTO`, Streams, `MERGE`, SCD2, Tags, Masking Policies, Snowsight Lineage) · **Streamlit in Snowflake** · **Python** (Pandas, Altair) · **SQL** · **Dimensional modelling**
 
---
 
*This project was built by following an end-to-end Snowflake tutorial, and the architecture diagram and some screenshots in the document come from it.*

