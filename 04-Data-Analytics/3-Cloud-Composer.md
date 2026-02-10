# Cloud Composer - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud Composer** is GCP's fully managed Apache Airflow service providing serverless workflow orchestration with native GCP integrations, DAG (Directed Acyclic Graph) scheduling, complex task dependencies, error handling/retry logic, Cloud Monitoring integration, Cloud Logging, Pub/Sub triggering, BigQuery, Dataflow, GKE, and Cloud Storage operators enabling enterprise data pipeline orchestration, machine learning workflow management, and batch job scheduling without infrastructure management.

---

## 2. Plain English Meaning

Cloud Composer is like **an orchestra conductor for data pipelines**:

- **Schedules jobs**: Runs at specific times
- **Manages dependencies**: Job A finishes → Job B starts
- **Handles failures**: Retries automatically
- **Monitors progress**: Tracks each step
- **Coordinates tasks**: Multiple jobs together
- **No setup**: Google manages infrastructure

---

## 3. Why This Exists

**Before Cloud Composer:**
- Cron jobs scattered everywhere
- Complex dependencies (hard to manage)
- Failures crash everything
- No central visibility
- Rerun jobs manually

**Cloud Composer solves:**
- Central orchestration
- Automatic dependencies
- Built-in retry logic
- Full visibility
- Easy reruns

---

## 4. Core Components

### **DAG (Directed Acyclic Graph)**
- **Meaning**: Workflow definition
- **Nodes**: Tasks
- **Edges**: Dependencies
- **Result**: Sequence of operations

### **Task**
- **Meaning**: Single operation
- **Types**: Python, Bash, GCP operator, custom
- **Duration**: Seconds to hours
- **Dependencies**: Can depend on other tasks

### **Operator**
- **Meaning**: Predefined action
- **Examples**:
  - BigQueryInsertJobOperator (run query)
  - DataflowTemplateOperator (run Dataflow)
  - KubernetesPodOperator (run on GKE)
  - PythonOperator (run Python code)

### **Trigger**
- **Schedule**: Cron-based (daily, hourly)
- **Pub/Sub**: Event-driven
- **External**: API call

### **SLA (Service Level Agreement)**
- **Meaning**: Max time for task
- **Alert**: Notify if exceeded
- **Example**: Task must finish in 1 hour

---

## 5. How It Works

### **DAG Definition and Execution:**

```
1. Define DAG (Python file):
   ```python
   from airflow import DAG
   from airflow.operators.python import PythonOperator
   from airflow.providers.google.cloud.operators.bigquery import BigQueryInsertJobOperator
   from datetime import datetime, timedelta

   default_args = {
       'owner': 'analytics-team',
       'retries': 2,
       'retry_delay': timedelta(minutes=5)
   }

   dag = DAG(
       'daily_analytics_pipeline',
       default_args=default_args,
       description='Daily analytics ETL',
       schedule_interval='0 2 * * *',  # 2 AM daily
       start_date=datetime(2024, 1, 1),
       catchup=False
   )

   # Task 1: Query data
   extract_data = BigQueryInsertJobOperator(
       task_id='extract_data',
       configuration={
           'query': {
               'query': 'SELECT * FROM raw_events WHERE date = CURRENT_DATE()',
               'useLegacySql': False
           }
       },
       dag=dag
   )

   # Task 2: Transform (Python)
   def transform_data():
       print("Transforming data...")
       # Process results
   
   transform = PythonOperator(
       task_id='transform',
       python_callable=transform_data,
       dag=dag
   )

   # Task 3: Load to warehouse
   load_data = BigQueryInsertJobOperator(
       task_id='load',
       configuration={
           'load': {...}
       },
       dag=dag
   )

   # Define dependencies
   extract_data >> transform >> load_data
   ```

2. Deploy to Cloud Composer:
   - Upload DAG file to gs://composer-bucket/dags/
   - Cloud Composer auto-detects
   - Airflow scheduler validates

3. Scheduler triggers (daily at 2 AM):
   - Checks DAG: extract_data task ready?
   - Yes: Execute extract_data
   - Wait for completion

4. First task completes:
   - extract_data: SUCCESS ✓
   - Scheduler: Check next task (transform)
   - Dependency met: Run transform

5. Second task runs:
   - transform: Processing...
   - Completes: SUCCESS ✓
   - Scheduler: Check load_data

6. Final task runs:
   - load_data: Loading to warehouse...
   - Completes: SUCCESS ✓

7. Entire pipeline done:
   - DAG: Complete ✓
   - Duration: 3 minutes
   - All tasks succeeded
   - Logs recorded
```

### **Retry Logic:**

```
Scenario: Network glitch during task

1. Task execution:
   - query_database: Starts
   - Query: Running...
   - Network error: Connection timeout
   - Task: FAILED ✗

2. Automatic retry:
   - Retry count: 2 (configured)
   - Retry delay: 5 minutes (configured)
   - After 5 min: Re-run query_database

3. Second attempt:
   - query_database: Starts (retry 1)
   - Network: Working now
   - Query: SUCCESS ✓
   - Pipeline: Continues

4. If failed again:
   - Wait 5 min: Retry attempt 2
   - Still fails: Mark as FAILED
   - Stop pipeline (don't run dependent tasks)
   - Alert: Notify on-call engineer

5. Manual recovery:
   - Engineer investigates
   - Fixes issue (database restart, etc.)
   - Reruns from failed task (or entire DAG)
```

