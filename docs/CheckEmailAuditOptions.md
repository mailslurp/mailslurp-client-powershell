# CheckEmailAuditOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FromAddress** | **String** | Optional sender address context | [optional] 
**Recipient** | **String** | Optional recipient context | [optional] 
**Subject** | **String** | Optional subject line context | [optional] 
**HtmlBody** | **String** | Optional HTML email body | [optional] 
**TextBody** | **String** | Optional text email body | [optional] 
**EmailAnalysis** | [**EmailAnalysis**](EmailAnalysis) |  | [optional] 
**HasAttachments** | **Boolean** | Whether the source email included attachments | [optional] 
**CaptchaToken** | **String** | Optional captcha token for abuse protection | [optional] 

## Examples

- Prepare the resource
```powershell
$CheckEmailAuditOptions = Initialize-maislurp-client-powershellCheckEmailAuditOptions  -FromAddress sender@example.com `
 -Recipient inbox@example.net `
 -Subject Your order has shipped `
 -HtmlBody &lt;html&gt;&lt;body&gt;&lt;h1&gt;Your order has shipped&lt;/h1&gt;&lt;p&gt;Hi Sam, order #10482 is on its way.&lt;/p&gt;&lt;p&gt;&lt;a href&#x3D;&quot;https://example.com/track/10482&quot;&gt;Track your parcel&lt;/a&gt;&lt;/p&gt;&lt;/body&gt;&lt;/html&gt; `
 -TextBody null `
 -EmailAnalysis null `
 -HasAttachments null `
 -CaptchaToken null
```

- Convert the resource to JSON
```powershell
$CheckEmailAuditOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

