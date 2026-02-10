# BigQuery Streaming — Real-Time Data Ingestion

## Overview
Stream data rows into BigQuery tables in real-time. Insert data programmatically and query immediately (within seconds vs batches).

## When to use
Use for real-time analytics: insert events from applications, logs, sensors; query fresh data within seconds for dashboards and alerts.

## Key Concepts
- Streaming inserts: append rows to table via API.
- Storage: separate streaming buffer (initially) and permanent storage.
- Quotas: rate limits per table and project.
- Deduplication: optional tracking of duplicate inserts.
- Costs: $6.25/TB scanned (same as batch), + $0.10/GB ingested for streaming.

## Setup
Enable BigQuery API:
```bash
gcloud services enable bigquery.googleapis.com
```

Create table:
```bash
bq mk --table \
  --schema=schema.json \
  dataset.table
```

Schema example:
```json
[
  {"name": "timestamp", "type": "TIMESTAMP", "mode": "REQUIRED"},
  {"name": "user_id", "type": "STRING", "mode": "REQUIRED"},
  {"name": "event_type", "type": "STRING", "mode": "NULLABLE"},
  {"name": "value", "type": "NUMERIC", "mode": "NULLABLE"}
]
```

## Streaming Inserts
Java example:
```java
BigQueryDatatransferServiceClient client =
    BigQueryDatatransferServiceClient.create();

TableRow row = new TableRow()
    .set("timestamp", System.currentTimeMillis() / 1000)
    .set("user_id", userId)
    .set("event_type", "login")
    .set("value", 42);

InsertAllRequest request = InsertAllRequest.newBuilder(table)
    .addRows(row)
    .build();

InsertAllResponse response = client.insertAll(request);
if (response.hasErrors()) {
  for (InsertError error : response.getInsertErrors().values()) {
    System.err.println(error.getErrors());
  }
}
```

## Batch vs Streaming
- Batch (load jobs): cheaper, higher latency (minutes to hours).
- Streaming: higher cost, lower latency (seconds).

Use streaming for real-time analytics; use batch for daily aggregations.

## Query Fresh Data
Query data immediately after streaming insert:
```sql
SELECT user_id, COUNT(*) as login_count
FROM dataset.table
WHERE timestamp >= CURRENT_TIMESTAMP() - INTERVAL 1 MINUTE
GROUP BY user_id
LIMIT 10
```

## Deduplication
Prevent duplicate rows using `insertId`:
```java
InsertAllRequest request = InsertAllRequest.newBuilder(table)
    .addRows("unique-id-1", row1)
    .addRows("unique-id-2", row2)
    .build();
```

BigQuery deduplicates rows with same `insertId` within 24 hours (best-effort).

## Cost Optimization
- Batch inserts: higher throughput, lower per-row cost.
- Partition tables by date/timestamp: query only needed partitions.
- Use clustering: improve query performance on frequently filtered columns.

## Best Practices
- Batch inserts (100-1000 rows per request) for higher throughput.
- Partition tables by date for automatic retention policies.
- Use clustering on high-cardinality fields (user_id, session_id).
- Handle failures: retry with backoff, log failures for replay.

---

**Last Updated: February 8, 2026**
