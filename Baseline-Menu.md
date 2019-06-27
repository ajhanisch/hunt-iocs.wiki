# Baseline 101
Once you have gone through the [setup menu](https://github.com/ajhanisch/hunt-iocs/wiki/Setup-Menu), you are ready to begin establishing baselines for your remote hosts. The `[3] : Baseline Menu` option from the main menu will bring you to the baseline menu.

### Baseline Menu
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/menu_baseline.PNG)

## [1] : Baseline remote hosts
This option allows you to establish a baseline on each of the configured remote hosts. The information gathered from each host is placed within each hosts directory within the configured output directory.

**The framework is currently limited to gathering the following information on each remote host. Additional functionality will be added as development continues.**
- Services
- Processes
- Network connections
- Local users
- Local administrators
- Local groups
- Drives
- Shares
- Network adapters
- Scheduled tasks
- Dns resolutions
- Registry run keys
- MD5 hashes of all files on all drives

### Baseline In Progress
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/baseline_in_progress.PNG)

### Baseline Results
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/baseline_results.PNG)

### Baseline Output
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/baseline_output.PNG)