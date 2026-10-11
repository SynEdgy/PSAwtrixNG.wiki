# Publish-AwtrixMqttMessage

## SYNOPSIS
Publishes a message to an MQTT broker used by AWTRIX NG.

## SYNTAX

```
Publish-AwtrixMqttMessage [-BrokerHost] <String> [[-Port] <Int32>] [-Topic] <String> [-Payload] <Object>
 [[-Credential] <PSCredential>] [-Retain] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Creates a short-lived MQTTnet client, publishes a string or JSON payload,
disconnects cleanly, and returns the MQTT publish result.

## EXAMPLES

### EXAMPLE 1
```
Publish-AwtrixMqttMessage -BrokerHost localhost -Topic 'awtrix_123/custom/build' -Payload @{ text = 'Ready' }
```

## PARAMETERS

### -BrokerHost
Specifies the host name or IP address of the MQTT broker.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
Specifies the optional MQTT user name and password.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Payload
Specifies a string payload or an object that will be serialized to JSON.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Port
Specifies the TCP port exposed by the MQTT broker.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 1883
Accept pipeline input: False
Accept wildcard characters: False
```

### -Retain
Requests that the MQTT broker retain the published message.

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

### -Topic
Specifies the MQTT topic, including the AWTRIX device prefix.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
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

### System.Object
## NOTES

## RELATED LINKS



