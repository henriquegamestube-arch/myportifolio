# SQL Optimization and Data Quality Toolkit

A set of production style SQL patterns exercised against a deliberately messy synthetic sales dataset, with assertions on every result. The toolkit proves the patterns and measures their effect, instead of only describing them.

## Patterns covered

1. **Dedupe with ROW_NUMBER:** keep the latest version of each record, with a deterministic tie breaker.
2. **Cross-source reconciliation:** full outer join emulation between CRM and ERP customer bases, classifying every customer as matched, region mismatch, only in CRM or only in ERP.
3. **Window functions:** running totals, 7 day moving averages, rank per group and lag based deltas.
4. **Recursive CTEs:** calendar generation and an organization hierarchy rollup.
5. **Data quality audits:** orphan keys, negative values and stale rows, each as a repeatable check query.

## Measured results (test run)

- Dedupe: 1,353 raw rows reduced to 1,203 clean rows, exactly 150 duplicates removed
- Reconciliation: 295 matched, 3 only in CRM, 2 only in ERP, 2 region mismatches, matching the expected control totals exactly
- All assertions passed; the script exits non zero if any check fails

## Code excerpt

The dedupe pattern, partial view. The remaining patterns are available on request.

```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY order_id
               ORDER BY updated_at DESC, record_id DESC
           ) AS rn
    FROM sales_raw
)
SELECT COUNT(*) AS raw_rows,
       SUM(CASE WHEN rn = 1 THEN 1 ELSE 0 END) AS deduped_rows,
       SUM(CASE WHEN rn > 1 THEN 1 ELSE 0 END) AS duplicates_removed
FROM ranked

-- The cleaned table then feeds reconciliation, window function
-- analytics and the data quality audit suite.
```

## Stack

SQL · Python · data quality engineering
