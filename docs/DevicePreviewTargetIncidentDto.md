# DevicePreviewTargetIncidentDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **String** |  | 
**Message** | **String** |  | 
**BlocksNewRenders** | **Boolean** |  | 
**UpdatedAt** | **String** |  | [optional] 
**ReviewAt** | **String** |  | [optional] 
**ReviewRequired** | **Boolean** |  | 

## Examples

- Prepare the resource
```powershell
$DevicePreviewTargetIncidentDto = Initialize-maislurp-client-powershellDevicePreviewTargetIncidentDto  -Type null `
 -Message null `
 -BlocksNewRenders null `
 -UpdatedAt null `
 -ReviewAt null `
 -ReviewRequired null
```

- Convert the resource to JSON
```powershell
$DevicePreviewTargetIncidentDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

