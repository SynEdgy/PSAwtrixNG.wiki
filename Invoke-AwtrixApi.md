# Invoke-AwtrixApi

## SYNOPSIS
Invokes an AWTRIX NG HTTP API endpoint.

## SYNTAX

```
Invoke-AwtrixApi [-Device] <Object> [-Path] <String> [[-Method] <String>] [[-Body] <Object>]
 [[-ContentType] <String>] [-RawBody] [[-Query] <IDictionary>] [-AllowDangerousOperation]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Provides direct access to documented AWTRIX NG HTTP API endpoints while
handling device objects, JSON serialization, query strings, authentication,
timeouts, and ShouldProcess for requests that can change device state.

## EXAMPLES

### EXAMPLE 1
```
Invoke-AwtrixApi -Device 'clock.local' -Path 'api/v1/device'
```

## PARAMETERS

### -AllowDangerousOperation
Explicitly permits endpoints that can reboot, reset, erase, update, or put
the device into deep sleep.
ShouldProcess confirmation still applies.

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

### -Body
Specifies the request body.
Non-string values are serialized to JSON.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ContentType
Specifies the request media type.
JSON is used by default.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: Application/json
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

### -Method
Specifies the HTTP method used for the AWTRIX API request.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Get
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
Specifies the API-relative path, such as api/v1/device.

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

### -Query
Specifies query-string keys and values appended to the request URI.

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RawBody
Sends Body without JSON serialization, for example when uploading Berry source.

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



