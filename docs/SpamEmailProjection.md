# SpamEmailProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarFrom** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**UserId** | **String** |  | 
**InboxId** | **String** |  | 
**To** | **String** |  | 
**SubjectSnippet** | **String** |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$SpamEmailProjection = Initialize-maislurp-client-powershellSpamEmailProjection  -VarFrom null `
 -CreatedAt null `
 -UserId null `
 -InboxId null `
 -To null `
 -SubjectSnippet null `
 -Id null
```

- Convert the resource to JSON
```powershell
$SpamEmailProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

