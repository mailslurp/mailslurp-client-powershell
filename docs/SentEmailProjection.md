# SentEmailProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarFrom** | **String** |  | [optional] 
**Id** | **String** |  | 
**ThreadId** | **String** |  | [optional] 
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
**MessageId** | **String** |  | [optional] 
**InReplyTo** | **String** |  | [optional] 
**VirtualSend** | **Boolean** |  | 
**VarSender** | [**ModelSender**](ModelSender) |  | [optional] 
**BodyMD5Hash** | **String** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$SentEmailProjection = Initialize-maislurp-client-powershellSentEmailProjection  -VarFrom null `
 -Id null `
 -ThreadId null `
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
 -MessageId null `
 -InReplyTo null `
 -VirtualSend null `
 -VarSender null `
 -BodyMD5Hash null
```

- Convert the resource to JSON
```powershell
$SentEmailProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

