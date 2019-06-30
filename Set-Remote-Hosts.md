This option allows you to specify a simple line separated file containing IPv4 addresses of hosts you wish to investigate.
- This file can be created manually by the user or automatically by using the frameworks built in simple ping scanning capabilities with the [Determine Live Hosts](https://github.com/ajhanisch/hunt-iocs/wiki/Determine-Live-Hosts) option in the [Hunt Menu](https://github.com/ajhanisch/hunt-iocs/wiki/Hunt-Menu) from the main menu.
- Not all machines will respond to ping, so if you know the IP address and it is not responding, simply add the IP to the *live_hosts.txt* file manually

### Example File Setting
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_hosts_by_file.PNG)

### Example List Setting
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_hosts_by_list.PNG)

### Example Input
Example input can be found [here](https://github.com/ajhanisch/hunt-iocs/blob/master/live_hosts.txt).