---

## 6. Advantages

### **Orchestration**
- Complex dependencies
- Automatic scheduling
- Retry logic

### **Visibility**
- Monitor progress
- See all jobs
- Historical tracking

### **Integration**
- Works with all GCP services
- BigQuery, Dataflow, GKE
- Native operators

---

## 7. Comparison with Alternatives

### **Cloud Composer vs Cloud Scheduler**

| Aspect | Cloud Composer | Cloud Scheduler |
|--------|---|---|
| **Complexity** | Complex pipelines | Simple jobs |
| **Dependencies** | Full DAG support | No dependencies |
| **Monitoring** | Built-in | Limited |
| **Cost** | $0.20-0.25/hour | $0.10 per job |

**When Composer**: Complex workflows, dependencies

**When Scheduler**: Simple scheduled jobs

---

## 8. Real Cloud Usage

### **Example 1: Daily ETL Pipeline**

```
Scenario: E-commerce analytics

Daily workflow:
1. Extract data from transactional DB
2. Aggregate orders
3. Calculate metrics
4. Generate report
5. Email to stakeholders

Cloud Composer DAG:
```
extract_db
    ↓
[Wait 5 min if fails, retry 2x]
    ↓
aggregate_orders
    ↓
[Wait 5 min if fails, retry 2x]
    ↓
calculate_metrics
    ↓
generate_report
    ↓
email_report
```

Code:
```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.providers.google.cloud.operators.bigquery import BigQueryCreateEmptyTableOperator
from airflow.utils.dates import days_ago

default_args = {
    'owner': 'analytics',
    'retries': 2,
    'retry_delay': timedelta(minutes=5)
}

dag = DAG(
    'ecommerce_daily_etl',
    default_args=default_args,
    schedule_interval='0 2 * * *',  # 2 AM daily
    start_date=days_ago(1)
)

def extract():
    print("Extracting data from transactional DB")

def aggregate():
    print("Aggregating orders")

def calculate():
    print("Calculating metrics")

extract_task = PythonOperator(task_id='extract', python_callable=extract, dag=dag)
aggregate_task = PythonOperator(task_id='aggregate', python_callable=aggregate, dag=dag)
calculate_task = PythonOperator(task_id='calculate', python_callable=calculate, dag=dag)

extract_task >> aggregate_task >> calculate_task
```

Execution:
- Daily at 2 AM
- If extract fails: Retry after 5 min
- If all succeed: Pipeline completes (~10 min)
- Cost: ~$0.20/hour × 30 days = $144/month
```

---

### **Example 2: Machine Learning Pipeline**

```
Scenario: Daily model retraining

Tasks:
1. Extract features from data warehouse
2. Prepare training data
3. Train ML model (Vertex AI)
4. Evaluate model performance
5. If better: Deploy model

DAG:
```
extract_features
    ↓
prepare_data
    ↓
train_model (Vertex AI)
    ↓
evaluate_model
    ├─ If accuracy > 0.95 → deploy_model
    └─ If accuracy ≤ 0.95 → alert_team
```

Benefits:
- Automated retraining daily
- Only deploys if better (evaluation)
- Alerts if performance drops
- No manual interventions
```

---

## 9. Real-World Analogy

**Cloud Composer = Automation System at Factory**

- **Assembly line**: DAG
- **Each step**: Task
- **Manager**: Airflow scheduler
- **If step fails**: Retry logic
- **Quality check**: Monitoring

---

## 10. When To Use

✅ **Daily/scheduled ETL**  
✅ **Complex data pipelines**  
✅ **ML model retraining**  
✅ **Multi-step workflows**  

---

## 11. When NOT To Use

❌ **Simple scheduled jobs** (use Cloud Scheduler)  
❌ **Real-time events** (use Pub/Sub directly)  

---

## 12. Interview Perspective

**Junior:**
```
"Cloud Composer schedules and manages workflows.

Process:
1. Write DAG (Python)
2. Define tasks
3. Set dependencies
4. Deploy to Cloud Composer
5. Scheduler runs automatically

Benefit: Complex workflows managed
"
```

**Senior:**
```
DAG design patterns:

Linear pipeline:
extract → transform → load
(sequential, straightforward)

Parallel tasks:
```
    → task_a →
task_start                 → task_final
    → task_b →
```
(multiple tasks run simultaneously)

Complex DAG:
```
extract_a     extract_b
    ↓             ↓
    ←─────merge────→
        ↓
    transform
        ↓
    load_warehouse
```

SLA monitoring:
- Each task: Set max duration
- If exceeds: Alert (doesn't fail)
- Use: Catch bottlenecks
```

---

## 13. Memory Trick

**"DATSEO" - Cloud Composer priorities:**

- **D**AG (workflow)
- **A**irflow (orchestration engine)
- **T**asks (operations)
- **S**cheduler (timing)
- **E**rror handling (retry logic)
- **O**rchestration (dependencies)

---

## Key Takeaway

**Cloud Composer for enterprise workflow orchestration** - complex pipelines with dependencies, retries, and monitoring. Perfect for daily ETL, ML retraining, and multi-step data workflows without managing infrastructure.

---
