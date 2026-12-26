# TrackedEmailDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** |  | 
**BatchId** | **String** |  | 
**Recipient** | **String** |  | 
**ExternalId** | **String** |  | [optional] 
**Campaign** | **String** |  | [optional] 
**Tags** | **String[]** |  | 
**Metadata** | **System.Collections.Hashtable** |  | 
**InboxId** | **String** |  | [optional] 
**TrackOpens** | **Boolean** |  | 
**TrackClicks** | **Boolean** |  | 
**State** | **String** | Highest engagement reached by a tracked email | 
**OpenCount** | **Int64** |  | 
**HumanOpenCount** | **Int64** |  | 
**ClickCount** | **Int64** |  | 
**FirstOpenAt** | **System.DateTime** |  | [optional] 
**FirstHumanOpenAt** | **System.DateTime** |  | [optional] 
**LastOpenAt** | **System.DateTime** |  | [optional] 
**FirstClickAt** | **System.DateTime** |  | [optional] 
**RepliedAt** | **System.DateTime** |  | [optional] 
**StoppedAt** | **System.DateTime** |  | [optional] 
**CreatedAt** | **System.DateTime** |  | 

## Examples

- Prepare the resource
```powershell
$TrackedEmailDto = Initialize-maislurp-client-powershellTrackedEmailDto  -Id null `
 -BatchId null `
 -Recipient null `
 -ExternalId null `
 -Campaign null `
 -Tags null `
 -Metadata null `
 -InboxId null `
 -TrackOpens null `
 -TrackClicks null `
 -State null `
 -OpenCount null `
 -HumanOpenCount null `
 -ClickCount null `
 -FirstOpenAt null `
 -FirstHumanOpenAt null `
 -LastOpenAt null `
 -FirstClickAt null `
 -RepliedAt null `
 -StoppedAt null `
 -CreatedAt null
```

- Convert the resource to JSON
```powershell
$TrackedEmailDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

