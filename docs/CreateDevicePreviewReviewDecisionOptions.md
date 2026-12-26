# CreateDevicePreviewReviewDecisionOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Decision** | **String** |  | 
**Comment** | **String** |  | [optional] 
**TargetId** | **String** | Optional rendering target the decision refers to | [optional] 

## Examples

- Prepare the resource
```powershell
$CreateDevicePreviewReviewDecisionOptions = Initialize-maislurp-client-powershellCreateDevicePreviewReviewDecisionOptions  -Decision null `
 -Comment null `
 -TargetId null
```

- Convert the resource to JSON
```powershell
$CreateDevicePreviewReviewDecisionOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

