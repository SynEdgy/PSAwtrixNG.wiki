# Get-AwtrixScriptConfiguration

## SYNOPSIS
Gets stored configuration for an AWTRIX NG script app.

## SYNTAX

```
Get-AwtrixScriptConfiguration [-Device] <Object> [-Name] <String> 
 [<CommonParameters>]
```

## DESCRIPTION
Returns configuration values declared by and stored for the named Berry
script application.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixScriptConfiguration -Device 'clock.local' -Name Weather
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

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



