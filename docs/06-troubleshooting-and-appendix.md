# 6. Troubleshooting and Appendices

## Troubleshooting

### No data in search

- Verify the index name.
- Verify the selected time range.
- Check host and sourcetype.

### Forwarder not sending data

Run:

```bash
splunk list forward-server
```

### Port 9997 not listening

In Splunk Web, open:

**Settings → Forwarding and Receiving → Configure Receiving**

Confirm that receiving is configured on port `9997`. Also check network and firewall connectivity between the forwarder and Splunk server.

### Incorrect fields

Check the sourcetype and field extractions.

## Future enhancements

The source project proposes:

- Integrate firewall logs.
- Add real-time alerts.
- Use lookup tables.
- Build drill-down dashboards.
- Integrate with email notifications.
- Add anomaly detection using Splunk ML Toolkit.

## Appendix A: Recommended visualizations

| Use case | Visualization |
|---|---|
| Total Events | Single Value |
| Event Trend | Line Chart |
| Top IPs | Bar Chart |
| Status Codes | Pie Chart |
| Event IDs | Column Chart |
| CPU Usage | Area Chart |
| Login Attempts | Table |

## Appendix B: Important ports

| Port | Purpose |
|---|---|
| 8000 | Splunk Web |
| 8089 | Management Port |
| 9997 | Receiving Port |
| 514 | Syslog (optional) |

## Appendix C: Useful commands

Check Splunk status:

```bash
splunk status
```

Restart Splunk:

```bash
splunk restart
```

List forward servers:

```bash
splunk list forward-server
```

Show listening ports (Windows example):

```bat
netstat -an | find "9997"
```

## Conclusion

The project describes a centralized monitoring solution using Splunk. Logs from Linux SSH, Apache, and Windows systems are collected and analyzed. Custom dashboards and reports provide operational and security visibility.
