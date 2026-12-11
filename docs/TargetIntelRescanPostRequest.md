# TargetIntelRescanPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | [**List[V3controllersTargetIntelRescanTarget]**](V3controllersTargetIntelRescanTarget.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.target_intel_rescan_post_request import TargetIntelRescanPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TargetIntelRescanPostRequest from a JSON string
target_intel_rescan_post_request_instance = TargetIntelRescanPostRequest.from_json(json)
# print the JSON string representation of the object
print(TargetIntelRescanPostRequest.to_json())

# convert the object into a dict
target_intel_rescan_post_request_dict = target_intel_rescan_post_request_instance.to_dict()
# create an instance of TargetIntelRescanPostRequest from a dict
target_intel_rescan_post_request_from_dict = TargetIntelRescanPostRequest.from_dict(target_intel_rescan_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


