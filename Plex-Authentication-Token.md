### Generate New Plex Authentication Token (Get-PlexToken)
Generate a Plex Authentication token so you don't have to save your credentials in your scripts or scheduled tasks. This cmdlet will prompt for credentials when running interactively.

Syntax
```
Get-PlexToken [[-PlexLogin] <string>] [[-PlexPassword] <string>] [-Plex2FA] [-PassThru] [<CommonParameters>]
    
Get-PlexToken [[-Credential] <pscredential>] [-Plex2FA] [-PassThru] [<CommonParameters>]
```

Generate Plex Token with Plex.tv Email or ID and password
```
Get-PlexToken -PlexLogin <Email/ID> -PlexPassword <Password>
```
Generate Plex Token with Plex.tv Email or ID, password, and prompt for Plex Two-Factor auth code (if 2FA is enabled for your Plex.tv account)
```
Get-PlexToken -PlexLogin <Email/ID> -PlexPassword <Password> -Plex2FA
```
Get-PlexToken Syntax
```
Get-PlexToken [[-PlexLogin] <string>] [[-PlexPassword] <string>] [-Plex2FA] [-PassThru] [-Credential <pscredential>] [<CommonParameters>]
```