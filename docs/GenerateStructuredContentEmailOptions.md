# GenerateStructuredContentEmailOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EmailId** | **String** | Email ID to read and pass to AI | 
**ContentSelector** | **String** | Content selector to select part of email to operate on | [optional] 
**Instructions** | **String** | Optional instructions for the AI to follow. Try to be precise and clear. You can include examples and hints. | [optional] 
**OutputSchema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**TransformId** | **String** | ID of transformer to apply | [optional] 

## Examples

- Prepare the resource
```powershell
$GenerateStructuredContentEmailOptions = Initialize-maislurp-client-powershellGenerateStructuredContentEmailOptions  -EmailId 5e9b2d7a-1c4f-4b8e-a3d6-7f0c2e9b1a64 `
 -ContentSelector BODY `
 -Instructions null `
 -OutputSchema null `
 -TransformId e1a7c3f9-2b6d-4e8a-9c4f-3a7b1d5e8c02
```

- Convert the resource to JSON
```powershell
$GenerateStructuredContentEmailOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

