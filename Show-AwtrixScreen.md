# Show-AwtrixScreen

## SYNOPSIS
Displays an AWTRIX NG screen frame in the terminal.

## SYNTAX

### Device (Default)
```
Show-AwtrixScreen -Device <Object> [-RenderingMode <AwtrixTerminalRenderingMode>] [-PassThru]
 [<CommonParameters>]
```

### Frame
```
Show-AwtrixScreen -Frame <Object> [-RenderingMode <AwtrixTerminalRenderingMode>] [-PassThru]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieves or accepts an AWTRIX screen frame and renders its matrix using
two terminal cells per pixel.

## EXAMPLES

### EXAMPLE 1
```
Show-AwtrixScreen -Device 'clock.local'
```

### EXAMPLE 2
```
Get-AwtrixScreen -Device 'clock.local' -AsFrame | Show-AwtrixScreen
```

## PARAMETERS

### -Device
Specifies a host name, IP address, URI, or object returned by New-AwtrixDevice.

```yaml
Type: Object
Parameter Sets: Device
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Frame
Specifies a frame returned by Get-AwtrixScreen with the AsFrame switch.

```yaml
Type: Object
Parameter Sets: Frame
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -PassThru
Returns the structured frame after rendering it.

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

### -RenderingMode
Specifies automatic, ANSI true-color, or ConsoleColor rendering.

```yaml
Type: AwtrixTerminalRenderingMode
Parameter Sets: (All)
Aliases:
Accepted values: Auto, Ansi, ConsoleColor

Required: False
Position: Named
Default value: Auto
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



