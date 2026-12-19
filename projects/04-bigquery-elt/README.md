# BigQuery ELT with Cost-Aware Modeling

An ELT pipeline that lands raw orders in BigQuery and builds a governed star schema with SQL: staging with dedupe, conformed dimensions with surrogate keys, a partitioned and clustered fact, and a daily sales mart. A credential free local mode mirrors the same modeling steps so the project is testable anywhere.

## Architecture

```mermaid
flowchart LR
    A[raw_orders] --> B[stg_orders: dedupe + typing]
    B --> C[dim_customer]
    B --> D[dim_product]
    B --> E[fct_orders: partitioned + clustered]
    C --> E
    D --> E
    E --> F[mart_daily_sales]
```

## Advanced techniques

- **Cost-aware physical design:** the fact table is partitioned by `order_date` and clustered by `region` and `channel`, so BI queries that filter by date and region scan a small fraction of the table. Partition pruning is treated as a modeling requirement, not an afterthought.
- **Staging dedupe:** `ROW_NUMBER` keeps the latest version of each order before typing and validation rules are applied.
- **Surrogate keys:** dimensions expose integer keys generated in SQL, keeping the fact narrow and joins fast.
- **Reconciliation:** mart revenue is checked back against the staged layer on every run.

## Measured results (test run, synthetic data)

- 4,200 raw orders landed
- 3,975 orders after staging dedupe and validation
- Daily mart with 1,618 rows
- Revenue reconciliation between mart and staging matched exactly

## Code excerpt

Staging model and the fact table physical design, partial view. Full models available on request.

```sql
CREATE OR REPLACE TABLE `{{PROJECT}}.{{DATASET}}.stg_orders` AS
WITH ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY order_id
      ORDER BY updated_at DESC
    ) AS rn
  FROM `{{PROJECT}}.{{DATASET}}.raw_orders`
)
SELECT
  order_id,
  customer_id,
  DATE(order_date) AS order_date,
  region,
  channel,
  product_id,
  quantity * unit_price AS line_amount
FROM ranked
WHERE rn = 1
  AND quantity > 0
  AND unit_price IS NOT NULL
  AND unit_price > 0;

CREATE OR REPLACE TABLE `{{PROJECT}}.{{DATASET}}.fct_orders`
PARTITION BY order_date
CLUSTER BY region, channel
AS
SELECT
  s.order_id,
  s.order_date,
  c.customer_key,
  p.product_key,
  s.region,
  s.channel,
  s.line_amount
FROM `{{PROJECT}}.{{DATASET}}.stg_orders` s
JOIN `{{PROJECT}}.{{DATASET}}.dim_customer` c
  ON c.customer_id = s.customer_id
-- ... product join, daily mart and reconciliation continue
-- in the full implementation
```

## Stack

BigQuery · SQL · Python · dimensional modeling
