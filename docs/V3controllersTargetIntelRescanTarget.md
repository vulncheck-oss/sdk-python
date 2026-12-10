# V3controllersTargetIntelRescanTarget

v3controllers.TargetIntelRescanTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cidr** | **str** | public IPv4 CIDR, /24 to /32; /32 when no prefix length is given | [optional] 
**ports** | **List[str]** | single ports and a-b ranges | [optional] 
**transport** | **str** | defaults to tcp | [optional] [default to 'tcp']

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_target import V3controllersTargetIntelRescanTarget

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanTarget from a JSON string
v3controllers_target_intel_rescan_target_instance = V3controllersTargetIntelRescanTarget.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanTarget.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_target_dict = v3controllers_target_intel_rescan_target_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanTarget from a dict
v3controllers_target_intel_rescan_target_from_dict = V3controllersTargetIntelRescanTarget.from_dict(v3controllers_target_intel_rescan_target_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


