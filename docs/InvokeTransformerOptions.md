# InvokeTransformerOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AiTransformId** | **String** |  | [optional] 
**AiTransformMappingId** | **String** |  | [optional] 
**RawInput** | **String** |  | [optional] 
**EntityId** | **String** |  | [optional] 
**EntityType** | **String** |  | [optional] 
**RawConditions** | **String[]** |  | [optional] 
**RawInstructions** | **String[]** |  | [optional] 
**RawOutputSchema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**ContentSelector** | **String** |  | [optional] 
**SaveResults** | **Boolean** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$InvokeTransformerOptions = Initialize-maislurp-client-powershellInvokeTransformerOptions  -AiTransformId e1a7c3f9-2b6d-4e8a-9c4f-3a7b1d5e8c02 `
 -AiTransformMappingId null `
 -RawInput null `
 -EntityId 5e9b2d7a-1c4f-4b8e-a3d6-7f0c2e9b1a64 `
 -EntityType EMAIL `
 -RawConditions null `
 -RawInstructions null `
 -RawOutputSchema null `
 -ContentSelector BODY `
 -SaveResults true
```

- Convert the resource to JSON
```powershell
$InvokeTransformerOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

