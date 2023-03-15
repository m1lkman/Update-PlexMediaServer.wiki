## Syntax
```powershell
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
## Examples
For local interactive default execution using Plex Server Online token (requires Plex Server is logged in and claimed) to authenticate to Plex.tv for updates (will honor Plex Server Update Channel Setting):
```powershell
Update-PlexMediaServer
```
or remote execution type either:
```powershell
Invoke-Command -ComputerName Server1 [-Credential] <pscredential> -ScriptBlock {Update-PlexMediaServer}
```
or if Plex Media Server is running in a user context other than the credentials of PowerShell use -Username parameter:
```powershell
Invoke-Command -ComputerName Server1 [-Credential] <pscredential> -ScriptBlock {Update-PlexMediaServer -UserName <UserName>}
```
For local interactive execution with password prompt
```powershell
Update-PlexMediaServer -PlexLogin '<PlexLogin/PlexID>'
```
Execute silently using Plex Authentication Token (Use Get-PlexToken to find your token):
```powershell
Update-PlexMediaServer -PlexToken <Token> -Quiet
```
Execute passively using Plex Server Online Authentication Token (requires Plex Server is logged in and Clamied).
```powershell
Update-PlexMediaServer -UseServerToken -Passive
```
or silently check for beta channel (PlexPass) updates using Plex.tv login and password:
```powershell
Update-PlexMediaServer -PlexLogin <Email/ID> -PlexPassword <Password> -Quiet
```
to disable beta channel (PlexPass) updates and cleanup all Updates from the Updates folder except the latest 2:
```powershell
Update-PlexMediaServer -DisablePlexPass -UpdateCleanup 2
```
force checking for build windows-x86_64 even if windows-x86 build is installed, i.g. upgrade to 64-bit
```powershell
Update-PlexMediaServer -Build 'windows-x86_64'
```
check plex running on localhost and bypass public IP reverse DNS lookup
```powershell
Update-PlexMediaServer -PlexServerHostname 'localhost'
```
To enable email notifications:
```powershell
Update-PlexMediaServer -EmailNotify -SmtpTo Someone@gmail.com -SmtpFrom Someone@gmail.com -SmtpUser Username -SmtpPassword Password -SmtpServer smtp.server.com
```
or enable email notifications with custom SMTP port and SSL authentication:
```powershell
Update-PlexMediaServer -EmailNotify -SmtpTo Someone@gmail.com -SmtpFrom Someone@gmail.com -SmtpUser Username -SmtpPassword Password -SmtpServer smtp.server.com -SmtpPort Port -EnableSSL
```
#Slack channel notification:
```powershell
Update-PlexMediaPlayer -SlackNotify -SlackChannel '#ChannelName' -SlackToken <Slack OAuth Token>
```

## Parameters
All parameters can be specified either at the command-line or set in the Parameters section of script file itself if you prefer. Edit at your own risk. See examples below for use cases. Use Get-Help cmdlet for details about parameters and usage.

### -AttachLog
```yaml
Type: Switch
Parameter Sets: 2FA, Silent, Passive, LogFile, EmailNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Build <string>
Forces Plex Media Server Build Architecture. If omitted, Build Architecture is that of the currently installed Plex Media Server Build.
```yaml
Type: String
Parameter Sets: (All)
Accepted Values: windows-x86, windows-x86_64

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
```yaml
Type: Switch
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential <pscredential>
```yaml
Type: Switch
Parameter Sets: SlackNotify, EmailNotify, NotifySuccess, ReportOnly, Force, Silent, Passive, CredAuth

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DisablePlexPass
Disables PlexPass(Beta) Updates
```yaml
Type: Switch
Parameter Sets: (All)

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EmailIsBodyHtml
```yaml
Type: Switch
Parameter Sets: 2FA, Silent, Passive, EmailNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EmailNotify
```yaml
Type: Switch
Parameter Sets: 2FA, Silent, Passive, EmailNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EnableSSL
```yaml
Type: Switch
Parameter Sets: 2FA, Silent, Passive, EmailNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
```yaml
Type: Switch
Parameter Sets: SlackNotify, EmailNotify, 2FA, Silent, Passive, TextAuth, CredAuth, TokenAuth, ServerAuth, Force

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeLog
```yaml
Type: Switch
Parameter Sets: 2FA, Silent, Passive, LogFile, EmailNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LogFile <string>
Enter Log File path, default is PSScriptRoot\Update-PlexMediaServer.log
```yaml
Type: String
Parameter Sets: (All)

Required: False
Position: Named
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -NotifySuccess
```yaml
Type: Switch
Parameter Sets: SlackNotify, EmailNotify, 2FA, Silent, Passive, TextAuth, CredAuth, TokenAuth, ServerAuth, NotifySuccess

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Passive
Displays minimal UI with no prompts
```yaml
Type: Switch
Parameter Sets: Passive

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Plex2FA
Enables Plex Two-Factor auth code support
```yaml
Type: Switch
Parameter Sets: 2FA

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PlexLogin <string>
Enter Plex.tv Email or ID
```yaml
Type: String
Parameter Sets: TextAuth
Accepted Aliases: PlexID

Required: True
Position: 0
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -PlexPassword <string>
```yaml
Type: String
Parameter Sets: SlackNotify, EmailNotify, NotifySuccess, ReportOnly, Force, Silent, Passive, TextAuth

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PlexServerHostName <string>
Plex Media Server Hostname for Plex Web Checks. Bypasses detecting hostname using public IP reverse dns lookup.
```yaml
Type: String
Parameter Sets: (All)

Required: True
Position: Named
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -PlexServerPort <int>
Enter non-standard Plex Media Server Port, default is 32400
```yaml
Type: Integer
Parameter Sets: (All)

Required: False
Position: Named
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -PlexToken <string>
```yaml
Type: String
Parameter Sets: SlackNotify, EmailNotify, NotifySuccess, ReportOnly, Force, Silent, Passive, TokenAuth

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ReportOnly
```yaml
Type: Switch
Parameter Sets: SlackNotify, EmailNotify, 2FA, Silent, Passive, ReportOnly

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Silent
Display no UI and no prompts
```yaml
Type: Switch
Parameter Sets: Silent

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SlackChannel <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SlackNotify
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SlackToken <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpFrom <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpPassword <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpPort <int>
```yaml
Type: Integer
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpServer <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpTo <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SmtpUser <string>
```yaml
Type: String
Parameter Sets: 2FA, Silent, Passive, SlackNotify

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UpdateCleanup <int>
Enables cleanup of old updates. Set number of Updates to keep in Updates folder.
```yaml
Type: Inteeger
Parameter Sets: (All)

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False

```

### -UseServerToken
```yaml
Type: Switch
Parameter Sets: SlackNotify, EmailNotify, NotifySuccess, ReportOnly, Force, Silent, Passive, ServerAuth

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserName <string>
Specify Windows Username when script is executing in a user context other than Plex Media Server/Plex Media Server Service Wrapper
```yaml
Type: String
Parameter Sets: (All)

Required: False
Position: Named
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -WhatIf
```yaml
Type: Switch
Parameter Sets: (All)
Accepted Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False

```

## Exit Codes
Beyond the typical success and failure codes the following additional exit codes will output.

  * 0 Success
  * 1 on error (enable verbose output or check the log for more info)
  * 4 if download fails
  * 6 if update was deferred due to server having active sessions
  * 7 if update is available (requires -ReportOnly parameter)
  * 10 if new file was downloaded/installed (requires -NotifySuccess Paremeter)

## Q&A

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