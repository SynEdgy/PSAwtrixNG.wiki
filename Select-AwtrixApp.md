# Select-AwtrixApp

## SYNOPSIS
Switches the application displayed by an AWTRIX NG device.

## SYNTAX

### Name (Default)
```
Select-AwtrixApp -Device <Object> -Name <String> [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Next
```
Select-AwtrixApp -Device <Object> [-Next] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Previous
```
Select-AwtrixApp -Device <Object> [-Previous] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Switches directly to a named built-in, pushed, or script application, or moves to
the next or previous application in the device loop.

## EXAMPLES

### EXAMPLE 1
```
Select-AwtrixApp -Device 'clock.local' -Name Time
```

### EXAMPLE 2
```
Select-AwtrixApp -Device 'clock.local' -Next
```

## PARAMETERS

### -Device
Specifies a host name, IP address, URI, or object returned by New-AwtrixDevice.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Name
Specifies the built-in, pushed, script, or module application name to display.

```yaml
Type: String
Parameter Sets: Name
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Next
Switches to the next application in the device loop.

```yaml
Type: SwitchParameter
Parameter Sets: Next
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Previous
Switches to the previous application in the device loop.

```yaml
Type: SwitchParameter
Parameter Sets: Previous
Aliases:

Required: True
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



