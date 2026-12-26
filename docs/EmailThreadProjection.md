# EmailThreadProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarFrom** | **String** | From sender | [optional] 
**Recipients** | [**EmailRecipientsProjection**](EmailRecipientsProjection) |  | [optional] 
**Subject** | **String** | Thread topic subject | [optional] 
**CreatedAt** | **System.DateTime** | Created at DateTime | 
**UserId** | **String** | User ID | 
**InboxId** | **String** | Inbox ID | [optional] 
**To** | **String[]** | To recipients | 
**Cc** | **String[]** | CC recipients | [optional] 
**Bcc** | **String[]** | BCC recipients | [optional] 
**UpdatedAt** | **System.DateTime** | Updated at DateTime | 
**VarSender** | [**SenderProjection**](SenderProjection) |  | [optional] 
**LastCreatedAt** | **System.DateTime** | Last email created time | [optional] 
**HasAttachments** | **Boolean** | Has attachments | 
**Unread** | **Boolean** | Has unread | 
**LastSender** | [**SenderProjection**](SenderProjection) |  | [optional] 
**LastFrom** | **String** | Last sender | [optional] 
**MessageCount** | **Int32** | Number of messages in the thread | 
**LastBodyExcerpt** | **String** | Last body excerpt | [optional] 
**LastTextExcerpt** | **String** | Last text excerpt | [optional] 
**Id** | **String** | ID of email thread | 

## Examples

- Prepare the resource
```powershell
$EmailThreadProjection = Initialize-maislurp-client-powershellEmailThreadProjection  -VarFrom null `
 -Recipients null `
 -Subject null `
 -CreatedAt null `
 -UserId null `
 -InboxId null `
 -To null `
 -Cc null `
 -Bcc null `
 -UpdatedAt null `
 -VarSender null `
 -LastCreatedAt null `
 -HasAttachments null `
 -Unread null `
 -LastSender null `
 -LastFrom null `
 -MessageCount null `
 -LastBodyExcerpt null `
 -LastTextExcerpt null `
 -Id null
```

- Convert the resource to JSON
```powershell
$EmailThreadProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

