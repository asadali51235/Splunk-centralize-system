# Centralized Log Monitoring and Security Dashboard Using Splunk

A practical Splunk Enterprise lab for collecting, indexing, searching, visualizing, and monitoring logs from Linux SSH, Apache web server, and Windows Event Logs.

> **Project documentation:** This repository contains editable Markdown documentation, SPL query examples, configuration examples, and the original PDF. The original PDF lists screenshot placeholders, but it does not contain actual Splunk interface screenshots. Add your own screenshots to `screenshots/` when available.

## Project overview

The project demonstrates a centralized logging and monitoring workflow using Splunk Enterprise. Logs from multiple systems are collected and indexed, then searched and visualized through dashboards, reports, and alerts.

### Data sources

- Linux SSH authentication logs
- Apache web server access logs
- Windows Event Logs (Application, System, and Security)

### Implemented / documented capabilities

- Splunk Enterprise installation on Windows and CentOS
- Splunk Universal Forwarder configuration on Windows and CentOS
- Custom index planning and creation
- Log ingestion from multiple sources
- SPL searches and aggregations
- SSH security, Apache web, and Windows system monitoring dashboards
- Reports and alert use cases

## Architecture

```text
Linux SSH logs ───────┐
Apache access logs ───┼──> Splunk Enterprise ──> Search / Dashboards / Reports / Alerts
Windows Event Logs ───┘             ^
                                    |
                         Universal Forwarder
                         (Windows / CentOS)
```

## Repository structure

```text
SPLUNK/
├── README.md
├── original/
│   └── Splunk Log Monitoring Project Documentation.pdf
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-installation-and-forwarders.md
│   ├── 03-data-onboarding-and-indexes.md
│   ├── 04-dashboards.md
│   ├── 05-reports-alerts-and-security-use-cases.md
│   ├── 06-troubleshooting-and-appendix.md
│   └── screenshots-index.md
├── queries/
│   └── spl-queries.md
└── screenshots/
    └── README.md
```

## Index design

| Index | Data | Purpose |
|---|---|---|
| `ssh_index` | Linux SSH logs | Login monitoring |
| `apache_index` | Apache access logs | Web analytics |
| `local_window_index` | Windows Event Logs | System and security monitoring |

## Dashboards

### SSH Security Dashboard

Documented panels:
- Total SSH events
- Failed login attempts
- Successful logins
- Top source IPs
- Invalid users
- Events over time

### Apache Web Monitoring Dashboard

Documented panels:
- Total requests
- HTTP status codes
- Top client IPs
- Most requested URLs
- Request trend
- Error requests

### Windows System Monitoring Dashboard

Documented panels:
- Total events and events over time
- Top Event IDs
- CPU and memory usage
- Error events and security events
- Successful and failed logons

## Quick start

1. Read [Project Overview](docs/01-project-overview.md).
2. Follow [Installation and Forwarder Setup](docs/02-installation-and-forwarders.md).
3. Review [Data Onboarding and Indexes](docs/03-data-onboarding-and-indexes.md).
4. Build the [Dashboards](docs/04-dashboards.md).
5. Use the SPL examples in [SPL Queries](queries/spl-queries.md).

## Important notes before running commands

- Replace example IP addresses such as `192.168.1.100` with your actual Splunk server IP.
- Replace `YOUR_SPLUNK_SERVER_IP`, `YOUR_CENTOS_HOSTNAME`, and other placeholders with your environment's values.
- Never commit real passwords, tokens, private keys, or sensitive log data.
- The PDF includes example commands and environment-specific values. Validate them against your installed Splunk version and lab setup before running.
- The documented Windows host is `DESKTOP-9GQTE4E`; change it in searches if your host name differs.
- The documented Apache source is `apache_mixed_access_full (1).json`, host `webserver`, sourcetype `_json`. Change these filters if your actual ingestion metadata differs.

## Screenshots

The source PDF contains captions/placeholders for screenshots (pages 23–27), not actual Splunk UI captures. Add genuine screenshots to `screenshots/` and update [the screenshot index](docs/screenshots-index.md). Remove or blur usernames, IPs, hostnames, and other sensitive information before publishing.

## Original document

The original 29-page PDF is preserved in [`original/`](original/). The Markdown files are the editable, GitHub-readable version of its content.

## Project Author

**Asad Ali**

## Repository visibility

If you want this project visible only to your own GitHub account, create the GitHub repository as **Private**. Do not add collaborators. A private repository is not publicly browsable; anyone you explicitly grant access to may still view it.
