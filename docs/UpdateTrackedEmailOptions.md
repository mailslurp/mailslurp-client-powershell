# UpdateTrackedEmailOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Tags** | **String[]** |  | [optional] 
**Metadata** | **System.Collections.Hashtable** |  | [optional] 
**Campaign** | **String** |  | [optional] 
**Stopped** | **Boolean** | Stop recording events. Links keep redirecting. | [optional] 

## Examples

- Prepare the resource
```powershell
$UpdateTrackedEmailOptions = Initialize-maislurp-client-powershellUpdateTrackedEmailOptions  -Tags null `
 -Metadata null `
 -Campaign null `
 -Stopped null
```

- Convert the resource to JSON
```powershell
$UpdateTrackedEmailOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

