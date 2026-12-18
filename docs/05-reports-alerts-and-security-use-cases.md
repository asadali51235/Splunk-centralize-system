# 5. Reports, Alerts, and Security Use Cases

## Reports

The project document states that reports were saved for:

- Failed SSH logins
- Apache errors
- Windows security events

## Alerts

### SSH Brute Force Alert

Trigger if failed logins exceed 10 within 5 minutes.

### Apache Error Spike Alert

Trigger when HTTP 500 errors exceed the configured threshold.

### Windows Security Alert

Trigger when multiple failed logon events occur.

> These are alert use cases described in the project documentation. The source does not specify a complete alert SPL, schedule, trigger action, or exact HTTP 500 threshold for every alert. Configure those values in your own Splunk environment.

## Security use cases

### SSH brute force detection

Detect repeated failed SSH login attempts.

### Invalid user enumeration

Detect scans against non-existent accounts.

### Web attack detection

Analyze repeated 404/500 errors and suspicious URLs.

### Windows failed logon monitoring

Track Event ID `4625`.

### Privilege escalation monitoring

Track Event ID `4672`.

## Skills demonstrated

The project conclusion identifies practical work in:

- Splunk installation
- Data ingestion
- Index management
- SPL query writing
- Dashboard development
- Security monitoring
- Alert creation

The solution is described as expandable into a broader SIEM platform.
