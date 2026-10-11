# Send-AwtrixNotification

## SYNOPSIS
Sends a one-time notification to an AWTRIX NG device.

## SYNTAX

```
Send-AwtrixNotification [-Device] <Object> [-Text] <Object> [[-Icon] <String>] [[-Color] <String>]
 [[-Duration] <Int32>] [-Hold] [-Wakeup] [[-Property] <AwtrixNotification>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Posts a notification payload to the AWTRIX NG notifications endpoint.
The command supports common text options and additional payload fields.

## EXAMPLES

### EXAMPLE 1
```
Send-AwtrixNotification -Device 'clock.local' -Text 'Build complete' -Color '#00FF00'
```

## PARAMETERS

### -Color
Specifies a six-digit hexadecimal text color such as #00FF00.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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

### -Duration
Specifies how many seconds the notification remains visible.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 5
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hold
Keeps the notification visible until it is dismissed.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icon
Specifies an AWTRIX icon identifier, local icon name, or base64 icon value.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Property
Specifies additional AWTRIX notification properties.
Hashtable keys are
matched case-insensitively and serialized with canonical firmware casing.

```yaml
Type: AwtrixNotification
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Text
Specifies the text displayed in the AWTRIX notification.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Wakeup
Temporarily wakes the matrix when the notification is displayed.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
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



