# Get-AwtrixMqttBroker

## SYNOPSIS
Gets in-process AWTRIX MQTT broker instances.

## SYNTAX

```
Get-AwtrixMqttBroker [[-Name] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns MQTTnet broker instances started by Start-AwtrixMqttBroker in the
current PowerShell process.

## EXAMPLES

### EXAMPLE 1
```
Get-AwtrixMqttBroker -Name LocalAwtrix
```

## PARAMETERS

### -Name
Specifies the broker name to return.
All brokers are returned when omitted.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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



