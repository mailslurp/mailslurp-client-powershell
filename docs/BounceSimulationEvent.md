# BounceSimulationEvent
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ObservedAt** | **System.DateTime** |  | 
**Phase** | **String** |  | 
**Code** | **Int32** |  | 
**EnhancedCode** | **String** |  | 
**Reason** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$BounceSimulationEvent = Initialize-maislurp-client-powershellBounceSimulationEvent  -ObservedAt null `
 -Phase null `
 -Code null `
 -EnhancedCode null `
 -Reason null
```

- Convert the resource to JSON
```powershell
$BounceSimulationEvent | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

