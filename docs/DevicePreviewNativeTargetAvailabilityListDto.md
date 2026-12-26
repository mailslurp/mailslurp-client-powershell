# DevicePreviewNativeTargetAvailabilityListDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **Boolean** |  | 
**HeartbeatOfflineAfterSeconds** | **Int64** |  | 
**Targets** | [**DevicePreviewNativeTargetAvailabilityDto[]**](DevicePreviewNativeTargetAvailabilityDto) |  | 
**VarError** | **String** |  | [optional] 
**InboxListCreditCost** | **Int64** | Render credits one captured inbox list uses, for runs created now. Null when unknown. | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewNativeTargetAvailabilityListDto = Initialize-maislurp-client-powershellDevicePreviewNativeTargetAvailabilityListDto  -Enabled null `
 -HeartbeatOfflineAfterSeconds null `
 -Targets null `
 -VarError null `
 -InboxListCreditCost null
```

- Convert the resource to JSON
```powershell
$DevicePreviewNativeTargetAvailabilityListDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

