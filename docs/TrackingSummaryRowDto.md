# TrackingSummaryRowDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **String** | Campaign, tag, batch id or UTC day; null for emails without a campaign | [optional] 
**Tracked** | **Int64** |  | 
**AnyOpened** | **Int64** | Opened by anything, including Apple privacy preloads and scanners | 
**HumanOpened** | **Int64** | Opened in a way that looks like a person | 
**Clicked** | **Int64** | Clicked by something other than a security scanner | 
**Replied** | **Int64** |  | 
**HumanOpenRate** | **Double** |  | 
**ClickRate** | **Double** |  | 
**ReplyRate** | **Double** |  | 

## Examples

- Prepare the resource
```powershell
$TrackingSummaryRowDto = Initialize-maislurp-client-powershellTrackingSummaryRowDto  -Key null `
 -Tracked null `
 -AnyOpened null `
 -HumanOpened null `
 -Clicked null `
 -Replied null `
 -HumanOpenRate null `
 -ClickRate null `
 -ReplyRate null
```

- Convert the resource to JSON
```powershell
$TrackingSummaryRowDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

