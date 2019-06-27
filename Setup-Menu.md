# Setup 101
The first thing you need to do is setup your hunt. The `[1] : Setup your IOCs hunt` option will bring you to the configuration management menu. This menu is used to provide Hunt-Iocs with any/all of the various input it needs. 

### Setup Menu
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/menu_setup.PNG)

There are four (4) settings that are required no matter what type of investigation you are trying to perform. You guessed it, the first four available settings.

## [1] : Set local TrustedHosts file
This option allows you to modify the contents of the PowerShell WSMan:\localhost\Client\TrustedHosts file which is part of the Windows process to enable remote management of computers through WinRM (Windows Remote Management). You can pass a single entry at a time or a comma separated line of entries, if needed. The framework will only append values passed in, not completely overwrite the TrustedHosts file.

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_trustedhosts.PNG)

You can view the contents of the TrustedHosts file at anytime using the following command.
```powershell
Get-Item WSMan:\localhost\Client\TrustedHosts
```

You can clear the contents of the TrustedHosts file at anytime using the following command.
```powershell
Clear-Item WSMan:\localhost\Client\TrustedHosts -Force
```

## [2] : Set local results output directory
This option allows you to specify a directory for all investigation results to be placed. If the directory passed in does not exist, the framework will create it for you.

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_output.PNG)

## [3] : Set remote credentials
This option allows you to specify a set of credentials (currently a username and password) able to access the remote hosts. 

**Ensure the credentials you set have administrative access to the remote machines.**

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_credentials.PNG)

## [4] : Set remote hosts
This option allows you to specify a file containing IPv4 addresses of hosts you wish to investigate. This file can be created manually by the user or automatically by using the frameworks built in simple ping scanning capabilities, more on this capability [here](https://github.com/ajhanisch/hunt-iocs/wiki/Hunt-Menu#1--determine-live-hosts-on-network).

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_remote_hosts.PNG)

## Other Setup Options
All other options within this menu take the same file based input. However, the contents of the file will vary based on what option you are setting and investigation you are trying to perform. Examples of each type of input can be found [here](https://github.com/ajhanisch/hunt-iocs/tree/master/iocs).