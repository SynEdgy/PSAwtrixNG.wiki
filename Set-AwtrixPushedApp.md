# Set-AwtrixPushedApp

## SYNOPSIS
Creates or updates an AWTRIX NG pushed app.

## SYNTAX

```
Set-AwtrixPushedApp [-Device] <Object> [-Name] <String> [-App] <AwtrixApp> 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Creates or updates a RAM-only pushed app.
Existing apps with the same
name are updated immediately and pushed apps are lost after reboot.

## EXAMPLES

### EXAMPLE 1
```
$card = @{
    text      = 'Build passed'
    textColor = '#00FF00'
    icon      = 'heartbeat-green-compact'
}
```

Set-AwtrixPushedApp -Device 'clock.local' -Name build -App $card

## PARAMETERS

### -App
Specifies the pushed app payload.
Hashtable keys are matched
case-insensitively and serialized with the firmware's canonical casing.

```yaml
Type: AwtrixApp
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Device
Specifies a host name, IP address, URI, or object returned by New-AwtrixDevice.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Name
Specifies a pushed app name containing letters, numbers, underscores,
or hyphens.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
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

### System.Object
## NOTES

## RELATED LINKS



