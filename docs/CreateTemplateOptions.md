# CreateTemplateOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Name of template | 
**Content** | **String** | Template content. Can include moustache style variables such as {{var_name}} | 

## Examples

- Prepare the resource
```powershell
$CreateTemplateOptions = Initialize-maislurp-client-powershellCreateTemplateOptions  -Name Welcome email `
 -Content &lt;p&gt;Hi {{firstName}}, welcome to {{company}}.&lt;/p&gt;
```

- Convert the resource to JSON
```powershell
$CreateTemplateOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

