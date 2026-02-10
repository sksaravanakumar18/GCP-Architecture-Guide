# Pub/Sub Lite — Low-Latency Pub/Sub

## Overview
Lower-cost, regional Pub/Sub service. Suitable for high-throughput, latency-sensitive workloads at lower cost than Pub/Sub (no autoscaling, regional only).

## When to use
Use for high-volume event streams requiring low latency and lower cost: regional requirements acceptable, manage capacity planning yourself.

## Key Concepts
- Capacity: pre-allocate storage and throughput (GB/month, MB/sec publish, MB/sec subscribe).
- Regional: single region deployment (not multi-region like Pub/Sub).
- Ordering: messages ordered per partition.
- Retention: customize retention period.
- Export to BigQuery: stream data for analysis.

## Setup
Create subscription:
```bash
gcloud pubsub lite subscriptions create my-sub \
  --location=us-central1 \
  --topic=my-topic \
  --capacity-gb=10 \
  --export-config=bigquery-config.json
```

## Publishing & Subscribing
Use Pub/Sub Lite client (similar to Pub/Sub):
```java
ApiCallable<PublishRequest, PublishResponse> publisher =
    AdminClient.create().publish(topic);

PublishRequest request = PublishRequest.newBuilder()
    .setTopic(TopicPath.format(projectId, location, topicId))
    .build();
```

## Cost Comparison
- Pub/Sub Lite: storage + throughput (predictable capacity).
- Pub/Sub: consumption-based (autoscales).

Use Pub/Sub Lite for:
- Predictable, sustained high-volume streams.
- Regional requirements.
- Cost-sensitive infrastructure.

## Ordering & Partitions
Messages ordered per partition (like Kafka).
- Set number of partitions based on throughput needs.
- Subscribers must process one partition at a time.

## Export to BigQuery
Stream events directly to BigQuery:
```bash
gcloud pubsub lite subscriptions update my-sub \
  --export-bigquery-dataset=projects/PROJECT/datasets/DATASET
```

## Best Practices
- Right-size capacity: monitor usage, adjust quotas.
- Use regional only if latency and cost are drivers.
- Export to BigQuery for data warehouse integration.

---

**Last Updated: February 8, 2026**
