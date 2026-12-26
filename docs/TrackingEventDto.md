# TrackingEventDto
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventId** | **String** |  | 
**TrackedEmailId** | **String** |  | 
**Type** | **String** | OPEN or CLICK | 
**LinkIndex** | **Int32** |  | [optional] 
**LinkUrl** | **String** |  | [optional] 
**OccurredAt** | **System.DateTime** |  | 
**Classification** | **String** | HUMAN, APPLE_PRIVACY_PREFETCH, SECURITY_SCANNER, PREFETCH or UNKNOWN | 
**Client** | **String** | GMAIL, APPLE_MAIL, OUTLOOK, YAHOO or OTHER | 
**HumanLikely** | **Boolean** | Opens are signals, not proof: true when the event looks like a person | 

## Examples

- Prepare the resource
```powershell
$TrackingEventDto = Initialize-maislurp-client-powershellTrackingEventDto  -EventId null `
 -TrackedEmailId null `
 -Type null `
 -LinkIndex null `
 -LinkUrl null `
 -OccurredAt null `
 -Classification null `
 -Client null `
 -HumanLikely null
```

- Convert the resource to JSON
```powershell
$TrackingEventDto | ConvertTo-JSON
```

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)

