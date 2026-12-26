# BounceSimulationInbox
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**EmailAddress** | **String** |  | 
**Name** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$BounceSimulationInbox = Initialize-maislurp-client-powershellBounceSimulationInbox  -Id null `
 -EmailAddress null `
 -Name null `
 -CreatedAt null
```

- Convert the resource to JSON
```powershell
$BounceSimulationInbox | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

