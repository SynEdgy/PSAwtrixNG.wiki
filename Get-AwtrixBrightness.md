# Get-AwtrixBrightness

## SYNOPSIS
Gets the AWTRIX NG display brightness.

## SYNTAX

```
Get-AwtrixBrightness [-Device] <Object> [<CommonParameters>]
```

## DESCRIPTION
Reads the current brightness setting and returns both a normalized
percentage and the firmware's native 0 through 255 value.
The result
also indicates whether automatic brightness is enabled.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixBrightness -Device 'clock.local'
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



