# ELK Log Correlation Notes

## Overview
These are notes from my ELK (Elasticsearch, Logstash, Kibana) lab exercises. Focus is on log ingestion, correlation, and alert detection.

---

## 1. Log Ingestion
- Ingested logs from Linux servers into Elasticsearch using Logstash.
- Verified data in Kibana dashboards.
- Fields extracted:
  - Timestamp
  - Hostname
  - Event type
  - User/IP information

---

## 2. Log Correlation
- Correlated multiple events to identify suspicious activity:
  - Example: Multiple failed SSH attempts followed by a successful login.
  - Example: High volume of HTTP 404 errors from a single IP.
- Used **Kibana queries** for analysis:
  ```kibana
  host:"webserver01" AND status:404
