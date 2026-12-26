# CreateTrackedEmailsOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Html** | **String** | Email HTML to instrument. Omit to receive tracking URLs only. | [optional] 
**Text** | **String** | Optional plain-text part; its URLs are rewritten too | [optional] 
**Subject** | **String** |  | [optional] 
**Recipients** | [**TrackedEmailRecipientOptions[]**](TrackedEmailRecipientOptions) |  | 
**Campaign** | **String** |  | [optional] 
**Tags** | **String[]** |  | [optional] 
**Metadata** | **System.Collections.Hashtable** | Metadata returned on every event for every recipient | [optional] 
**TrackOpens** | **Boolean** |  | [optional] [default to $true]
**TrackClicks** | **Boolean** |  | [optional] [default to $true]
**ExcludeUrlPatterns** | **String[]** | Glob patterns of URLs to leave untracked, for example *unsubscribe* | [optional] 
**Output** | **String** | How tracked HTML is returned | [optional] [default to "PER_RECIPIENT"]
**InboxId** | **String** | MailSlurp inbox that sends this email, for reply matching | [optional] 
**MessageId** | **String** | RFC Message-ID the sender will use, for reply matching | [optional] 

## Examples

- Prepare the resource
```powershell
$CreateTrackedEmailsOptions = Initialize-maislurp-client-powershellCreateTrackedEmailsOptions  -Html &lt;html&gt;&lt;body&gt;&lt;h1&gt;Your order has shipped&lt;/h1&gt;&lt;p&gt;Hi Sam, order #10482 is on its way.&lt;/p&gt;&lt;p&gt;&lt;a href&#x3D;&quot;https://example.com/track/10482&quot;&gt;Track your parcel&lt;/a&gt;&lt;/p&gt;&lt;/body&gt;&lt;/html&gt; `
 -Text null `
 -Subject Your order has shipped `
 -Recipients null `
 -Campaign null `
 -Tags null `
 -Metadata null `
 -TrackOpens true `
 -TrackClicks true `
 -ExcludeUrlPatterns null `
 -Output PER_RECIPIENT `
 -InboxId null `
 -MessageId null
```

- Convert the resource to JSON
```powershell
$CreateTrackedEmailsOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

