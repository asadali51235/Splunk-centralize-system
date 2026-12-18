# 4. Dashboard Development

The project describes three major dashboards: SSH Security, Apache Web Monitoring, and Windows System Monitoring.

## 4.1 SSH Security Dashboard

Documented panels:

- Total SSH Events
- Failed Login Attempts
- Successful Logins
- Top Source IPs
- Invalid Users
- Events Over Time

Related SPL examples are in [the query reference](../queries/spl-queries.md#ssh-security-queries).

## 4.2 Apache Web Monitoring Dashboard

### Objective

Create an interactive dashboard to analyze Apache web server logs and visualize:

- Total web requests
- Successful responses
- Client errors (4xx)
- Server errors (5xx)
- Top requested URIs
- Top users by IP address
- Geographic distribution of traffic

### Lab data

- File: `apache_mixed_access_full (1).json`
- Host: `webserver`
- Sourcetype: `_json`
- Index: `apache_index`

### Shared time range input

1. Open the dashboard in Edit mode.
2. Click **Add Input**.
3. Select **Time**.
4. Click the pencil icon.
5. Set Label to `Time Range`.
6. Set Token to `time_range`.
7. Save.
8. Add another input, select **Submit**, and save.
9. For each panel, set the time source to the shared `time_range` token.

### Panels and searches

See [Apache dashboard SPL](../queries/spl-queries.md#apache-dashboard-searches) for the exact searches used for:

1. Total Web Requests — Single Value
2. Successful Responses — Single Value
3. Client Errors — Single Value
4. Server Errors (5xx) — Single Value
5. Top Requested URIs — Bar Chart
6. Top Users by IP Address — Bar Chart
7. Web Traffic by Client IP Addresses — Choropleth Map

### Recommended layout

| Row | Panels |
|---|---|
| 1 | Total Web Requests, Successful Responses, Client Errors, Server Errors |
| 2 | Top Requested URIs, Top Users by IP Address |
| 3 | Web Traffic by Client IP Addresses |

## 4.3 Windows System Monitoring Dashboard

### Objective

Create an interactive dashboard to monitor Windows system and security logs and visualize:

- Total Windows events
- Error events
- Successful logons
- Failed logons
- Top Event IDs
- Events over time
- CPU usage
- Available memory

### Lab data

- Index: `local_window_index`
- Host: `DESKTOP-9GQTE4E`
- Source: `WinEventLog:*`
- Additional performance counters collected from PerfMon

### Shared time range input

1. Open the dashboard in Edit mode.
2. Click **Add Input**.
3. Select **Time**.
4. Click the pencil icon.
5. Set Label to `Time Range` and Token to `time_range`.
6. Save.
7. Add a **Submit** input and save.
8. Set all panel time sources to the shared `time_range` token.

### Panels and searches

See [Windows dashboard SPL](../queries/spl-queries.md#windows-dashboard-searches) for the searches used for:

1. Total Windows Events — Single Value
2. Error Events — Single Value
3. Successful Logons (Event ID 4624) — Single Value
4. Failed Logons (Event ID 4625) — Single Value
5. Top Event IDs — Bar Chart
6. Top Event Sources — Bar Chart
7. Events Over Time — Line Chart
8. Failed Logons by Account — Table
9. Privileged Logons (Event ID 4672) — Table
10. CPU Usage Trend — Area Chart
11. Available Memory Trend — Area Chart

### Recommended layout

| Row | Panels |
|---|---|
| 1 | Total Windows Events, Error Events, Successful Logons, Failed Logons |
| 2 | Top Event IDs, Top Event Sources |
| 3 | Events Over Time |
| 4 | CPU Usage (%), Available Memory (MB) |
| 5 | Failed Logons by Account, Privileged Logons |

## Dashboard screenshots

The source PDF lists screenshot placeholders for Apache and Windows dashboards. It does not include actual Splunk dashboard captures. Add your own captures using the filenames listed in [the screenshot index](screenshots-index.md).
