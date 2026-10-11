# Receive-AwtrixMqttMessage

## SYNOPSIS
Receives messages captured by an in-process AWTRIX MQTT broker.

## SYNTAX

```
Receive-AwtrixMqttMessage [[-BrokerName] <String>] [[-TimeoutSec] <Int32>] [-ParseJson]
 [<CommonParameters>]
```

## DESCRIPTION
Drains MQTT messages published by AWTRIX devices or other clients since the
previous receive call.
An optional timeout waits for the first message.

## EXAMPLES

### EXAMPLE 1
```
Receive-AwtrixMqttMessage -BrokerName LocalAwtrix -TimeoutSec 5 -ParseJson
```

## PARAMETERS

### -BrokerName
Specifies the name supplied to Start-AwtrixMqttBroker.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Default
Accept pipeline input: False
Accept wildcard characters: False
```

### -ParseJson
Adds a Data property containing parsed JSON when the payload is valid JSON.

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

### -TimeoutSec
Specifies how long to wait for the first available message before returning.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Object
### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



