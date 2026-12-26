# EmailAuditUrlIssue
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **String** |  | 
**StatusCode** | **Int32** | HTTP status the server returned. Null when no request was made or no response arrived. | [optional] 
**Message** | **String** |  | 
**Kind** | **String** | What an email audit found for a link or image address | [optional] 

## Examples

- Prepare the resource
```powershell
$EmailAuditUrlIssue = Initialize-maislurp-client-powershellEmailAuditUrlIssue  -Url null `
 -StatusCode null `
 -Message null `
 -Kind null
```

- Convert the resource to JSON
```powershell
$EmailAuditUrlIssue | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

