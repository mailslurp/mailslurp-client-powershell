# PhoneNumberReleaseProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SubscriptionSchedule** | **String** |  | [optional] 
**PlanCurrency** | **String** |  | [optional] 
**PhoneCountry** | **String** |  | 
**CreatedAt** | **System.DateTime** |  | 
**UserId** | **String** |  | 
**PhoneNumber** | **String** |  | [optional] 
**Name** | **String** |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$PhoneNumberReleaseProjection = Initialize-maislurp-client-powershellPhoneNumberReleaseProjection  -SubscriptionSchedule null `
 -PlanCurrency null `
 -PhoneCountry null `
 -CreatedAt null `
 -UserId null `
 -PhoneNumber null `
 -Name null `
 -Id null
```

- Convert the resource to JSON
```powershell
$PhoneNumberReleaseProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

