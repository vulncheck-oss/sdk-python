# V3controllersTargetIntelRescanRequest

v3controllers.TargetIntelRescanRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | [**List[V3controllersTargetIntelRescanTarget]**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_request import V3controllersTargetIntelRescanRequest

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanRequest from a JSON string
v3controllers_target_intel_rescan_request_instance = V3controllersTargetIntelRescanRequest.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanRequest.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_request_dict = v3controllers_target_intel_rescan_request_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanRequest from a dict
v3controllers_target_intel_rescan_request_from_dict = V3controllersTargetIntelRescanRequest.from_dict(v3controllers_target_intel_rescan_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


