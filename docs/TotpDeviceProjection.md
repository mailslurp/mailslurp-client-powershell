# TotpDeviceProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Digits** | **Int32** |  | [optional] 
**Algorithm** | **String** |  | [optional] 
**Period** | **Int32** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**Username** | **String** |  | [optional] 
**UpdatedAt** | **System.DateTime** |  | 
**ExpiresAt** | **System.DateTime** |  | [optional] 
**Issuer** | **String** |  | [optional] 
**Name** | **String** |  | [optional] 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$TotpDeviceProjection = Initialize-maislurp-client-powershellTotpDeviceProjection  -Digits null `
 -Algorithm null `
 -Period null `
 -CreatedAt null `
 -Username null `
 -UpdatedAt null `
 -ExpiresAt null `
 -Issuer null `
 -Name null `
 -Id null
```

- Convert the resource to JSON
```powershell
$TotpDeviceProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

