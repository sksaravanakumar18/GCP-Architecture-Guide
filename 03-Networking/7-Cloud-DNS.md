# Cloud DNS — Managed DNS Service

## Overview
Managed Domain Name System (DNS) service. Host DNS zones, manage records, and resolve domain names at scale with low latency globally.

## When to use
Use for domain management: route traffic to services, implement failover, support hybrid cloud DNS resolution.

## Key Concepts
- DNS zones: managed zone for a domain (example.com).
- Records: A, AAAA, CNAME, MX, TXT, NS, SRV, ALIAS.
- Routing policies: simple, round-robin, geolocation, failover.
- DNSSEC: secure DNS with cryptographic signing.
- Private zones: DNS resolution within VPC only.

## Setup
Create a managed zone:
```bash
gcloud dns managed-zones create example-zone \
  --dns-name=example.com \
  --description="Zone for example.com"
```

List nameservers (update domain registrar):
```bash
gcloud dns managed-zones describe example-zone
```

## DNS Records
Add A record:
```bash
gcloud dns record-sets create example.com \
  --rrdatas=34.56.78.90 \
  --ttl=300 \
  --type=A \
  --zone=example-zone
```

Add CNAME for subdomain:
```bash
gcloud dns record-sets create api.example.com \
  --rrdatas=34.56.78.90 \
  --ttl=300 \
  --type=CNAME \
  --zone=example-zone
```

## Routing Policies
Round-robin (load distribution):
```bash
gcloud dns record-sets update example.com \
  --rrdatas=34.56.78.90,34.56.78.91,34.56.78.92 \
  --ttl=60 \
  --type=A \
  --zone=example-zone
```

Geolocation routing (route by location):
```bash
gcloud dns record-sets create geo.example.com \
  --routing-policy-type=geo \
  --routing-policy-data=us:34.56.78.90,eu:34.56.78.91 \
  --type=A \
  --zone=example-zone
```

## Private Zones
Create private zone for VPC-only resolution:
```bash
gcloud dns managed-zones create internal-zone \
  --dns-name=internal.example.com \
  --visibility=private \
  --networks=default
```

Services in VPC resolve internal.example.com → private IP only.

## Integration with GCP Services
Point to Cloud Run:
```bash
gcloud dns record-sets create api.example.com \
  --rrdatas=run.app \
  --type=CNAME \
  --ttl=300 \
  --zone=example-zone
```

## Health Checks & Failover
Create health check for failover routing:
```bash
gcloud compute health-checks create http health-check-1 \
  --port=80 \
  --request-path=/healthz
```

Configure failover in DNS:
- Primary: 34.56.78.90 (monitored).
- Secondary: 34.56.78.91 (if primary unhealthy).

## DNSSEC
Enable DNSSEC signing:
```bash
gcloud dns managed-zones update example-zone \
  --dnssec-state=on
```

## Cost Optimization
- Standard: $0.20/zone/month, $0.40/million queries.
- No egress charges for DNS queries.
- Private zones: $6/month per zone.

## Best Practices
- Set appropriate TTLs: high TTL for stable records, low for frequently changing IPs.
- Use private zones for internal services.
- Enable DNSSEC for security-sensitive domains.
- Monitor query patterns and performance.

---

**Last Updated: February 8, 2026**
