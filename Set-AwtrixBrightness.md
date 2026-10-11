# Set-AwtrixBrightness

## SYNOPSIS
Sets or adjusts the AWTRIX NG display brightness.

## SYNTAX

### Level (Default)
```
Set-AwtrixBrightness -Device <Object> -Level <Int32> [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### Increase
```
Set-AwtrixBrightness -Device <Object> -Increase <Int32> [-PassThru] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Decrease
```
Set-AwtrixBrightness -Device <Object> -Decrease <Int32> [-PassThru] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Sets the display brightness to a percentage between 0 and 100, or
increases or decreases the current percentage.
Relative adjustments are
constrained to the supported range.
Percentage values are converted to
the firmware's native 0 through 255 brightness scale.

This command changes the manual brightness setting.
If automatic
brightness is enabled, the firmware can continue adjusting the
effective display brightness.

## EXAMPLES

### EXAMPLE 1
```
Set-AwtrixBrightness -Device 'clock.local' -Level 50
```

### EXAMPLE 2
```
Set-AwtrixBrightness -Device 'clock.local' -Increase 10
```

### EXAMPLE 3
```
Set-AwtrixBrightness -Device 'clock.local' -Decrease 5 -PassThru
```

## PARAMETERS

### -Decrease
Specifies how many percentage points to subtract from the current brightness.

```yaml
Type: Int32
Parameter Sets: Decrease
Aliases:

Required: True
Position: Named
Default value: 0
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
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Increase
Specifies how many percentage points to add to the current brightness.

```yaml
Type: Int32
Parameter Sets: Increase
Aliases:

Required: True
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Level
Specifies the absolute brightness percentage from 0 through 100.

```yaml
Type: Int32
Parameter Sets: Level
Aliases: Brightness, Percent

Required: True
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the settings object after the brightness change is verified.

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

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



