# EmailProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarFrom** | **String** |  | 
**ThreadId** | **String** |  | [optional] 
**Recipients** | [**EmailRecipients**](EmailRecipients) |  | [optional] 
**Attachments** | **String[]** |  | [optional] 
**Read** | **Boolean** |  | 
**Subject** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**InboxId** | **String** |  | 
**To** | **String[]** |  | 
**Favourite** | **Boolean** |  | [optional] 
**DomainId** | **String** |  | [optional] 
**TextExcerpt** | **String** |  | [optional] 
**BodyExcerpt** | **String** |  | [optional] 
**Cc** | **String[]** |  | [optional] 
**Bcc** | **String[]** |  | [optional] 
**MessageId** | **String** |  | [optional] 
**InReplyTo** | **String** |  | [optional] 
**SizeBytes** | **Int64** |  | [optional] 
**VarSender** | [**ModelSender**](ModelSender) |  | [optional] 
**BodyPartContentTypes** | **String[]** |  | [optional] 
**BodyMD5Hash** | **String** |  | [optional] 
**PlusAddress** | **String** |  | [optional] 
**ImapUid** | **Int64** |  | [optional] 
**TeamAccess** | **Boolean** |  | 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$EmailProjection = Initialize-maislurp-client-powershellEmailProjection  -VarFrom null `
 -ThreadId null `
 -Recipients null `
 -Attachments null `
 -Read null `
 -Subject null `
 -CreatedAt null `
 -InboxId null `
 -To null `
 -Favourite null `
 -DomainId null `
 -TextExcerpt null `
 -BodyExcerpt null `
 -Cc null `
 -Bcc null `
 -MessageId null `
 -InReplyTo null `
 -SizeBytes null `
 -VarSender null `
 -BodyPartContentTypes null `
 -BodyMD5Hash null `
 -PlusAddress null `
 -ImapUid null `
 -TeamAccess null `
 -Id null
```

- Convert the resource to JSON
```powershell
$EmailProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

