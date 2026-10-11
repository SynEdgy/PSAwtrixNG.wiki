# Get-AwtrixIcon

## SYNOPSIS
Gets icons stored on an AWTRIX NG device.

## SYNTAX

```
Get-AwtrixIcon [-Device] <Object> [[-Name] <String>] [<CommonParameters>]
```

## DESCRIPTION
Gets GIF and JPEG icon metadata from the AWTRIX NG ICONS directory.
The
returned Id is the case-sensitive file name without its extension and
is the value used by notification, pushed-app, and Berry icon fields.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixIcon -Device 'clock.local'
```

### EXAMPLE 2
```
Get-AwtrixIcon -Device 'clock.local' -Name 'logo.gif'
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
Specifies an exact, case-sensitive icon file name, including .gif or .jpg.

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

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



