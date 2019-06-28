# Setting Remote Hosts
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_hosts.PNG)

This option allows you to specify a simple line separated file containing IPv4 addresses of hosts you wish to investigate.

- This file can be created manually by the user or automatically by using the frameworks built in simple ping scanning capabilities with the `[1] Determine live hosts on network` option in the `[2] Hunt Menu` from the main menu.
- Not all machines will respond to ping, so if you know the IP address and it is not responding, simply add the IP to the *live_hosts.txt* file manually

### Example Input
Example input can be found [here](https://github.com/ajhanisch/hunt-iocs/blob/master/live_hosts.txt).