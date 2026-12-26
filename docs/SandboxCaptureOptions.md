# SandboxCaptureOptions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SubmissionId** | **String** |  | 
**MailFrom** | **String** |  | 
**RcptTo** | **String[]** |  | 
**VarData** | [**SystemByte**](SystemByte) |  | 

## Examples

- Prepare the resource
```powershell
$SandboxCaptureOptions = Initialize-maislurp-client-powershellSandboxCaptureOptions  -SubmissionId 6a817428-d09c-4215-ae81-80638cb615ed `
 -MailFrom orders@example.test `
 -RcptTo [&quot;customer@example.test&quot;] `
 -VarData null
```

- Convert the resource to JSON
```powershell
$SandboxCaptureOptions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

