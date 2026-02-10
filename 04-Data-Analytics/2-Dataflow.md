# Cloud Dataflow - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud Dataflow** is GCP's fully managed serverless data processing service built on Apache Beam, supporting unified batch and streaming pipelines with automatic scaling, dynamic work rebalancing, exactly-once semantics, windowing operations (tumbling, sliding, session), SQL interface via Dataflow SQL, integration with Pub/Sub for streaming and Cloud Storage for batch, built-in connectors for BigQuery, Firestore, and external databases enabling enterprise ETL/ELT workflows without infrastructure management.

---

## 2. Plain English Meaning

Cloud Dataflow is like **a moving assembly line for data**:

- **Processes data**: Transforms raw data to clean
- **Scales automatically**: Handle 1KB or 1GB
- **No setup**: Google manages machines
- **Real-time or batch**: Both options
- **Reliable**: Guarantees don't lose data
- **Pay per processing**: Only for CPU used

---

## 3. Why This Exists

**Before Dataflow:**
- Manage Hadoop clusters
- Manual scaling
- Setup complex (weeks)
- Infrastructure headache

**Dataflow solves:**
- No clusters to manage
- Automatic scaling
- Deploy in minutes
- Just write pipeline logic

---

## 4. Core Components

### **Pipeline**
- **Meaning**: Data processing workflow
- **Stages**: Read → Transform → Write
- **Example**: CSV → Parse → Filter → BigQuery

### **PCollection**
- **Meaning**: Data collection (small or large)
- **Immutable**: Can't change (create new)
- **Bounded**: Batch data (entire dataset)
- **Unbounded**: Streaming (continuous)

### **Transform**
- **Meaning**: Operation on data
- **Examples**: ParDo (map), GroupByKey, Join, Filter
- **Parallelizable**: Each item independent

### **Source (Read)**
- **Reading from**: Cloud Storage, Pub/Sub, Firestore
- **Formats**: CSV, Avro, Parquet, JSON

### **Sink (Write)**
- **Writing to**: BigQuery, Cloud Storage, Datastore
- **Formats**: CSV, Avro, Parquet, JSON

### **Windowing**
- **Meaning**: Divide streaming data into chunks
- **Examples**:
  - Tumbling: 1-hour windows (non-overlapping)
  - Sliding: 5-minute window every 1 minute (overlapping)
  - Session: Close window after inactivity

---

## 5. How It Works

### **Batch Pipeline (CSV to BigQuery):**

```
1. Define pipeline:
   ```python
   import apache_beam as beam
   
   class ParseCSV(beam.DoFn):
       def process(self, line):
           parts = line.split(',')
           if len(parts) == 3:
               user_id, name, email = parts
               yield {
                   'user_id': int(user_id),
                   'name': name,
                   'email': email
               }
   
   with beam.Pipeline() as p:
       (p 
        | 'Read CSV' >> beam.io.ReadFromText('gs://bucket/users.csv')
        | 'Parse' >> beam.ParDo(ParseCSV())
        | 'Write to BigQuery' >> beam.io.WriteToBigQuery(
            table='project:dataset.users',
            write_disposition=beam.io.BigQueryDisposition.WRITE_APPEND
        ))
   ```

2. Pipeline execution:
   Input: gs://bucket/users.csv
   ```
   1,Alice,alice@company.com
   2,Bob,bob@company.com
   3,Charlie,charlie@company.com
   ```

   Stage 1 - Read:
   - Dataflow reads entire file
   - Creates PCollection with 3 elements

   Stage 2 - Parse:
   - Dataflow parallelizes parsing
   - Each line processed independently
   - Output:
     {'user_id': 1, 'name': 'Alice', 'email': 'alice@company.com'}
     {'user_id': 2, 'name': 'Bob', 'email': 'bob@company.com'}
     {'user_id': 3, 'name': 'Charlie', 'email': 'charlie@company.com'}

   Stage 3 - Write:
   - Dataflow writes to BigQuery
   - Rows inserted into project:dataset.users
   - Transaction: All-or-nothing
```

