# Set-AwtrixIcon

## SYNOPSIS
Uploads a GIF or JPEG icon to an AWTRIX NG device.

## SYNTAX

```
Set-AwtrixIcon [-Device] <Object> [-Path] <String> [[-Name] <String>] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Uploads a GIF or JPEG file to the AWTRIX NG ICONS directory using a
PowerShell 5.1-compatible multipart request.
Before uploading, the
command compares the file size with available device storage.
It emits
a warning and does not upload when the file cannot fit.

## EXAMPLES

### EXAMPLE 1
```
Set-AwtrixIcon -Device 'clock.local' -Path '.\logo.gif'
```

### EXAMPLE 2
```
Set-AwtrixIcon -Device 'clock.local' -Path '.\build.gif' -Name 'status.gif'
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
Specifies the destination file name.
When omitted, the local file name
is used.
A name without an extension inherits the source extension.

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

### -Path
Specifies the local GIF or JPEG file to upload.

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

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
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



