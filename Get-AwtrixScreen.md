# Get-AwtrixScreen

## SYNOPSIS
Gets the current AWTRIX NG matrix pixel data.

## SYNTAX

```
Get-AwtrixScreen [-Device] <Object> [-AsFrame] [<CommonParameters>]
```

## DESCRIPTION
Reads the AWTRIX display screen endpoint and returns its width, height,
and packed RGB24 pixel values.
Use AsFrame to expand the values into
structured pixels with coordinates and color channels.

## EXAMPLES

### EXAMPLE 1
```
$screen = Get-AwtrixScreen -Device 'clock.local'
```

### EXAMPLE 2
```
$frame = Get-AwtrixScreen -Device 'clock.local' -AsFrame
```

## PARAMETERS

### -AsFrame
Returns a structured frame with coordinates and RGB channels for each pixel.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



