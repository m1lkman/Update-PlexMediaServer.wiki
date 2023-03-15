### Generate New Plex Authentication Token with the Get-PlexToken cmdlet.
Generate a Plex Authentication token so you don't have to save your credentials in your scripts or scheduled tasks. This cmdlet will prompt for credentials when running interactively.

## Syntax
```powershell
Get-PlexToken [[-PlexLogin] <string>] [[-PlexPassword] <string>] [-Plex2FA] [-PassThru] [<CommonParameters>]
    
Get-PlexToken [[-Credential] <pscredential>] [-Plex2FA] [-PassThru] [<CommonParameters>]
```
## Examples
Generate Plex Token with Plex.tv Email or ID and password
```powershell
Get-PlexToken -PlexLogin <Email/ID> -PlexPassword <Password>
```
Generate Plex Token with Plex.tv Email or ID, password, and prompt for Plex Two-Factor auth code (if 2FA is enabled for your Plex.tv account)
```powershell
Get-PlexToken -PlexLogin <Email/ID> -PlexPassword <Password> -Plex2FA
```

## Parameters
All parameters can be specified either at the command-line or set in the Parameters section of script file itself if you prefer. Edit at your own risk. See examples below for use cases. Use Get-Help cmdlet for details about parameters and usage.

### -Credential
```yaml
Type: PSCrendtial
Parameter Sets: PSCredential

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```
### -PassThru
```yaml
Type: Switch
Parameter Sets: (All)

Required: False
Position: None
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Plex2FA
```yaml
Type: Switch
Parameter Sets: (All)

Required: False
Position: None
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PlexLogin
```yaml
Type: Sting
Parameter Sets: Credential

Required: False
Position: 0
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```

### -PlexPassword
```yaml
Type: Sting
Parameter Sets: Credential

Required: False
Position: 0
Default value: None
Accept pipeline input: true (ByPropertyName)
Accept wildcard characters: False
```