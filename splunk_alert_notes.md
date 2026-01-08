# Splunk Alert Analysis Notes

## Overview
This document contains my hands-on notes from Splunk lab exercises. It focuses on alert review, log analysis, and basic incident investigation.

---

## 1. Alert Triage
- Reviewed alerts generated in Splunk.
- Identified **false positives vs real threats**.
- Documented **priority and severity** for each alert.

---

## 2. Log Analysis
- Extracted relevant events using Splunk queries:
  ```spl
  index=main sourcetype=linux_secure "Failed password"
