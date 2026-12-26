# SmtpCaptureCredential
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**InboxId** | **String** |  | 
**Label** | **String** |  | 
**Username** | **String** |  | 
**VarHost** | **String** |  | 
**Port** | **Int32** |  | 
**CreatedAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$SmtpCaptureCredential = Initialize-maislurp-client-powershellSmtpCaptureCredential  -Id null `
 -InboxId null `
 -Label null `
 -Username null `
 -VarHost null `
 -Port null `
 -CreatedAt null
```

- Convert the resource to JSON
```powershell
$SmtpCaptureCredential | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

