# SLO Definitions — CloudOps Platform

## SLO 1: Availability
- Target: 99.9% uptime per month
- Measurement: Prometheus `up` metric
- Alert: PodDown fires if any service is down for more than 1 minute
- Status: ✅ Implemented and routed to Slack via Alertmanager

## SLO 2: CPU Saturation
- Target: Sustained CPU usage below 80% per container
- Measurement: `rate(container_cpu_usage_seconds_total[5m])`
- Alert: HighCPUUsage fires if CPU usage exceeds 80% for 5 minutes
- Status: ✅ Implemented and routed to Slack via Alertmanager

## SLO 3: Latency (Planned)
- Target: 95% of requests served under 500ms
- Measurement: HTTP response time metrics (requires app-level instrumentation, e.g. Prometheus client library in the vote/result services)
- Status: 🔲 Not yet instrumented — app does not currently expose HTTP latency metrics

## SLO 4: Error Rate (Planned)
- Target: Error rate below 1%
- Measurement: HTTP 5xx response ratio (requires app-level instrumentation)
- Status: 🔲 Not yet instrumented