# OptionalPhoneNumberDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Present** | **Boolean** |  | 
**PhoneNumber** | [**PhoneNumberDto**](PhoneNumberDto) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$OptionalPhoneNumberDto = Initialize-maislurp-client-powershellOptionalPhoneNumberDto  -Present null `
 -PhoneNumber null
```

- Convert the resource to JSON
```powershell
$OptionalPhoneNumberDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

