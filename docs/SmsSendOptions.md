# SmsSendOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**To** | **String** |  | 
**Body** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$SmsSendOptions = Initialize-maislurp-client-powershellSmsSendOptions  -To +12025550123 `
 -Body Your verification code is 123456
```

- Convert the resource to JSON
```powershell
$SmsSendOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

