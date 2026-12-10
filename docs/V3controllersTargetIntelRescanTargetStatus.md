# V3controllersTargetIntelRescanTargetStatus

v3controllers.TargetIntelRescanTargetStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Status is completed once the target-intel index holds records from this rescan within the target, queued until then, and no_response once the wait window has passed without any. It is stale once your organization has requested the same target again; look that request up instead. | [optional] 
**superseded_by** | **str** | SupersededBy is the newer request for this target when Status is stale. | [optional] 
**target** | [**V3controllersTargetIntelRescanTarget**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_target_status import V3controllersTargetIntelRescanTargetStatus

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanTargetStatus from a JSON string
v3controllers_target_intel_rescan_target_status_instance = V3controllersTargetIntelRescanTargetStatus.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanTargetStatus.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_target_status_dict = v3controllers_target_intel_rescan_target_status_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanTargetStatus from a dict
v3controllers_target_intel_rescan_target_status_from_dict = V3controllersTargetIntelRescanTargetStatus.from_dict(v3controllers_target_intel_rescan_target_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


