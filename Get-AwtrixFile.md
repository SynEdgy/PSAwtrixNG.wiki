# Get-AwtrixFile

## SYNOPSIS
Lists files stored on an AWTRIX NG device.

## SYNTAX

```
Get-AwtrixFile [-Device] <Object> [[-Directory] <String[]>] [[-Name] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Lists files in one or more AWTRIX NG asset directories and returns file
metadata together with the device storage usage.
This is the AWTRIX
equivalent of using Get-ChildItem for supported device asset folders.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixFile -Device 'clock.local' -Directory ICONS
```

### EXAMPLE 2
```
Get-AwtrixFile -Device 'clock.local' -Directory ICONS -Name logo.gif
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

### -Directory
Specifies one or more asset directories.
All supported directories are
listed by default.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: @('ICONS', 'MELODIES', 'PALETTES', 'MP3')
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
Specifies an exact, case-sensitive file name to return.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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



