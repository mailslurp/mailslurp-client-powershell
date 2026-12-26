# ImapEmailProjection
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Read** | **Boolean** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 
**Uid** | **Int64** |  | 
**SeqNum** | **Int64** |  | 
**Id** | **String** |  | 

## Examples

- Prepare the resource
```powershell
$ImapEmailProjection = Initialize-maislurp-client-powershellImapEmailProjection  -Read null `
 -CreatedAt null `
 -Uid null `
 -SeqNum null `
 -Id null
```

- Convert the resource to JSON
```powershell
$ImapEmailProjection | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

