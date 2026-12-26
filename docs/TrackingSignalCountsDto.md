# TrackingSignalCountsDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EnabledMessages** | **Int32** |  | 
**NoSignalMessages** | **Int32** |  | 
**BySignal** | **System.Collections.Hashtable** |  | 

## Examples

- Prepare the resource
```powershell
$TrackingSignalCountsDto = Initialize-maislurp-client-powershellTrackingSignalCountsDto  -EnabledMessages null `
 -NoSignalMessages null `
 -BySignal null
```

- Convert the resource to JSON
```powershell
$TrackingSignalCountsDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

