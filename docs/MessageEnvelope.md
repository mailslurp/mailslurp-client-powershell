# MessageEnvelope
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MailFrom** | **String** |  | 
**RcptTo** | **String[]** |  | 

## Examples

- Prepare the resource
```powershell
$MessageEnvelope = Initialize-maislurp-client-powershellMessageEnvelope  -MailFrom null `
 -RcptTo null
```

- Convert the resource to JSON
```powershell
$MessageEnvelope | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

