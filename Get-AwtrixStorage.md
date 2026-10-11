# Get-AwtrixStorage

## SYNOPSIS
Gets storage usage from an AWTRIX NG device.

## SYNTAX

```
Get-AwtrixStorage [-Device] <Object> [<CommonParameters>]
```

## DESCRIPTION
Gets the shared filesystem capacity used by icons, melodies, palettes,
MP3 files, and Berry scripts.
Returns total, used, and free space as
bytes and mebibytes, together with used and free percentages.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixStorage -Device 'clock.local'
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



