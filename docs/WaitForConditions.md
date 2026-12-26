# WaitForConditions
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InboxId** | **String** | ID of inbox to search within and apply conditions to. Essentially filtering the emails found to give a count. | 
**Count** | **Int32** | Number of results that should match conditions. Either exactly or at least this amount based on the &#x60;countType&#x60;. If count condition is not met and the timeout has not been reached the &#x60;waitFor&#x60; method will retry the operation. | [optional] 
**DelayTimeout** | **Int64** | Max time in milliseconds to wait between retries if a &#x60;timeout&#x60; is specified. | [optional] 
**Timeout** | **Int64** | Max time in milliseconds to retry the &#x60;waitFor&#x60; operation until conditions are met. | 
**UnreadOnly** | **Boolean** | Apply conditions only to **unread** emails. All emails begin with &#x60;read&#x3D;false&#x60;. An email is marked &#x60;read&#x3D;true&#x60; when an &#x60;EmailDto&#x60; representation of it has been returned to the user at least once. For example you have called &#x60;getEmail&#x60; or &#x60;waitForLatestEmail&#x60; etc., or you have viewed the email in the dashboard. | [optional] 
**CountType** | **String** | How result size should be compared with the expected size. Exactly or at-least matching result? | [optional] 
**VarMatches** | [**MatchOption[]**](MatchOption) | Conditions that should be matched for an email to qualify for results. Each condition will be applied in order to each email within an inbox to filter a result list of matching emails you are waiting for. | [optional] 
**SortDirection** | **String** | Direction to sort matching emails by created time | [optional] 
**Since** | **System.DateTime** | ISO Date Time earliest time of email to consider. Filter for matching emails that were received after this date | [optional] 
**Before** | **System.DateTime** | ISO Date Time latest time of email to consider. Filter for matching emails that were received before this date | [optional] 
**Ai** | [**AIMessageMatchOptions**](AIMessageMatchOptions) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$WaitForConditions = Initialize-maislurp-client-powershellWaitForConditions  -InboxId 7d2f6c1e-3b8a-4e5d-9f0a-1c4b6e8d2a37 `
 -Count 1 `
 -DelayTimeout null `
 -Timeout 60000 `
 -UnreadOnly true `
 -CountType ATLEAST `
 -VarMatches null `
 -SortDirection null `
 -Since null `
 -Before null `
 -Ai null
```

- Convert the resource to JSON
```powershell
$WaitForConditions | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

