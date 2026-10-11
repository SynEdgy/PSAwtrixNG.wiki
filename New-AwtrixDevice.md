# New-AwtrixDevice

## SYNOPSIS
Creates a reusable AWTRIX NG device connection object.

## SYNTAX

```
New-AwtrixDevice [-HostName] <String> [[-Name] <String>] [[-Credential] <PSCredential>] [[-TimeoutSec] <Int32>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates a typed connection object containing the AWTRIX host URI, optional
basic-authentication credential, friendly name, and HTTP timeout.

## EXAMPLES

### EXAMPLE 1
```
$clock = New-AwtrixDevice -HostName 'clock.local' -Name 'DeskClock'
```

## PARAMETERS

### -Credential
Specifies the basic-authentication credential configured in the AWTRIX web interface.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HostName
Specifies the AWTRIX host name, IP address, or absolute HTTP or HTTPS URI.

```yaml
Type: String
Parameter Sets: (All)
Aliases: Host, IpAddress, Uri

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Name
Specifies a friendly name used to identify the connection object.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TimeoutSec
Specifies the maximum number of seconds allowed for each HTTP API request.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 10
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



