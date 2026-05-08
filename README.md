# Day-77----Observability-Project-Full-Stack-with-Docker-Compose

## Task
Four days of building -- Prometheus, Node Exporter, cAdvisor, Grafana, Loki, Promtail, OpenTelemetry Collector, and alerting. Today you put it all together using a production-ready reference architecture.

You will clone the observability-for-devops reference repo, spin up the complete 8-service stack in one command, validate every data flow end to end, build a unified dashboard, and document the entire setup as if you were handing it off to a teammate.

## Expected Output

- The full observability stack running from the reference repository
- All Prometheus targets UP and healthy
- Grafana showing metrics dashboards and log panels from a single interface
- Traces flowing through the OTEL Collector
- A unified "Production Overview" dashboard in Grafana
- A markdown file: day-77-observability-project.md

# Challenge Tasks

# Task 1: Clone and Launch the Reference Stack

Clone the reference repository that contains the complete observability setup:

<img width="587" height="47" alt="image" src="https://github.com/user-attachments/assets/76624b30-e3ea-495a-a2cc-0f83a718fb86" />

Examine the project structure:

<img width="389" height="41" alt="image" src="https://github.com/user-attachments/assets/5f94dfa7-b1af-4df2-82d4-0d6267370ef5" />

<img width="590" height="286" alt="image" src="https://github.com/user-attachments/assets/8a73be03-a367-417b-a3b6-b3e7dafd19a2" />

Launch the entire stack:

<img width="269" height="38" alt="image" src="https://github.com/user-attachments/assets/6f6cbfcf-ad67-461a-88a2-bdfd037bda66" />

Wait for all containers to start:

<img width="216" height="43" alt="image" src="https://github.com/user-attachments/assets/580b525e-07fc-4321-8304-2b937bce4008" />

All 8 services should show as running:

|Service|Port|Check|
|--------|----|-----|
|Prometheus|9090|http://localhost:9090|
|Node Exporter|9100|curl http://localhost:9100/metrics | head -5|
|cAdvisor|8080|http://localhost:8080|
|Grafana|3000|http://localhost:3000 (admin/admin)|
|Loki|3100|curl http://localhost:3100/ready|
|Promtail|9080|Internal only|
|OTEL Collector|4317/4318|docker logs otel-collector|
|Notes App|8000|http://localhost:8000|

# Task 2: Validate the Metrics Pipeline

Confirm Prometheus is scraping all targets:

1. Open http://localhost:9090/targets
2. Verify all 4 scrape jobs are UP:
   - prometheus (self-monitoring)
   - node-exporter (host metrics)
   - docker / cadvisor (container metrics)
   - otel-collector (OTLP metrics)
   
Run these validation queries:

<img width="520" height="273" alt="image" src="https://github.com/user-attachments/assets/dee9270c-2c80-4712-a428-9c7650a80fdd" />

# Task 3: Validate the Traces Pipeline

Send OTLP traces to the collector:

<img width="409" height="528" alt="image" src="https://github.com/user-attachments/assets/d404f8ac-e281-4a02-9bd3-862b8d7dc96d" />

This simulates a two-span trace: an HTTP request that calls a database query.

Check the debug output:

<img width="455" height="34" alt="image" src="https://github.com/user-attachments/assets/3e23eaf5-5999-4690-a4fa-adf932917814" />









