# Update-AwtrixFirmware

## SYNOPSIS
Installs an AWTRIX NG OTA firmware image.

## SYNTAX

```
Update-AwtrixFirmware [-Device] <Object> [-Path] <String> [-AllowFirmwareUpdate]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Uploads a local AWTRIX NG OTA image to the device update endpoint.
The
command requires an explicit firmware-update opt-in and high-impact
ShouldProcess confirmation.
It validates the local file and checks the
ESP image signature before the device validates the complete image,
chip type, PSRAM variant, image size, and OTA slot.

Use an OTA image such as firmware-awtrix-ng.bin.
Do not use a full USB
flash image such as usb-awtrix-ng-4mb.bin with this command.
A successful
upload causes the device to reboot.

## EXAMPLES

### EXAMPLE 1
```
Update-AwtrixFirmware -Device 'clock.local' -Path '.\firmware-awtrix-ng.bin' -AllowFirmwareUpdate -WhatIf
```

### EXAMPLE 2
```
Update-AwtrixFirmware -Device 'clock.local' -Path '.\firmware-awtrix-ng.bin' -AllowFirmwareUpdate
```

## PARAMETERS

### -AllowFirmwareUpdate
Explicitly permits the firmware update.
ShouldProcess confirmation still
applies unless it is suppressed with -Confirm:$false.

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

### -Path
Specifies the local AWTRIX NG OTA firmware .bin file.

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



