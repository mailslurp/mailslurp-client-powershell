# InboxReplierEventProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **String** |  | [optional] 
**Recipients** | **String[]** |  | [optional] 
**EmailId** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**UserId** | **String** |  | [optional] 
**InboxId** | **String** |  | [optional] 
**SentId** | **String** |  | [optional] 
**ReplierId** | **String** |  | [optional] 
**Message** | **String** |  | [optional] 
**Id** | **String** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$InboxReplierEventProjection = Initialize-maislurp-client-powershellInboxReplierEventProjection  -Status null `
 -Recipients null `
 -EmailId null `
 -CreatedAt null `
 -UserId null `
 -InboxId null `
 -SentId null `
 -ReplierId null `
 -Message null `
 -Id null
```

- Convert the resource to JSON
```powershell
$InboxReplierEventProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

