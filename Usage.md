### Parameters
All parameters can be specified either at the command-line or set in the Parameters section of script file itself if you prefer. Edit at your own risk. See examples below for use cases. Use Get-Help cmdlet for details about parameters and usage.
```
Get-Help Update-PlexMediaServer
```
Syntax
```
Update-PlexMediaServer [-UseServerToken] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-SlackNotify] [[-PlexPassword] <string>] -SlackChannel <string> -SlackToken <string> [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-ReportOnly] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-EmailNotify] [[-PlexPassword] <string>] -SmtpTo <string> -SmtpFrom <string> -SmtpUser <string> -SmtpPassword <string> -SmtpServer <string> [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-ReportOnly] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-AttachLog] [-IncludeLog] [-SmtpPort <int>] [-EnableSSL] [-EmailIsBodyHtml] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [[-Credential] <pscredential>] [[-PlexPassword] <string>] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [[-Credential] <pscredential>] [[-PlexPassword] <string>] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-ReportOnly] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [[-Credential] <pscredential>] [[-PlexPassword] <string>] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [[-Credential] <pscredential>] [[-PlexPassword] <string>] -Silent [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-ReportOnly] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-EmailNotify] [-AttachLog] [-IncludeLog] [-SmtpTo <string>] [-SmtpFrom <string>] [-SmtpUser <string>] [-SmtpPassword <string>] [-SmtpServer <string>] [-SmtpPort <int>] [-EnableSSL] [-EmailIsBodyHtml] [-SlackNotify] [-SlackChannel <string>] [-SlackToken <string>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [[-Credential] <pscredential>] [[-PlexPassword] <string>] -Passive [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-ReportOnly] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-EmailNotify] [-AttachLog] [-IncludeLog] [-SmtpTo <string>] [-SmtpFrom <string>] [-SmtpUser <string>] [-SmtpPassword <string>] [-SmtpServer <string>] [-SmtpPort <int>] [-EnableSSL] [-EmailIsBodyHtml] [-SlackNotify] [-SlackChannel <string>] [-SlackToken <string>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-PlexToken] <string> [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-Credential] <pscredential> [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-PlexLogin] <string> [[-PlexPassword] <string>] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-Plex2FA] [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Force] [-ReportOnly] [-NotifySuccess] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-EmailNotify] [-AttachLog] [-IncludeLog] [-SmtpTo <string>] [-SmtpFrom <string>] [-SmtpUser <string>] [-SmtpPassword <string>] [-SmtpServer <string>] [-SmtpPort <int>] [-EnableSSL] [-EmailIsBodyHtml] [-SlackNotify] [-SlackChannel <string>] [-SlackToken <string>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
Update-PlexMediaServer [-DisablePlexPass] [-PlexServerPort <int>] [-PlexServerHostName <string>] [-UserName <string>] [-LogFile <string>] [-Build {windows-x86 | windows-x86_64}] [-UpdateCleanup <int>] [-AttachLog] [-IncludeLog] [-WhatIf] [-Confirm] [<CommonParameters>]
```
### Examples
For local interactive default execution using Plex Server Online token (requires Plex Server is logged in and claimed) to authenticate to Plex.tv for updates (will honor Plex Server Update Channel Setting):
```
Update-PlexMediaServer
```
or remote execution type either:
```
Invoke-Command -ComputerName Server1 [-Credential] <pscredential> -ScriptBlock {Update-PlexMediaServer}
```
or if Plex Media Server is running in a user context other than the credentials of PowerShell use -Username parameter:
```
Invoke-Command -ComputerName Server1 [-Credential] <pscredential> -ScriptBlock {Update-PlexMediaServer -UserName <UserName>}
```
For local interactive execution with password prompt
```
Update-PlexMediaServer -PlexLogin '<PlexLogin/PlexID>'
```
Execute silently using Plex Authentication Token (Use Get-PlexToken to find your token):
```
Update-PlexMediaServer -PlexToken <Token> -Quiet
```
Execute passively using Plex Server Online Authentication Token (requires Plex Server is logged in and Clamied).
```
Update-PlexMediaServer -UseServerToken -Passive
```
or silently check for beta channel (PlexPass) updates using Plex.tv login and password:
```
Update-PlexMediaServer -PlexLogin <Email/ID> -PlexPassword <Password> -Quiet
```
to disable beta channel (PlexPass) updates and cleanup all Updates from the Updates folder except the latest 2:
```
Update-PlexMediaServer -DisablePlexPass -UpdateCleanup 2
```
force checking for build windows-x86_64 even if windows-x86 build is installed, i.g. upgrade to 64-bit
```
Update-PlexMediaServer -Build 'windows-x86_64'
```
check plex running on localhost and bypass public IP reverse DNS lookup
```
Update-PlexMediaServer -PlexServerHostname 'localhost'
```
To enable email notifications:
```
Update-PlexMediaServer -EmailNotify -SmtpTo Someone@gmail.com -SmtpFrom Someone@gmail.com -SmtpUser Username -SmtpPassword Password -SmtpServer smtp.server.com
```
or enable email notifications with custom SMTP port and SSL authentication:
```
Update-PlexMediaServer -EmailNotify -SmtpTo Someone@gmail.com -SmtpFrom Someone@gmail.com -SmtpUser Username -SmtpPassword Password -SmtpServer smtp.server.com -SmtpPort Port -EnableSSL
```
#Slack channel notification:
```
Update-PlexMediaPlayer -SlackNotify -SlackChannel '#ChannelName' -SlackToken <Slack OAuth Token>
```

### Exit Codes
Beyond the typical success and failure codes the following additional exit codes will output.

  * 0 Success
  * 1 on error (enable verbose output or check the log for more info)
  * 4 if download fails
  * 6 if update was deferred due to server having active sessions
  * 7 if update is available (requires -ReportOnly parameter)
  * 10 if new file was downloaded/installed (requires -NotifySuccess Paremeter)

### Q&A

* Q: How do you check the current PowerShell execution policy?
* A: Open PowerShell as an Administrator, and run the following command: Get-ExecutionPolicy -Scope CurrentUser
* Q: How do you set the current users PowerShell execution policy?
* A: Open PowerShell as an Administrator, and run the following command: Set-ExecutionPolicy -Scope CurrentUser Unrestricted
* Q: How do you install this module?
* A: Create a folder called Update-PlexMediaServer in the %ProgramFiles%\WindowsPowerShell\Modules directory, copy the module Update-PlexMediaServer.psm1 into the %ProgramFiles%\WindowsPowerShell\Modules\Update-PlexMediaServer directory, and then run `Immport-Module .\Update-PlexMediaServer`.
* Q: How do I uninstall this module?
* A: Run `Remove-Module Update-PlexMedaiServer` and then delete the folder and it's contents you created.
* Q: How do I get a Plex authentication token? (I don't trust your Get-PlexToken code)
* A: Follow Plex's Support Article [Finding an authentication token / X-Plex-Token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).
* Q: How often will you update the module?
* A: That is entirely up to you! Create some issues or fork and fix/add what you need.