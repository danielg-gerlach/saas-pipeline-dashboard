# saas-pipeline-dashboard
End-to-end data engineering pipeline for SaaS product analytics. Generates synthetic SaaS data (users, subscriptions, churn), models it into a star schema using dbt + DuckDB, and serves live MRR, churn, and retention metrics via a Streamlit dashboard. Orchestrated with GitHub Actions.
