# maislurp-client-powershell.maislurp-client-powershell/Api.MessageMimeControllerApi

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Get-EmailMime**](MessageMimeControllerApi#Get-EmailMime) | **GET** /emails/{emailId}/mime | Inspect MIME parts and recorded envelope for a received email
[**Get-EmailMimePart**](MessageMimeControllerApi#Get-EmailMimePart) | **GET** /emails/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a received email
[**Get-EmailOriginal**](MessageMimeControllerApi#Get-EmailOriginal) | **GET** /emails/{emailId}/mime/original | Download the original EML bytes of a received email
[**Get-SentEmailMime**](MessageMimeControllerApi#Get-SentEmailMime) | **GET** /sent/{emailId}/mime | Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original
[**Get-SentEmailMimePart**](MessageMimeControllerApi#Get-SentEmailMimePart) | **GET** /sent/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a sent or captured submission with a preserved original
[**Get-SentEmailOriginal**](MessageMimeControllerApi#Get-SentEmailOriginal) | **GET** /sent/{emailId}/mime/original | Download the original EML bytes of a sent or captured submission with a preserved original


<a name="Get-EmailMime"></a>
# **Get-EmailMime**
> MessageMime Get-EmailMime<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>

Inspect MIME parts and recorded envelope for a received email

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 

# Inspect MIME parts and recorded envelope for a received email
try {
     $Result = Get-EmailMime -EmailId $EmailId
} catch {
    Write-Host ("Exception occured when calling Get-EmailMime: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 

### Return type

[**MessageMime**](MessageMime) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-EmailMimePart"></a>
# **Get-EmailMimePart**
> SystemByte Get-EmailMimePart<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-PartIndex] <Int32><br>

Download a decoded MIME part of a received email

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 
$PartIndex = 987 # Int32 | 

# Download a decoded MIME part of a received email
try {
     $Result = Get-EmailMimePart -EmailId $EmailId -PartIndex $PartIndex
} catch {
    Write-Host ("Exception occured when calling Get-EmailMimePart: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 
 **PartIndex** | **Int32**|  | 

### Return type

[**SystemByte**](SystemByte) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-EmailOriginal"></a>
# **Get-EmailOriginal**
> SystemByte Get-EmailOriginal<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>

Download the original EML bytes of a received email

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 

# Download the original EML bytes of a received email
try {
     $Result = Get-EmailOriginal -EmailId $EmailId
} catch {
    Write-Host ("Exception occured when calling Get-EmailOriginal: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 

### Return type

[**SystemByte**](SystemByte) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-SentEmailMime"></a>
# **Get-SentEmailMime**
> MessageMime Get-SentEmailMime<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>

Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 

# Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original
try {
     $Result = Get-SentEmailMime -EmailId $EmailId
} catch {
    Write-Host ("Exception occured when calling Get-SentEmailMime: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 

### Return type

[**MessageMime**](MessageMime) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-SentEmailMimePart"></a>
# **Get-SentEmailMimePart**
> SystemByte Get-SentEmailMimePart<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-PartIndex] <Int32><br>

Download a decoded MIME part of a sent or captured submission with a preserved original

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 
$PartIndex = 987 # Int32 | 

# Download a decoded MIME part of a sent or captured submission with a preserved original
try {
     $Result = Get-SentEmailMimePart -EmailId $EmailId -PartIndex $PartIndex
} catch {
    Write-Host ("Exception occured when calling Get-SentEmailMimePart: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 
 **PartIndex** | **Int32**|  | 

### Return type

[**SystemByte**](SystemByte) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

<a name="Get-SentEmailOriginal"></a>
# **Get-SentEmailOriginal**
> SystemByte Get-SentEmailOriginal<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-EmailId] <PSCustomObject><br>

Download the original EML bytes of a sent or captured submission with a preserved original

### Example
```powershell
# general setting of the PowerShell module, e.g. base URL, authentication, etc
$Configuration = Get-Configuration
# Configure API key authorization: API_KEY
$Configuration.ApiKey.x-api-key = "YOUR_API_KEY"
# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
#$Configuration.ApiKeyPrefix.x-api-key = "Bearer"

$EmailId = "EmailId_example" # String | 

# Download the original EML bytes of a sent or captured submission with a preserved original
try {
     $Result = Get-SentEmailOriginal -EmailId $EmailId
} catch {
    Write-Host ("Exception occured when calling Get-SentEmailOriginal: {0}" -f ($_.ErrorDetails | ConvertFrom-Json))
    Write-Host ("Response headers: {0}" -f ($_.Exception.Response.Headers | ConvertTo-Json))
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **EmailId** | [**String**](String)|  | 

### Return type

[**SystemByte**](SystemByte) (PSCustomObject)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

