# maislurp-client-powershell.maislurp-client-powershell/Api.EmailTrackingControllerApi

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**New-TrackedEmails**](EmailTrackingControllerApi#New-TrackedEmails) | **POST** /email-tracking/emails | Create tracked emails
[**Invoke-DeleteTrackedEmail**](EmailTrackingControllerApi#Invoke-DeleteTrackedEmail) | **DELETE** /email-tracking/emails/{id} | Delete a tracked email
[**Get-TrackedEmail**](EmailTrackingControllerApi#Get-TrackedEmail) | **GET** /email-tracking/emails/{id} | Get a tracked email
[**Get-TrackedEmailEvents**](EmailTrackingControllerApi#Get-TrackedEmailEvents) | **GET** /email-tracking/emails/{id}/events | List a tracked email&#39;s events
[**Get-TrackedEmails**](EmailTrackingControllerApi#Get-TrackedEmails) | **GET** /email-tracking/emails | List tracked emails
[**Get-TrackingBatch**](EmailTrackingControllerApi#Get-TrackingBatch) | **GET** /email-tracking/batches/{batchId} | Get a tracking batch
[**Get-TrackingClientReport**](EmailTrackingControllerApi#Get-TrackingClientReport) | **GET** /email-tracking/client-report | Get a campaign client report
[**Get-TrackingEvents**](EmailTrackingControllerApi#Get-TrackingEvents) | **GET** /email-tracking/events | List tracking events for the account
[**Get-TrackingRecipients**](EmailTrackingControllerApi#Get-TrackingRecipients) | **GET** /email-tracking/recipients | List recipients by engagement
[**Get-TrackingSummary**](EmailTrackingControllerApi#Get-TrackingSummary) | **GET** /email-tracking/summary | Summarize tracking engagement
[**Get-TrackingUsage**](EmailTrackingControllerApi#Get-TrackingUsage) | **GET** /email-tracking/usage | Get tracked email usage
[**Set-TrackingSpendCap**](EmailTrackingControllerApi#Set-TrackingSpendCap) | **PUT** /email-tracking/usage/cap | Set the tracking spend cap
[**Update-TrackedEmail**](EmailTrackingControllerApi#Update-TrackedEmail) | **PATCH** /email-tracking/emails/{id} | Update a tracked email


<a name="New-TrackedEmails"></a>
# **New-TrackedEmails**
> CreateTrackedEmailsResult New-TrackedEmails<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-CreateTrackedEmailsOptions] <PSCustomObject><br>

Create tracked emails

Instrument email HTML for open and click tracking for each recipient. Returns the HTML to send, or a template and tokens, or tracking URLs only. MailSlurp does not send the email.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$CreateTrackedEmailsOptions = (Initialize-CreateTrackedEmailsOptions -Html "Html_example" -Text "Text_example" -Subject "Subject_example" -Recipients @((Initialize-TrackedEmailRecipientOptions -Email "Email_example" -ExternalId "ExternalId_example" -Metadata "TODO")) -Campaign "Campaign_example" -Tags @("Tags_example") -Metadata "TODO" -TrackOpens $true -TrackClicks $true -ExcludeUrlPatterns @("ExcludeUrlPatterns_example") -Output "PER_RECIPIENT" -InboxId "InboxId_example" -MessageId "MessageId_example") # CreateTrackedEmailsOptions | 

# Create tracked emails
try {
     $Result = New-TrackedEmails -CreateTrackedEmailsOptions $CreateTrackedEmailsOptions
} catch {
    Write-Host ("Exception occured when calling New-TrackedEmails: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **CreateTrackedEmailsOptions** | [**CreateTrackedEmailsOptions**](CreateTrackedEmailsOptions)|  | 

### Return type

[**CreateTrackedEmailsResult**](CreateTrackedEmailsResult) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Invoke-DeleteTrackedEmail"></a>
# **Invoke-DeleteTrackedEmail**
> void Invoke-DeleteTrackedEmail<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Id] <PSCustomObject><br>

Delete a tracked email

Erase a tracked email and its events. Links in emails already delivered keep redirecting. Usage is not refunded.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Id = "Id_example" # String | 

# Delete a tracked email
try {
     $Result = Invoke-DeleteTrackedEmail -Id $Id
} catch {
    Write-Host ("Exception occured when calling Invoke-DeleteTrackedEmail: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Id** | [**String**](String)|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackedEmail"></a>
# **Get-TrackedEmail**
> TrackedEmailDto Get-TrackedEmail<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Id] <PSCustomObject><br>

Get a tracked email

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Id = "Id_example" # String | 

# Get a tracked email
try {
     $Result = Get-TrackedEmail -Id $Id
} catch {
    Write-Host ("Exception occured when calling Get-TrackedEmail: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Id** | [**String**](String)|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackedEmailEvents"></a>
# **Get-TrackedEmailEvents**
> TrackingEventDto[] Get-TrackedEmailEvents<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Id] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Limit] <System.Nullable[Int32]><br>

List a tracked email's events

Opens and clicks for one tracked email, newest first, with how each was classified.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Id = "Id_example" # String | 
$Limit = 987 # Int32 | Maximum events to return, up to 100 (optional) (default to 50)

# List a tracked email's events
try {
     $Result = Get-TrackedEmailEvents -Id $Id -Limit $Limit
} catch {
    Write-Host ("Exception occured when calling Get-TrackedEmailEvents: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Id** | [**String**](String)|  | 
 **Limit** | **Int32**| Maximum events to return, up to 100 | [optional] [default to 50]

### Return type

[**TrackingEventDto[]**](TrackingEventDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackedEmails"></a>
# **Get-TrackedEmails**
> PageTrackedEmail Get-TrackedEmails<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Campaign] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Tag] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Recipient] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-ExternalId] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BatchId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-InboxId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-State] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Since] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Before] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Page] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Size] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Sort] <String><br>

List tracked emails

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Campaign = "Campaign_example" # String | Optional campaign filter (optional)
$Tag = @("Inner_example") # String[] | Optional tag filter; repeat to require every tag (optional)
$Recipient = "Recipient_example" # String | Optional recipient email filter (optional)
$ExternalId = "ExternalId_example" # String | Optional external id filter (optional)
$BatchId = "BatchId_example" # String | Optional batch filter (optional)
$InboxId = "InboxId_example" # String | Optional sending inbox filter (optional)
$State = "NOT_OPENED" # String | Optional engagement state filter (optional)
$Since = Get-Date # System.DateTime | Filter by created at after the given timestamp (optional)
$Before = Get-Date # System.DateTime | Filter by created at before the given timestamp (optional)
$Page = 987 # Int32 | Optional page index (optional) (default to 0)
$Size = 987 # Int32 | Optional page size (optional) (default to 20)
$Sort = "ASC" # String | Optional createdAt sort direction ASC or DESC (optional) (default to "DESC")

# List tracked emails
try {
     $Result = Get-TrackedEmails -Campaign $Campaign -Tag $Tag -Recipient $Recipient -ExternalId $ExternalId -BatchId $BatchId -InboxId $InboxId -State $State -Since $Since -Before $Before -Page $Page -Size $Size -Sort $Sort
} catch {
    Write-Host ("Exception occured when calling Get-TrackedEmails: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Campaign** | **String**| Optional campaign filter | [optional] 
 **Tag** | [**String[]**](String)| Optional tag filter; repeat to require every tag | [optional] 
 **Recipient** | **String**| Optional recipient email filter | [optional] 
 **ExternalId** | **String**| Optional external id filter | [optional] 
 **BatchId** | [**String**](String)| Optional batch filter | [optional] 
 **InboxId** | [**String**](String)| Optional sending inbox filter | [optional] 
 **State** | **String**| Optional engagement state filter | [optional] 
 **Since** | **System.DateTime**| Filter by created at after the given timestamp | [optional] 
 **Before** | **System.DateTime**| Filter by created at before the given timestamp | [optional] 
 **Page** | **Int32**| Optional page index | [optional] [default to 0]
 **Size** | **Int32**| Optional page size | [optional] [default to 20]
 **Sort** | **String**| Optional createdAt sort direction ASC or DESC | [optional] [default to &quot;DESC&quot;]

### Return type

[**PageTrackedEmail**](PageTrackedEmail) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingBatch"></a>
# **Get-TrackingBatch**
> TrackingBatchDto Get-TrackingBatch<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BatchId] <PSCustomObject><br>

Get a tracking batch

The links, template and engagement counts of one create call.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$BatchId = "BatchId_example" # String | 

# Get a tracking batch
try {
     $Result = Get-TrackingBatch -BatchId $BatchId
} catch {
    Write-Host ("Exception occured when calling Get-TrackingBatch: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **BatchId** | [**String**](String)|  | 

### Return type

[**TrackingBatchDto**](TrackingBatchDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingClientReport"></a>
# **Get-TrackingClientReport**
> TrackingClientReportDto Get-TrackingClientReport<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Campaign] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Since] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Before] <System.Nullable[System.DateTime]><br>

Get a campaign client report

Count image fetch and click device signals on up to 5,000 tracked messages created in a campaign. Counts are per message and can overlap. Defaults to the last 30 days. Image proxy signals leave the device unknown.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Campaign = "Campaign_example" # String | 
$Since = Get-Date # System.DateTime |  (optional)
$Before = Get-Date # System.DateTime |  (optional)

# Get a campaign client report
try {
     $Result = Get-TrackingClientReport -Campaign $Campaign -Since $Since -Before $Before
} catch {
    Write-Host ("Exception occured when calling Get-TrackingClientReport: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Campaign** | **String**|  | 
 **Since** | **System.DateTime**|  | [optional] 
 **Before** | **System.DateTime**|  | [optional] 

### Return type

[**TrackingClientReportDto**](TrackingClientReportDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingEvents"></a>
# **Get-TrackingEvents**
> TrackingEventFeedDto Get-TrackingEvents<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Cursor] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Since] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Limit] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Type] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-HumanOnly] <System.Nullable[Boolean]><br>

List tracking events for the account

Opens and clicks across all tracked emails in time order. Persist nextCursor and pass it back to read only new events; the polling alternative to webhooks.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Cursor = "Cursor_example" # String | Cursor from the previous call (optional)
$Since = Get-Date # System.DateTime | Where to start without a cursor; default 24 hours ago, at most 30 days (optional)
$Limit = 987 # Int32 | Maximum events, up to 200 (optional) (default to 100)
$Type = @("Inner_example") # String[] | OPEN or CLICK; repeat for both (optional)
$HumanOnly = true # Boolean | Only events that look like a person (optional) (default to $false)

# List tracking events for the account
try {
     $Result = Get-TrackingEvents -Cursor $Cursor -Since $Since -Limit $Limit -Type $Type -HumanOnly $HumanOnly
} catch {
    Write-Host ("Exception occured when calling Get-TrackingEvents: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Cursor** | **String**| Cursor from the previous call | [optional] 
 **Since** | **System.DateTime**| Where to start without a cursor; default 24 hours ago, at most 30 days | [optional] 
 **Limit** | **Int32**| Maximum events, up to 200 | [optional] [default to 100]
 **Type** | [**String[]**](String)| OPEN or CLICK; repeat for both | [optional] 
 **HumanOnly** | **Boolean**| Only events that look like a person | [optional] [default to $false]

### Return type

[**TrackingEventFeedDto**](TrackingEventFeedDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingRecipients"></a>
# **Get-TrackingRecipients**
> PageTrackedEmail Get-TrackingRecipients<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-State] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-NotState] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Campaign] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Tag] <String[]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BatchId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Since] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Before] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Page] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Size] <System.Nullable[Int32]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Sort] <String><br>

