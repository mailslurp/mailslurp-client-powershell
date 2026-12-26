# EntityAutomationItemProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutomationType** | **String** |  | 
**InboxId** | **String** |  | [optional] 
**Action** | **String** |  | [optional] 
**PhoneId** | **String** |  | [optional] 
**Name** | **String** |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$EntityAutomationItemProjection = Initialize-maislurp-client-powershellEntityAutomationItemProjection  -AutomationType null `
 -InboxId null `
 -Action null `
 -PhoneId null `
 -Name null `
 -Id null
```

- Convert the resource to JSON
```powershell
$EntityAutomationItemProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

