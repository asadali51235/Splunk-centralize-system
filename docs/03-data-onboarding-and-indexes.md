# 3. Data Onboarding and Indexes

## Data sources

### SSH logs

Collected from Linux authentication logs.

Example path:

```text
/var/log/secure
```

### Apache logs

Collected from web server access logs.

Example path:

```text
/var/log/httpd/access_log
```

### Windows logs

Collected using Splunk Universal Forwarder.

Event logs listed in the project:

- Security
- System
- Application

## Index design

| Index name | Data type | Purpose |
|---|---|---|
| `ssh_index` | Linux SSH logs | Login monitoring |
| `apache_index` | Apache access logs | Web analytics |
| `local_window_index` | Windows Event Logs | System and security monitoring |

## Data onboarding steps

### SSH logs

In Splunk Web:

**Settings → Add Data → Upload → Select SSH JSON file → Set index = `ssh_index`**

### Apache logs

In Splunk Web:

**Settings → Add Data → Upload → Select log file → Set index = `apache_index`**

### Windows real-time logs

Windows Event Logs are received automatically through the configured Universal Forwarder.

## Apache dashboard lab data

The Apache dashboard section in the source document identifies:

- File: `apache_mixed_access_full (1).json`
- Host: `webserver`
- Sourcetype: `_json`
- Index: `apache_index`

If your actual source name, host, sourcetype, or index differs, update the SPL filters accordingly.

## Windows dashboard lab data

The Windows dashboard section identifies:

- Index: `local_window_index`
- Host: `DESKTOP-9GQTE4E`
- Source: `WinEventLog:*`
- Additional performance counters collected from PerfMon

Update the host filter if your Windows computer uses a different hostname.