### **Streaming Pipeline (Pub/Sub to BigQuery):**

```
1. Define streaming pipeline:
   ```python
   with beam.Pipeline() as p:
       (p
        | 'Read from Pub/Sub' >> beam.io.ReadFromPubSub(
            topic='projects/project-id/topics/events'
        )
        | 'Parse JSON' >> beam.Map(lambda x: json.loads(x))
        | 'Filter Events' >> beam.Filter(lambda x: x['event_type'] == 'purchase')
        | '5min Windows' >> beam.WindowInto(
            beam.window.FixedWindows(300)  # 5 minutes
        )
        | 'Count' >> beam.combiners.Count.Globally()
        | 'Write to BigQuery' >> beam.io.WriteToBigQuery(
            table='project:dataset.events_count'
        ))
   ```

2. Execution (continuous):
   Time: 14:00:00
   Pub/Sub receives:
   - {"event_type": "purchase", "amount": 50}
   - {"event_type": "view", "product": "shoe"}
   - {"event_type": "purchase", "amount": 100}

   Processing:
   - Read all three
   - Parse: Extract JSON
   - Filter: Keep only purchases
   - Window: Group by 5-minute periods
   - Count: 2 purchases in 14:00-14:05

   Output to BigQuery:
   - 14:00-14:05: 2 purchases
   - 14:05-14:10: 3 purchases (next batch)

   Time: 14:05:00 (next window)
   Repeats continuously
```

---

## 6. Advantages

### **Managed**
- No server setup
- Google scales for you
- Handles failures

### **Performance**
- Parallel processing
- Fast data movement
- Optimize automatically

### **Reliability**
- Exactly-once semantics
- No data loss
- Restarts on failure

---

## 7. Comparison with Alternatives

### **Cloud Dataflow vs Dataproc**

| Aspect | Dataflow | Dataproc |
|--------|---|---|
| **Management** | Fully managed | You manage clusters |
| **Setup** | Minutes | Hours |
| **Cost** | Pay per processing | Pay for running VMs |
| **Scaling** | Automatic | Manual |
| **Framework** | Apache Beam | Spark, Hadoop |

**When Dataflow**: Simple pipelines, auto-scaling

**When Dataproc**: Complex, need Spark/Hadoop

---

## 8. Real Cloud Usage

### **Example 1: ETL Pipeline (CSV → BigQuery)**

```
Scenario: Daily sales data processing

Current problem:
- 1GB CSV file daily
- Need to transform, validate
- Load to BigQuery
- Takes 30 minutes with manual scripts

Solution with Dataflow:
1. Create pipeline (transform CSV)
2. Deploy to Dataflow
3. Runs in 5 minutes automatically

Pipeline:
```
gs://sales-data/2024-01-15.csv
    ↓
[Read]
    ↓
[Parse CSV]
    ↓
[Validate] (remove invalid rows)
    ↓
[Calculate KPIs] (total, average, count)
    ↓
[Write to BigQuery]
```

Code:
```python
import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions

options = PipelineOptions(
    project='my-project',
    job_name='sales-etl',
    runner='DataflowRunner',  # Run on Dataflow
    region='us-central1'
)

class ValidateSalesRecord(beam.DoFn):
    def process(self, line):
        parts = line.split(',')
        if len(parts) == 5:
            sale_id, date, amount, product, status = parts
            try:
                amount = float(amount)
                if amount > 0:  # Valid
                    yield {
                        'sale_id': sale_id,
                        'date': date,
                        'amount': amount,
                        'product': product,
                        'status': status
                    }
            except ValueError:
                pass  # Skip invalid

with beam.Pipeline(options=options) as p:
    (p
     | 'Read' >> beam.io.ReadFromText('gs://sales-data/2024-01-15.csv')
     | 'Validate' >> beam.ParDo(ValidateSalesRecord())
     | 'Write' >> beam.io.WriteToBigQuery(
         table='my-project:sales.daily_sales',
         write_disposition=beam.io.BigQueryDisposition.WRITE_APPEND
     ))
