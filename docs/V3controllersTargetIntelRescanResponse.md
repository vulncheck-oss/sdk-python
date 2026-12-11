# V3controllersTargetIntelRescanResponse

Data is the data returned by the endpoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID and RequestedAt describe this request. They are set when at least one target is queued; every row its rescan produces carries scan_id &#x3D; ID. | [optional] 
**requested_at** | **str** |  | [optional] 
**targets** | [**List[V3controllersTargetIntelRescanResult]**](V3controllersTargetIntelRescanResult.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.v3controllers_target_intel_rescan_response import V3controllersTargetIntelRescanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of V3controllersTargetIntelRescanResponse from a JSON string
v3controllers_target_intel_rescan_response_instance = V3controllersTargetIntelRescanResponse.from_json(json)
# print the JSON string representation of the object
print(V3controllersTargetIntelRescanResponse.to_json())

# convert the object into a dict
v3controllers_target_intel_rescan_response_dict = v3controllers_target_intel_rescan_response_instance.to_dict()
# create an instance of V3controllersTargetIntelRescanResponse from a dict
v3controllers_target_intel_rescan_response_from_dict = V3controllersTargetIntelRescanResponse.from_dict(v3controllers_target_intel_rescan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


