# EmailDraftProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarFrom** | **String** |  | [optional] 
**Recipients** | [**EmailRecipients**](EmailRecipients) |  | [optional] 
**Attachments** | **String[]** |  | [optional] 
**Subject** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**UserId** | **String** |  | 
**InboxId** | **String** |  | 
**To** | **String[]** |  | [optional] 
**TextExcerpt** | **String** |  | [optional] 
**BodyExcerpt** | **String** |  | [optional] 
**Cc** | **String[]** |  | [optional] 
**Bcc** | **String[]** |  | [optional] 
**UpdatedAt** | **System.DateTime** |  | 
**VarSender** | [**ModelSender**](ModelSender) |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$EmailDraftProjection = Initialize-maislurp-client-powershellEmailDraftProjection  -VarFrom null `
 -Recipients null `
 -Attachments null `
 -Subject null `
 -CreatedAt null `
 -UserId null `
 -InboxId null `
 -To null `
 -TextExcerpt null `
 -BodyExcerpt null `
 -Cc null `
 -Bcc null `
 -UpdatedAt null `
 -VarSender null `
 -Id null
```

- Convert the resource to JSON
```powershell
$EmailDraftProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

