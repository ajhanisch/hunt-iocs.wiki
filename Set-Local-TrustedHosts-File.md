# Set local TrustedHosts file
This option allows you to modify the contents of the PowerShell WSMan:\localhost\Client\TrustedHosts file which is part of the Windows process to enable remote management of computers through WinRM (Windows Remote Management). You can pass a single entry at a time or a comma separated line of entries, if needed. The framework will only append values passed in, not completely overwrite the TrustedHosts file.

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_trustedhosts.PNG)

# View TrustedHosts File
You can view the contents of the TrustedHosts file at anytime using the following command.
```powershell
Get-Item WSMan:\localhost\Client\TrustedHosts
```

# Clear TrustedHost File
You can clear the contents of the TrustedHosts file at anytime using the following command.
```powershell
Clear-Item WSMan:\localhost\Client\TrustedHosts -Force
```