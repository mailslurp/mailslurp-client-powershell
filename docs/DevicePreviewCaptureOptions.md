# DevicePreviewCaptureOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InboxList** | **Boolean** | Also capture the email&#39;s row in the inbox list, before it is opened, on email clients that support it. Other messages in the list are masked. Each inbox list capture that succeeds counts as one more render. | [optional] 

## Examples

- Prepare the resource
```powershell
$DevicePreviewCaptureOptions = Initialize-maislurp-client-powershellDevicePreviewCaptureOptions  -InboxList null
```

- Convert the resource to JSON
```powershell
$DevicePreviewCaptureOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

