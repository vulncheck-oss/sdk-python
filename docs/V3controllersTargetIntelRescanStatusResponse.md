# V3controllersTargetIntelRescanStatusResponse

Data is the data returned by the endpoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**requested_at** | **str** |  | [optional] 
**status** | **str** | Status is queued while any target is still waiting for records, else completed if any target produced records, else stale if any target has since been requested again, else no_response: the wait window passed with nothing answering. A completed request&#39;s records are paged from GET /index/target-intel?scan_id&#x3D;&lt;id&gt;. | [optional] 
**targets** | [**List[V3controllersTargetIntelRescanTargetStatus]**](V3controllersTargetIntelRescanTargetStatus.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_status_response import V3controllersTargetIntelRescanStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanStatusResponse from a JSON string
v3controllers_target_intel_rescan_status_response_instance = V3controllersTargetIntelRescanStatusResponse.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanStatusResponse.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_status_response_dict = v3controllers_target_intel_rescan_status_response_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanStatusResponse from a dict
v3controllers_target_intel_rescan_status_response_from_dict = V3controllersTargetIntelRescanStatusResponse.from_dict(v3controllers_target_intel_rescan_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


