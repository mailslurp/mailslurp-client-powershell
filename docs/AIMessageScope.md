# AIMessageScope
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InboxIds** | **String[]** |  | 
**PhoneNumberIds** | **String[]** |  | 

## Examples

- Prepare the resource
```powershell
$AIMessageScope = Initialize-maislurp-client-powershellAIMessageScope  -InboxIds [&quot;7d2f6c1e-3b8a-4e5d-9f0a-1c4b6e8d2a37&quot;] `
 -PhoneNumberIds []
```

- Convert the resource to JSON
```powershell
$AIMessageScope | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

