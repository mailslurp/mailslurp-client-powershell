# EntityFavouriteItemProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **String** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**EntityType** | **String** |  | 
**Name** | **String** |  | 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$EntityFavouriteItemProjection = Initialize-maislurp-client-powershellEntityFavouriteItemProjection  -Description null `
 -CreatedAt null `
 -EntityType null `
 -Name null `
 -Id null
```

- Convert the resource to JSON
```powershell
$EntityFavouriteItemProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

