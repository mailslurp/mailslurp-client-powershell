# WebhookProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventName** | **String** |  | [optional] 
**Password** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**Url** | **String** |  | 
**Username** | **String** |  | [optional] 
**UserId** | **String** |  | 
**InboxId** | **String** |  | [optional] 
**Enabled** | **Boolean** |  | [optional] 
**UpdatedAt** | **System.DateTime** |  | 
**AiTransformerId** | **String** |  | [optional] 
**PhoneNumberId** | **String** |  | [optional] 
**AiTransformId** | **String** |  | [optional] 
**HealthStatus** | **String** |  | [optional] 
**Name** | **String** |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$WebhookProjection = Initialize-maislurp-client-powershellWebhookProjection  -EventName null `
 -Password null `
 -CreatedAt null `
 -Url null `
 -Username null `
 -UserId null `
 -InboxId null `
 -Enabled null `
 -UpdatedAt null `
 -AiTransformerId null `
 -PhoneNumberId null `
 -AiTransformId null `
 -HealthStatus null `
 -Name null `
 -Id null
```

- Convert the resource to JSON
```powershell
$WebhookProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

