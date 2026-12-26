# TrackedEmailRecipientOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Email** | **String** |  | 
**ExternalId** | **String** | Your own identifier, for example a CRM contact id | [optional] 
**Metadata** | **System.Collections.Hashtable** | Recipient metadata returned on every event | [optional] 

## Examples

- Prepare the resource
```powershell
$TrackedEmailRecipientOptions = Initialize-maislurp-client-powershellTrackedEmailRecipientOptions  -Email sam@example.com `
 -ExternalId crm-123 `
 -Metadata null
```

- Convert the resource to JSON
```powershell
$TrackedEmailRecipientOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

