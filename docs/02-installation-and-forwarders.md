# 2. Installation and Forwarder Configuration

This section reorganizes the installation and configuration steps from the original project document. Replace example values with values from your own lab.

## 2.1 Splunk Enterprise on Windows

### System requirements listed in the project

- Windows 10/11 or Windows Server
- Minimum 4 GB RAM (8 GB recommended)
- Minimum 20 GB free disk space
- Administrator privileges

### Installation steps

1. Download Splunk Enterprise from the [official download page](https://www.splunk.com/en_us/download/splunk-enterprise.html).
2. Double-click the `.msi` installer.
3. Accept the license agreement.
4. Choose Local System as the service account (as specified in the original guide).
5. Enter the administrator username and password.
6. Click **Install**.
7. Open Splunk Web at `http://localhost:8000`.

### Enable receiving port 9997

1. Go to **Settings → Forwarding and Receiving**.
2. Click **Configure Receiving**.
3. Add port `9997`.

### Create indexes

Create these indexes:

- `ssh_index`
- `apache_index`
- `local_window_index`

## 2.2 Splunk Enterprise on CentOS Linux

### Download and install

```bash
wget -O splunk.rpm "https://download.splunk.com/products/splunk/releases/latest/linux/splunk.x86_64.rpm"
sudo rpm -ivh splunk.rpm
```

### Start Splunk

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

### Enable boot start

```bash
sudo /opt/splunk/bin/splunk enable boot-start
```

### Open firewall ports

```bash
sudo firewall-cmd --permanent --add-port=8000/tcp
sudo firewall-cmd --permanent --add-port=9997/tcp
sudo firewall-cmd --reload
```

### Enable receiving

```bash
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:YOUR_PASSWORD
```

> Replace `YOUR_PASSWORD`. Do not put a real password in a script, screenshot, or public repository. The command syntax and download URL are retained from the project notes; check the current Splunk download page and your installed version before use.

## 2.3 Splunk Universal Forwarder on Windows

1. Download the [Splunk Universal Forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html).
2. During installation, choose:
   - On-Premises Splunk Enterprise Instance
   - Receiving server: `127.0.0.1:9997` or your Splunk server IP
   - Username: `admin`
   - Password: your Splunk password
3. Open Command Prompt as Administrator.

```bat
cd "C:\Program Files\SplunkUniversalForwarder\bin"
```

4. Start the forwarder:

```bat
splunk start --accept-license
```

5. Add the forward server:

```bat
splunk add forward-server 127.0.0.1:9997 -auth admin:YOUR_PASSWORD
```

6. Monitor Windows Event Logs:

```bat
splunk add monitor "WinEventLog:Application" -index local_window_index -auth admin:YOUR_PASSWORD
splunk add monitor "WinEventLog:System" -index local_window_index -auth admin:YOUR_PASSWORD
splunk add monitor "WinEventLog:Security" -index local_window_index -auth admin:YOUR_PASSWORD
```

7. Restart the forwarder:

```bat
splunk restart
```

8. Verify configuration:

```bat
splunk list monitor
splunk list forward-server
```

9. Verify data in Splunk:

```spl
index=local_window_index
| stats count
```

### Windows `inputs.conf`

Path:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

```ini
[WinEventLog://Application]
index = local_window_index
disabled = 0

[WinEventLog://System]
index = local_window_index
disabled = 0

[WinEventLog://Security]
index = local_window_index
disabled = 0
```

### Windows `outputs.conf`

Path:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf
```

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 127.0.0.1:9997
```

Use your Splunk server's reachable IP instead of `127.0.0.1` when the forwarder and Splunk Enterprise are on different machines.

### Useful Windows forwarder commands

```bat
splunk status
splunk start
splunk stop
splunk restart
splunk list monitor
splunk list forward-server
```

## 2.4 Splunk Universal Forwarder on CentOS

The Universal Forwarder collects Linux logs and sends them to Splunk Enterprise.

### 1. Download the package

The original document used this example package URL. Check the official download page for the current version and correct architecture before using it.

```bash
wget -O splunkforwarder.tgz "https://download.splunk.com/products/universalforwarder/releases/10.0.1/linux/splunkforwarder-10.0.1-e3bdab203ac8-Linux-x86_64.tgz"
```

### 2. Extract and move to `/opt`

```bash
tar -xvzf splunkforwarder.tgz
sudo mv splunkforwarder /opt/
```

### 3. Start the forwarder

```bash
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

Create the requested admin username and password when prompted.

### 4. Enable boot start

```bash
sudo /opt/splunkforwarder/bin/splunk enable boot-start
```

### 5. Add the Splunk server as a forwarding destination

Replace `YOUR_SPLUNK_SERVER_IP` with the IP address of the Splunk Enterprise server.

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server YOUR_SPLUNK_SERVER_IP:9997
```

Example from the project:

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.1.100:9997
```

Verify:

```bash
sudo /opt/splunkforwarder/bin/splunk list forward-server
```

### 6. Monitor log files

System logs:

```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/messages
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/secure
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/cron
```

Optional Apache logs:

```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/httpd/access_log
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/httpd/error_log
```

Custom application log:

```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /path/to/application.log
```

### 7. Restart the forwarder

```bash
sudo /opt/splunkforwarder/bin/splunk restart
```

### 8. Configure the firewall on the Splunk server

```bash
sudo firewall-cmd --permanent --add-port=9997/tcp
sudo firewall-cmd --reload
```

### 9. Enable receiving on Splunk Enterprise

1. Open Splunk Web.
2. Go to **Settings → Forwarding and Receiving**.
3. Click **Configure Receiving**.
4. Add port `9997`.

### 10. Verify data in Splunk

```spl
index=* host=YOUR_CENTOS_HOSTNAME
```

For Linux authentication events:

```spl
source="/var/log/secure"
```

### Important CentOS configuration files

- `/opt/splunkforwarder/etc/system/local/inputs.conf`
- `/opt/splunkforwarder/etc/system/local/outputs.conf`

Example `outputs.conf`:

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 192.168.1.100:9997
```

Example `inputs.conf`:

```ini
[monitor:///var/log/messages]
disabled = false

[monitor:///var/log/secure]
disabled = false
```

### Connectivity tests

```bash
telnet YOUR_SPLUNK_SERVER_IP 9997
```

Or:

```bash
nc -zv YOUR_SPLUNK_SERVER_IP 9997
```

### Recommended CentOS logs

- `/var/log/messages`
- `/var/log/secure`
- `/var/log/cron`
- `/var/log/yum.log`
- `/var/log/httpd/access_log`
- `/var/log/httpd/error_log`

### Combined setup example

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.1.100:9997
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/messages
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/secure
sudo /opt/splunkforwarder/bin/splunk restart
```

## 2.5 Useful Universal Forwarder commands

```bash
sudo /opt/splunkforwarder/bin/splunk status
sudo /opt/splunkforwarder/bin/splunk start
sudo /opt/splunkforwarder/bin/splunk stop
sudo /opt/splunkforwarder/bin/splunk restart
sudo /opt/splunkforwarder/bin/splunk list monitor
```
