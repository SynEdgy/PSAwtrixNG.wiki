# Get-AwtrixApp

## SYNOPSIS
Gets applications registered on an AWTRIX NG device.

## SYNTAX

```
Get-AwtrixApp [-Device] <Object> [[-Name] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns built-in, pushed, script, and module applications, including
whether each app is enabled, present, and included in the rotation.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixApp -Device 'clock.local'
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
Filters the returned applications by exact name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Object[]
## NOTES

## RELATED LINKS



