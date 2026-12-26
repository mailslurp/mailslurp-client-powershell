# TrackedLinkDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **Int32** |  | 
**OriginalUrl** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$TrackedLinkDto = Initialize-maislurp-client-powershellTrackedLinkDto  -Index null `
 -OriginalUrl null
```

- Convert the resource to JSON
```powershell
$TrackedLinkDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

