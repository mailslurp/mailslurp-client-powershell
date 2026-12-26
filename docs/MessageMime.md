# MessageMime
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Parts** | [**MessageMimePart[]**](MessageMimePart) |  | 
**Envelope** | [**MessageEnvelope**](MessageEnvelope) |  | [optional] 
**VisibleRecipients** | **String[]** | Addresses in the original To and Cc headers | 

## Examples

- Prepare the resource
```powershell
$MessageMime = Initialize-maislurp-client-powershellMessageMime  -Parts null `
 -Envelope null `
 -VisibleRecipients null
```

- Convert the resource to JSON
```powershell
$MessageMime | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

