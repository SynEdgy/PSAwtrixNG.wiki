# Get-AwtrixScript

## SYNOPSIS
Gets the Berry source of an AWTRIX NG script app.

## SYNTAX

```
Get-AwtrixScript [-Device] <Object> [-Name] <String> [<CommonParameters>]
```

## DESCRIPTION
Downloads and returns the raw Berry source currently installed for the
named script application.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixScript -Device 'clock.local' -Name Stopwatch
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

### -Name
Specifies the script app name.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS



