# Setting Remote Hosts
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_hosts.PNG)

This option allows you to specify a file containing IPv4 addresses of hosts you wish to investigate.

- This file can be created manually by the user or automatically by using the frameworks built in simple ping scanning capabilities, more on this capability [here](https://github.com/ajhanisch/hunt-iocs/wiki/Hunt-Menu#1--determine-live-hosts-on-network).
- Not all machines will respond to ping, so if you know the IP address and it is not responding, simply add the IP to the *live_hosts.txt* file manually
- The *live_hosts.txt* file expected by the framework (created automatically or manually) is a simple line separated file containing the IP addresses you wish to investigate
- Example of expected input [here](https://github.com/ajhanisch/hunt-iocs/blob/master/live_hosts.txt).