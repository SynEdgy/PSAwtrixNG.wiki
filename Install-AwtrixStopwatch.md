# Install-AwtrixStopwatch

## SYNOPSIS
Installs an on-device stopwatch app on AWTRIX NG.

## SYNTAX

```
Install-AwtrixStopwatch [-Device] <Object> [[-Name] <String>] [[-ResetTopic] <String>]
 [[-ControlTopic] <String>] [[-StateTopic] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Installs a Berry app that runs entirely on the device.
Press the select
button to start or pause it.
Press select three times, with each press
between 350 and 1200 milliseconds apart, to reset it without MQTT.
The display includes hundredths of a second in m:ss.hh format.
When MQTT is configured, ControlTopic accepts start, pause, toggle,
reset, and restart commands.
Publishing any payload to ResetTopic also
resets the stopwatch.

## EXAMPLES

### EXAMPLE 1
```
Install-AwtrixStopwatch -Device 'clock.local'
```

## PARAMETERS

### -ControlTopic
Specifies the MQTT topic that accepts start, pause, toggle, reset, and
restart commands.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: Awtrix/stopwatch/control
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

### -Name
Specifies the installed script app name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Stopwatch
Accept pipeline input: False
Accept wildcard characters: False
```

### -ResetTopic
Specifies the MQTT topic that resets the stopwatch.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Awtrix/stopwatch/reset
Accept pipeline input: False
Accept wildcard characters: False
```

### -StateTopic
Specifies the MQTT topic used to publish running, paused, and reset events.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: Awtrix/stopwatch/state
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



