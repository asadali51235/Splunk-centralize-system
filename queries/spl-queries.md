# SPL Query Reference

These searches are transcribed and organized from the project documentation. Confirm field names and metadata in your own indexed events before relying on a search.

## Basic SPL examples

Basic search:

```spl
index=ssh_index
```

Filter failed SSH passwords:

```spl
index=ssh_index "Failed password"
```

Aggregate Apache events by client IP:

```spl
index=apache_index
| stats count by clientip
```

Windows event time series:

```spl
index=local_window_index
| timechart count
```

## SSH security queries

### Failed password attempts

```spl
index=ssh_index "Failed password"
| stats count by src_ip
| sort - count
```

### Successful logins

```spl
index=ssh_index "Accepted password"
| stats count by user
```

### Invalid users

```spl
index=ssh_index "invalid user"
| stats count by src_ip
| sort - count
```

### Login trend

```spl
index=ssh_index
| timechart count
```

## Apache queries

### Total requests

```spl
index=apache_index
| stats count AS total_requests
```

### Status code distribution

```spl
index=apache_index
| stats count by status
```

### Top client IPs

```spl
index=apache_index
| stats count by clientip
| sort - count
| head 10
```

### Top URLs

```spl
index=apache_index
| stats count by uri_path
| sort - count
| head 10
```

### 404 errors

```spl
index=apache_index status=404
| stats count by uri_path
```

## Apache dashboard searches

The source document uses `source="apache_mixed_access_full (1).json"`, `host="webserver"`, and `sourcetype="_json"` for these dashboard searches.

### Total Web Requests

Visualization: Single Value

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json"
| stats count AS "Total Web Requests"
```

### Successful Responses

Visualization: Single Value

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json" method=GET status=200
| stats count AS "Successful Responses"
```

### Client Errors (4xx)

Visualization: Single Value

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json"
| where status>=400 AND status<500
| stats count AS "Client Errors"
```

### Server Errors (5xx)

Visualization: Single Value

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json"
| where status>=500 AND status<600
| stats count AS "Server Errors"
```

### Top Requested URIs

Visualization: Bar Chart

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json"
| stats count AS Hits by uri
| sort - Hits
| head 10
```

### Top Users by IP Address

Visualization: Bar Chart

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json"
| stats count AS Requests by ip
| sort - Requests
| head 10
```

### Geographic Traffic Map

Visualization: Choropleth Map

```spl
source="apache_mixed_access_full (1).json" host="webserver" sourcetype="_json" method=GET
| table ip
| iplocation ip
| stats count by Country
| geom geo_countries featureIdField="Country"
```

## Windows queries

### Total events

```spl
index=local_window_index host="DESKTOP-9GQTE4E"
| stats count AS "Total Events"
```

### Events over time

```spl
index=local_window_index host="DESKTOP-9GQTE4E"
| timechart span=1h count
```

### Top Event IDs

```spl
index=local_window_index host="DESKTOP-9GQTE4E"
| stats count by EventCode
| sort - count
| head 10
```

### Error events

```spl
index=local_window_index host="DESKTOP-9GQTE4E" (ERROR OR Error OR error)
| stats count AS "Error Events"
```

### Failed logons (Event ID 4625)

```spl
index=local_window_index EventCode=4625
| stats count by Account_Name
```

### Successful logons (Event ID 4624)

```spl
index=local_window_index EventCode=4624
| stats count by Account_Name
```

### CPU usage

```spl
index=local_window_index object=Processor counter="% Processor Time"
| timechart avg(Value) AS CPU_Usage
```

### Memory usage

```spl
index=local_window_index counter="Available MBytes"
| timechart avg(Value) AS Available_Memory_MB
```

## Windows dashboard searches

The dashboard lab section uses host `DESKTOP-9GQTE4E` and index `local_window_index`.

### Total Windows Events

Visualization: Single Value

```spl
index="local_window_index" host="DESKTOP-9GQTE4E"
| stats count AS "Total Events"
```

### Error Events

Visualization: Single Value

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" (ERROR OR Error OR error)
| stats count AS "Error Events"
```

### Successful Logons

Visualization: Single Value

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" EventCode=4624
| stats count AS "Successful Logons"
```

### Failed Logons

Visualization: Single Value

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" EventCode=4625
| stats count AS "Failed Logons"
```

### Top Event Sources

Visualization: Bar Chart

```spl
index="local_window_index" host="DESKTOP-9GQTE4E"
| stats count by SourceName
| sort - count
| head 10
```

### Failed Logons by Account

Visualization: Table

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" EventCode=4625
| stats count by Account_Name
| sort - count
```

### Privileged Logons (Event ID 4672)

Visualization: Table

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" EventCode=4672
| stats count by Account_Name
| sort - count
```

### CPU Usage Trend

Visualization: Area Chart

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" object=Processor counter="% Processor Time"
| timechart avg(Value) AS CPU_Usage
```

### Available Memory Trend

Visualization: Area Chart

```spl
index="local_window_index" host="DESKTOP-9GQTE4E" counter="Available MBytes"
| timechart avg(Value) AS Available_Memory_MB
```
