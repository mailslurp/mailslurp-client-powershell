# MessageMimePart
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **Int32** | Zero-based index for this message&#39;s part endpoint | 
**ContentType** | **String** |  | 
**Filename** | **String** |  | [optional] 
**ContentId** | **String** |  | [optional] 
**Disposition** | **String** |  | [optional] 
**Charset** | **String** |  | [optional] 
**StartLine** | **Int32** | First line of the encoded content, starting at 1 | [optional] 
**EndLine** | **Int32** | Last line of the encoded content, inclusive | [optional] 

## Examples

- Prepare the resource
```powershell
$MessageMimePart = Initialize-maislurp-client-powershellMessageMimePart  -Index null `
 -ContentType null `
 -Filename null `
 -ContentId null `
 -Disposition null `
 -Charset null `
 -StartLine null `
 -EndLine null
```

- Convert the resource to JSON
```powershell
$MessageMimePart | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

