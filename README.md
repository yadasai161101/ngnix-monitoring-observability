# 🚀 NGINX Monitoring & Observability Lab

This repository documents a complete observability setup built on **Proxmox VE**, using two Ubuntu VMs. The goal of this lab is to monitor a web server’s performance and centralize its logs using modern open-source monitoring tools.

---

## 🖥️ VM Overview

### 💠 VM1 – NGINX Web Server (Ubuntu 22.04)
This VM generates metrics and logs that will be monitored.

Installed components:
- **NGINX** – serves web traffic and generates access/error logs.
- **Node Exporter** – exposes Linux system metrics (CPU, RAM, Disk, Network) for Prometheus.
- **NGINX Prometheus Exporter** – exposes HTTP-level metrics such as connections and request rates.
- **Promtail** – reads NGINX log files and forwards them to Loki.

This VM acts as the **data source** for both metrics and logs.

---

### 💠 VM2 – Monitoring Stack (Ubuntu 22.04)
This VM collects, stores, and visualizes all observability data.

Installed components:
- **Prometheus** – scrapes exporters and stores time-series metrics.
- **Loki** – centralizes logs sent from Promtail without heavy indexing.
- **Grafana** – provides dashboards for metrics and a query interface for logs.

This VM acts as the **monitoring and visualization backend**.

---

## 📊 What This Lab Demonstrates
- Real-time visibility into OS resource consumption.
- Insight into NGINX performance (requests, connections, status codes).
- Aggregation of access/error logs in a central location.
- Unified dashboards that correlate logs and metrics for troubleshooting.

---

## 🔍 Validation Checklist
- Prometheus targets show **UP**
- Loki receives log entries from Promtail
- Grafana datasources test successfully
- Dashboards display live metrics and logs

---

## 🛠 Technology Used
Prometheus · Grafana · Loki · Promtail · Node Exporter · nginx-exporter · Ubuntu 22.04 · Proxmox VE

---

## 📁 Documentation Included
A setup document is included in the repository containing:
- Installation commands
- Configuration files
- Service definitions
- Verification steps

This can be used as a **step-by-step guide** to reproduce the environment.

---

- Promta<img width="1920" height="1080" alt="Screenshot 2025-12-19 150720" src="https://github.com/user-attachments/assets/da1fc505-cc70-4c1d-ab35-f5f3aa02f900" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150705" src="https://github.com/user-attachments/assets/da6d0947-1d0f-46ec-adc8-c5047942451f" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150655" src="https://github.com/user-attachments/assets/ffbb0f31-d04e-4abd-8370-2ecb711fa341" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150644" src="https://github.com/user-attachments/assets/4f860a40-a6d8-4b27-a668-e00444887dbf" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150628" src="https://github.com/user-attachments/assets/d64f60eb-87f6-4898-acb1-a706bb510fd6" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150618" src="https://github.com/user-attachments/assets/c79a26fa-6e8b-4a0c-95f3-57e022ddcd96" />
<img width="1920" height="1080" alt="Screenshot 2025-12-19 150732" src="https://github.com/user-attachments/assets/26d45a77-b227-48c3-88f2-96cd5dc2e1a8" />
