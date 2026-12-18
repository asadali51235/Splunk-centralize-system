# 1. Project Overview

## Project title

**Centralized Log Monitoring and Security Dashboard Using Splunk**

## Introduction

This project demonstrates a centralized logging and monitoring solution using Splunk Enterprise. Logs from multiple systems are collected, indexed, analyzed, and visualized through dashboards.

## Data sources

- Linux SSH authentication logs
- Apache web server logs
- Local Windows Event Logs

## Objectives

- Centralize logs from different systems.
- Monitor server and security events.
- Detect suspicious activities.
- Visualize data using dashboards.
- Generate reports for analysis.
- Build practical knowledge of Splunk.

## Splunk overview

Splunk is a platform used to collect, index, search, analyze, and visualize machine-generated data.

Common use cases listed in the project:

- Security monitoring (SIEM)
- Infrastructure monitoring
- Application performance monitoring
- Audit and compliance
- Operational intelligence

## Core Splunk concepts

| Concept | Meaning | Examples in this project |
|---|---|---|
| Index | Repository where Splunk stores data | `ssh_index`, `apache_index`, `local_window_index` |
| Source | Original file or input path | `/var/log/secure`, `/var/log/httpd/access_log`, `WinEventLog:Security` |
| Sourcetype | Describes the data format | `linux_secure`, `access_combined`, `WinEventLog:Security` |
| Host | System sending data | `LinuxServer`, `WebServer`, `DESKTOP-9GQTE4E` |
| Forwarder | Lightweight Splunk agent used to send logs to Splunk Enterprise | Universal Forwarder |
| Search head | Interface used to search and create dashboards | Splunk Web |
| Dashboard | Collection of visual panels showing real-time and historical data | SSH, Apache, Windows dashboards |

## System architecture

```text
Windows Event Logs ──┐
                     │
SSH Logs (Linux) ────┼──> Splunk Enterprise ──> Dashboards / Reports / Alerts
                     │
Apache Logs ─────────┘
```

| Component | Purpose |
|---|---|
| Splunk Enterprise | Central log analysis platform |
| Universal Forwarder | Sends logs from monitored systems |
| Linux Server | Provides SSH logs |
| Apache Server | Provides access logs |
| Dashboards | Visualization layer |

## Data sources and paths

| Source | Description | Example path / input |
|---|---|---|
| SSH | Linux authentication logs | `/var/log/secure` |
| Apache | Web server access logs | `/var/log/httpd/access_log` |
| Windows | Collected using Universal Forwarder | Security, System, Application event logs |

## Index design

| Index name | Data type | Purpose |
|---|---|---|
| `ssh_index` | Linux SSH logs | Login monitoring |
| `apache_index` | Apache access logs | Web analytics |
| `local_window_index` | Windows Event Logs | System and security monitoring |

## Data onboarding summary

- **SSH logs:** Settings → Add Data → Upload → select SSH JSON file → set index to `ssh_index`.
- **Apache logs:** Settings → Add Data → Upload → select log file → set index to `apache_index`.
- **Windows real-time logs:** received automatically from the Universal Forwarder.

## Search Processing Language (SPL)

SPL is used to search and analyze data. The project includes basic searches, filtering, aggregation, and time-series examples in [the SPL query reference](../queries/spl-queries.md).
