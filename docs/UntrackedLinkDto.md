# UntrackedLinkDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OriginalUrl** | **String** |  | 
**Reason** | **String** | Why a link was left untracked | 

## Examples

- Prepare the resource
```powershell
$UntrackedLinkDto = Initialize-maislurp-client-powershellUntrackedLinkDto  -OriginalUrl null `
 -Reason null
```

- Convert the resource to JSON
```powershell
$UntrackedLinkDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

