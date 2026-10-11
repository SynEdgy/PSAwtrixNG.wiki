# Get-AwtrixCapability

## SYNOPSIS
Gets capabilities reported by an AWTRIX NG device.

## SYNTAX

```
Get-AwtrixCapability [-Device] <Object> [<CommonParameters>]
```

## DESCRIPTION
Returns supported effects, transitions, overlays, palettes, audio
hardware, and GPIO capability metadata.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixCapability -Device 'clock.local'
```

## PARAMETERS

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



