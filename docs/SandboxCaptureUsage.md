# SandboxCaptureUsage
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **Boolean** |  | 
**Limit** | **Int64** |  | 
**Used** | **Int64** |  | 
**Remaining** | **Int64** |  | 
**ResetsAt** | **System.DateTime** |  | 
**RecipientLimit** | **Int32** |  | 

## Examples

- Prepare the resource
```powershell
$SandboxCaptureUsage = Initialize-maislurp-client-powershellSandboxCaptureUsage  -Enabled null `
 -Limit null `
 -Used null `
 -Remaining null `
 -ResetsAt null `
 -RecipientLimit null
```

- Convert the resource to JSON
```powershell
$SandboxCaptureUsage | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

