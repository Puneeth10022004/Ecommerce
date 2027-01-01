# Ecommerce

ecommerce-order-management-sql/
── docs/                # ER diagram image + design notes
── sql/
   ── 01_schema.sql    # All 6 CREATE TABLE statements & constraints
   ── 02_seed_data.sql # Initial sample records
   ── 03_crud_joins.sql
   ── 04_reports_analytics.sql
   ── 05_views_procedures.sql
   ── 06_transactions_optimization.sql
── python/
   ── generate_data.py # Scales dataset to 100+ customers, 500+ orders
   ── sales_report.py  # Connects to MySQL & extracts Pandas reports
── README.md            # Architecture decisions & demo walkthrough
