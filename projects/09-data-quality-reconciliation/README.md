# 09. Data Quality and Reconciliation Framework

Reusable framework pattern applied across production pipelines.

**Problem:** Pipelines drift quietly: formats change, duplicates slip in, totals stop matching. Without gates, the executive reading the dashboard notices first.

**Solution:** Validation gates with explicit rejection reasons, quarantine instead of silent drops, cross-source matching with full classification, and reconciliation checks that must pass before gold data is published. Bronze always equals valid plus quarantine.

**Result:** Bad data becomes a countable, owned problem at load time, and published numbers carry evidence that they reconcile with their sources.

Stack: SQL, Python, Databricks, Unity Catalog.
