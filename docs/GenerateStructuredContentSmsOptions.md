# GenerateStructuredContentSmsOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SmsId** | **String** | SMS ID to read and pass to AI | 
**Instructions** | **String** | Optional instructions for the AI to follow. Try to be precise and clear. You can include examples and hints. | [optional] 
**OutputSchema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**TransformId** | **String** | ID of transformer to apply | [optional] 

## Examples

- Prepare the resource
```powershell
$GenerateStructuredContentSmsOptions = Initialize-maislurp-client-powershellGenerateStructuredContentSmsOptions  -SmsId b8f4c2e6-9a1d-4c3b-8e7f-2d5a6b0c9e13 `
 -Instructions null `
 -OutputSchema null `
 -TransformId e1a7c3f9-2b6d-4e8a-9c4f-3a7b1d5e8c02
```

- Convert the resource to JSON
```powershell
$GenerateStructuredContentSmsOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

