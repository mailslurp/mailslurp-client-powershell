# CreatedTrackedEmailDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**Recipient** | **String** |  | 
**Token** | **String** | Signed token used in this recipient&#39;s pixel and link URLs | 
**PixelUrl** | **String** |  | [optional] 
**PixelHtml** | **String** |  | [optional] 
**Html** | **String** |  | [optional] 
**Text** | **String** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$CreatedTrackedEmailDto = Initialize-maislurp-client-powershellCreatedTrackedEmailDto  -Id null `
 -Recipient null `
 -Token null `
 -PixelUrl null `
 -PixelHtml null `
 -Html null `
 -Text null
```

- Convert the resource to JSON
```powershell
$CreatedTrackedEmailDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