List recipients by engagement

Recipients who reached at least `state` and have not reached `notState`. For example state=CLICKED&notState=REPLIED lists people to follow up with.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$State = "NOT_OPENED" # String | Minimum stage reached (optional)
$NotState = "NOT_OPENED" # String | Stage not yet reached (optional)
$Campaign = "Campaign_example" # String |  (optional)
$Tag = @("Inner_example") # String[] |  (optional)
$BatchId = "BatchId_example" # String |  (optional)
$Since = Get-Date # System.DateTime |  (optional)
$Before = Get-Date # System.DateTime |  (optional)
$Page = 987 # Int32 |  (optional) (default to 0)
$Size = 987 # Int32 |  (optional) (default to 20)
$Sort = "ASC" # String |  (optional) (default to "DESC")

# List recipients by engagement
try {
     $Result = Get-TrackingRecipients -State $State -NotState $NotState -Campaign $Campaign -Tag $Tag -BatchId $BatchId -Since $Since -Before $Before -Page $Page -Size $Size -Sort $Sort
} catch {
    Write-Host ("Exception occured when calling Get-TrackingRecipients: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **State** | **String**| Minimum stage reached | [optional] 
 **NotState** | **String**| Stage not yet reached | [optional] 
 **Campaign** | **String**|  | [optional] 
 **Tag** | [**String[]**](String)|  | [optional] 
 **BatchId** | [**String**](String)|  | [optional] 
 **Since** | **System.DateTime**|  | [optional] 
 **Before** | **System.DateTime**|  | [optional] 
 **Page** | **Int32**|  | [optional] [default to 0]
 **Size** | **Int32**|  | [optional] [default to 20]
 **Sort** | **String**|  | [optional] [default to &quot;DESC&quot;]

### Return type

[**PageTrackedEmail**](PageTrackedEmail) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingSummary"></a>
# **Get-TrackingSummary**
> TrackingSummaryDto Get-TrackingSummary<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-GroupBy] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Campaign] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Tag] <String><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-BatchId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Since] <System.Nullable[System.DateTime]><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Before] <System.Nullable[System.DateTime]><br>

