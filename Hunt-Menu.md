# Hunting 101
Once you have gone through the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu), you are ready to begin your hunt. The `[2] : Hunt Menu` option from the main menu will bring you to the hunt menu. Every investigation within this menu will output a single .csv file containing the results of all remote hosts for each investigation performed. Examples of proper input for each investigation task can be found [here](https://github.com/ajhanisch/hunt-iocs/tree/master/iocs).

### Hunt Menu
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/menu_hunt.PNG)

## [1] : Determine live hosts on network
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

## [2] : Investigate registry key based IOCs
This option allows you to look for registry key names or values matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `registry key based IOCs`. 

**The framework is currently limited to looking in to the following registry paths. Additional functionality will be added as development continues.**

* HKLM:\Software\Microsoft\Windows\CurrentVersion\Run
* HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce
* HKCU:\Software\Microsoft\Windows\CurrentVersion\Run
* HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce

## [3] : Investigate dns based IOCs
This option allows you to look for DNS resolution entries matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `dns based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-DnsClientCache
```

## [4] : Investigate ip based IOCs
This option allows you to look for established IPv4 connections matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `ip based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-NetTCPConnection
```

## [5] : Investigate file based IOCs
This option allows you to look for files matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `file based IOCs`. 

**The framework is currently limited to searching within the C:\ drive. Additional functionality will be added as development continues.**

## [6] : Investigate user based IOCs
This option allows you to look for users matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `user based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-LocalUser
```

## [7] : Investigate hosts file based IOCs
This option allows you to look for hosts file entries matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `hosts file based IOCs`.

## [8] : Investigate scheduled task based IOCs
This option allows you to look for scheduled tasks matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `scheduled task based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-ScheduledTask
```

## [9] : Download discovered file based IOCs
This option allows you to collect/aggregate the files found during a file hunt. Within the output directory, each host with files to download will have its own folder, inside each hosts folder will be any/all files found on that host.

## [10] : Investigate service based IOCs
This option allows you to look for service names matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `service based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-Service
```

## [11] : Investigate process based IOCs
This option allows you to look for process names matching any of the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu) configured `process based IOCs`. 

**The framework is currently limited to utilizing the following cmdlet. Additional functionality will be added as development continues.**
```powershell
Get-Process
```