```

Cost:
- Processing: 1GB data
- Time: 5 minutes
- Workers: Auto-scale (2-4 workers)
- Cost: ~$0.50 per day = $15/month

Alternative (manual scripts):
- Server running 24/7: $30-50/month
- ROI: Saves $15-35/month + no setup
```

---

### **Example 2: Real-Time Analytics (Pub/Sub → BigQuery)**

```
Scenario: E-commerce tracking page views

Architecture:
1. Website: Send page view events to Pub/Sub
2. Dataflow: Process events in real-time
3. BigQuery: Store analytics
4. Dashboard: Real-time stats

Pipeline:
```
[Website events]
    ↓ Pub/Sub
[Dataflow]
    | Parse event
    | Extract user, page, timestamp
    | 1-minute windows
    | Aggregate by page
    ↓
[BigQuery]
    ↓
[Dashboard] (shows: 125 users on page X this minute)
```

Pub/Sub event format:
```json
{
  "user_id": "user123",
  "page": "/products/shoes",
  "timestamp": "2024-01-15T14:32:45Z",
  "session_id": "sess_abc123"
}
```

Dataflow pipeline:
```python
with beam.Pipeline() as p:
    (p
     | 'Read Events' >> beam.io.ReadFromPubSub(
         topic='projects/project-id/topics/page_views'
     )
     | 'Parse' >> beam.Map(lambda x: json.loads(x))
     | '1 Minute Windows' >> beam.WindowInto(
         beam.window.FixedWindows(60)
     )
     | 'Group by Page' >> beam.GroupByKey()
     | 'Count Users' >> beam.Map(lambda x: {
         'page': x[0],
         'unique_users': len(set([e['user_id'] for e in x[1]]))
     })
     | 'Write Analytics' >> beam.io.WriteToBigQuery(
         table='project:analytics.page_views_per_minute'
     ))
```

Result:
- Dashboard updates every minute
- Shows real-time traffic
- No manual intervention
```

---

## 9. Real-World Analogy

**Cloud Dataflow = Assembly Line**

- **Raw materials**: CSV files, event streams
- **Workers**: Dataflow processors (auto-scale)
- **Each station**: Transform step
- **Output**: Processed data (BigQuery)
- **Management**: Automatic (Google handles)

---

## 10. When To Use

✅ **Batch ETL** (daily jobs)  
✅ **Real-time streaming** (Pub/Sub events)  
✅ **Complex transformations** (multi-stage)  
✅ **Large-scale data** (100GB+)  

---

## 11. When NOT To Use

❌ **Simple queries** (use BigQuery directly)  
❌ **One-time scripts** (write code directly)  

---

## 12. Interview Perspective

**Junior:**
```
"Dataflow processes data at scale.

Process:
1. Read data (CSV, Pub/Sub)
2. Transform (parse, filter)
3. Write result (BigQuery)

Benefit: Automatic scaling
"
```

**Senior:**
```
Windowing in streaming:

Challenge: Pub/Sub sends infinite events
Solution: Divide into windows

Tumbling windows (5 minutes):
- 14:00-14:05: Count events
- 14:05-14:10: Count events (new window)
- 14:10-14:15: Count events (new window)
- No overlap

Sliding windows (5 min, slide every 1 min):
- 14:00-14:05: Count
- 14:01-14:06: Count (overlaps)
- 14:02-14:07: Count (overlaps)
- Each event processed multiple times

Session windows (inactivity):
- Event arrives: Start window
- No events for 5 min: Close window
- Use: User session analytics
```

---

## 13. Memory Trick

**"BSWPW" - Dataflow priorities:**

- **B**atch and streaming
- **S**caling (automatic)
- **W**indowing (time slices)
- **P**ipeline (transform stages)
- **W**orkflows (ETL/ELT)

---

## Key Takeaway

**Cloud Dataflow for serverless data pipelines** - handles both batch and streaming workloads with automatic scaling. Perfect for ETL, real-time analytics, and complex transformations without infrastructure management.

---
