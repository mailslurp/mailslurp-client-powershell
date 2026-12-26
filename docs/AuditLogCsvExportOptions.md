# AuditLogCsvExportOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Filters** | [**AuditLogSearchOptions**](AuditLogSearchOptions) |  | 
**Actions** | **String[]** |  | 

## Examples

- Prepare the resource
```powershell
$AuditLogCsvExportOptions = Initialize-maislurp-client-powershellAuditLogCsvExportOptions  -Filters null `
 -Actions null
```

- Convert the resource to JSON
```powershell
$AuditLogCsvExportOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

