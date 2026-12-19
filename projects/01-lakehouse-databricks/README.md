# Lakehouse Medallion Pipeline

A production style medallion architecture for insurance claims events, built with Databricks, Apache Spark and Delta Lake patterns. The pipeline is engine agnostic: it runs on Spark DataFrames when PySpark is available and on a lightweight local engine with the exact same steps for testing anywhere.

## Architecture

```mermaid
flowchart LR
    A[Raw claim events] --> B[Bronze: raw + ingestion metadata]
    B --> C[Silver: validated, typed, deduplicated]
    B --> Q[Quarantine: rejected rows with reason]
    C --> D[Gold: daily aggregates for BI]
    C --> G[Quality gates]
    D --> G
```

## Advanced techniques

- **Quarantine instead of silent drops:** every invalid row is routed to a quarantine table with a machine readable rejection reason, so data loss is auditable.
- **Last delivery wins dedupe:** status updates for the same event replace earlier versions, matching how source systems republish corrections.
- **Reconciliation quality gates:** six automated checks run on every execution, including bronze equals valid plus quarantine, silver uniqueness, positive amounts, domain validity, and gold matching silver on both row count and total amount. The run fails loudly if any gate breaks.
- **Delta Lake ready:** the Spark path writes Delta tables, giving ACID merges and time travel on the silver and gold layers.

## Measured results (test run, synthetic data)

- 5,300 bronze events ingested
- 213 invalid rows quarantined with reasons
- 275 duplicates removed by dedupe
- 4,812 silver rows, 2,010 gold rows
- 6 of 6 quality checks passed

## Code excerpt

Validation and silver build, partial view. Full implementation available on request.

```python
def validate_event(row: dict) -> str | None:
    """Return a rejection reason, or None when the row is valid."""
    if not row.get("event_id"):
        return "missing_event_id"
    if row.get("claim_type") not in CLAIM_TYPES:
        return "unknown_claim_type"
    if row.get("region") not in REGIONS:
        return "unknown_region"
    if row.get("status") not in STATUSES:
        return "unknown_status"
    amount = row.get("claim_amount")
    if amount is None:
        return "missing_claim_amount"
    if not isinstance(amount, (int, float)) or amount <= 0:
        return "invalid_claim_amount"
    try:
        date.fromisoformat(str(row.get("event_date")))
    except ValueError:
        return "invalid_event_date"
    return None


def build_silver(bronze: list[dict]) -> tuple[list[dict], list[dict], dict]:
    """Clean, type and deduplicate. Returns (silver, quarantine, stats)."""
    quarantine: list[dict] = []
    valid: list[dict] = []

    for row in bronze:
        reason = validate_event(row)
        if reason is None:
            valid.append(row)
        else:
            rejected = dict(row)
            rejected["_rejection_reason"] = reason
            quarantine.append(rejected)

    # Dedupe by event_id: the last delivery wins (status updates).
    by_event: dict[str, dict] = {}
    for row in valid:
        by_event[row["event_id"]] = row

    # ... typing, stats and gold aggregation continue in the full implementation
```

## Stack

Databricks · Apache Spark · PySpark · Delta Lake · Python · SQL
