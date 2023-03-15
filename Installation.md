## Download

### Option 1: Download the module manually. 

Download and save the module file `Update-PlexMediaServer.psm1` to a folder of the same name in one of your PowerShell module directories. 
* `%ProgramFiles%\WindowsPowerShell\Modules\Update-PlexMediaServer`
* `%UserProfile%\Documents\WindowsPowerShell\Modules\Update-PlexMediaServer`

### Option 2: Use git
Execute the following commands from an elevated (run as Administrator) command prompt or PowerShell:
```
cd %ProgramFiles%\WindowsPowerShell\Modules\
git clone https://github.com/m1lkman/Update-PlexMediaServer.git
```
## Installation
### Import the module
Execute the following command from an elevated (run as Administrator) Powershell. (More Info [Install-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/install-module)):
```
Import-Module Update-PlexMediaServer
```

Note: This module is not signed, so you need to change the PowerShell execution policy to unrestricted.

## Updating

1. Download the updated module using the preferred Option above.
2. Execute the following commands from an elevated (run as Administrator) Powershell.:
```
Remove-Module Update-PlexMediaServer
Import-Module Update-PlexMediaServer
```

## Uninstalling
### Remove the module
Execute the following command from an elevated (run as Administrator) Powershell. (More Info [Install-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/install-module)):
```
Remove-Module Update-PlexMediaServer
```
### Delete the Module folder created above. 
