# MissedSmsProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **System.DateTime** |  | 
**UserId** | **String** |  | 
**PhoneNumber** | **String** |  | 
**FromNumber** | **String** |  | 
**Sid** | **String** |  | 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$MissedSmsProjection = Initialize-maislurp-client-powershellMissedSmsProjection  -CreatedAt null `
 -UserId null `
 -PhoneNumber null `
 -FromNumber null `
 -Sid null `
 -Id null
```

- Convert the resource to JSON
```powershell
$MissedSmsProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

