This option allows you to use the framework to perform a simple ping sweep of a network to quickly identify live hosts. You start the scan by providing the framework with four (4) options:
- Network (Ending in 0)
- Start IP
- End IP
- Number of pings to send

All responding host IPv4 addresses are appended to a *live_hosts.txt* file within the frameworks working directory as they are detected. 

**The framework is currently limited to scanning only /24 networks and does not currently support port scanning. Additional functionality will be added as development continues.**

### Ping Scan In Progress
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/live_hosts_in_progress.PNG)

### Ping Scan Results
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/live_hosts_results.PNG)

### Ping Scan Output
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/live_hosts_output.PNG)