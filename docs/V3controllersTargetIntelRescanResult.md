# V3controllersTargetIntelRescanResult

v3controllers.TargetIntelRescanResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | **str** | Result is queued (scanned under this request), deduplicated (the org requested this target within the dedup window, so the earlier request covers it) or ineligible (the whole target is on the IP exclusion list). | [optional] 
**scan_id** | **str** | ScanID is the request whose rescan covers the target: this request&#39;s id when Result is queued, the earlier request&#39;s when deduplicated. Unset when ineligible. | [optional] 
**target** | [**V3controllersTargetIntelRescanTarget**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_result import V3controllersTargetIntelRescanResult

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanResult from a JSON string
v3controllers_target_intel_rescan_result_instance = V3controllersTargetIntelRescanResult.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanResult.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_result_dict = v3controllers_target_intel_rescan_result_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanResult from a dict
v3controllers_target_intel_rescan_result_from_dict = V3controllersTargetIntelRescanResult.from_dict(v3controllers_target_intel_rescan_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


