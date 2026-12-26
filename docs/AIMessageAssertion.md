# AIMessageAssertion
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**Prompt** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$AIMessageAssertion = Initialize-maislurp-client-powershellAIMessageAssertion  -Id has-code `
 -Prompt The message contains a one-time sign-in code.
```

- Convert the resource to JSON
```powershell
$AIMessageAssertion | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