Summarize tracking engagement

Tracked, opened, clicked and replied counts and rates, grouped by campaign, tag, batch or day.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$GroupBy = "CAMPAIGN" # String |  (optional) (default to "CAMPAIGN")
$Campaign = "Campaign_example" # String |  (optional)
$Tag = "Tag_example" # String |  (optional)
$BatchId = "BatchId_example" # String |  (optional)
$Since = Get-Date # System.DateTime |  (optional)
$Before = Get-Date # System.DateTime |  (optional)

# Summarize tracking engagement
try {
     $Result = Get-TrackingSummary -GroupBy $GroupBy -Campaign $Campaign -Tag $Tag -BatchId $BatchId -Since $Since -Before $Before
} catch {
    Write-Host ("Exception occured when calling Get-TrackingSummary: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **GroupBy** | **String**|  | [optional] [default to &quot;CAMPAIGN&quot;]
 **Campaign** | **String**|  | [optional] 
 **Tag** | **String**|  | [optional] 
 **BatchId** | [**String**](String)|  | [optional] 
 **Since** | **System.DateTime**|  | [optional] 
 **Before** | **System.DateTime**|  | [optional] 

### Return type

[**TrackingSummaryDto**](TrackingSummaryDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-TrackingUsage"></a>
# **Get-TrackingUsage**
> EmailTrackingUsageDto Get-TrackingUsage<br>

Get tracked email usage

Tracked emails included in this billing period, how many are used and how many remain. Call it before a large batch.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"


# Get tracked email usage
try {
     $Result = Get-TrackingUsage
} catch {
    Write-Host ("Exception occured when calling Get-TrackingUsage: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Set-TrackingSpendCap"></a>
# **Set-TrackingSpendCap**
> EmailTrackingUsageDto Set-TrackingSpendCap<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-SetTrackingSpendCapOptions] <PSCustomObject><br>

Set the tracking spend cap

Set or clear the account's monthly maximum number of tracked emails, including the allowance. A call that would pass it is refused with W_426_TRACKING_SPEND_CAP_REACHED. Needs an account admin or the MANAGE_BILLING permission.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$SetTrackingSpendCapOptions = (Initialize-SetTrackingSpendCapOptions -MaxTrackedEmails 123) # SetTrackingSpendCapOptions | 

# Set the tracking spend cap
try {
     $Result = Set-TrackingSpendCap -SetTrackingSpendCapOptions $SetTrackingSpendCapOptions
} catch {
    Write-Host ("Exception occured when calling Set-TrackingSpendCap: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **SetTrackingSpendCapOptions** | [**SetTrackingSpendCapOptions**](SetTrackingSpendCapOptions)|  | 

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Update-TrackedEmail"></a>
# **Update-TrackedEmail**
> TrackedEmailDto Update-TrackedEmail<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-Id] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-UpdateTrackedEmailOptions] <PSCustomObject><br>

Update a tracked email

Change tags, metadata or campaign, or stop recording events. Links keep redirecting.

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$Id = "Id_example" # String | 
$UpdateTrackedEmailOptions = (Initialize-UpdateTrackedEmailOptions -Tags @("Tags_example") -Metadata "TODO" -Campaign "Campaign_example" -Stopped $false) # UpdateTrackedEmailOptions | 

# Update a tracked email
try {
     $Result = Update-TrackedEmail -Id $Id -UpdateTrackedEmailOptions $UpdateTrackedEmailOptions
} catch {
    Write-Host ("Exception occured when calling Update-TrackedEmail: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Id** | [**String**](String)|  | 
 **UpdateTrackedEmailOptions** | [**UpdateTrackedEmailOptions**](UpdateTrackedEmailOptions)|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

