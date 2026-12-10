# RenderResponseV3controllersTargetIntelRescanStatusResponse

render.Response-v3controllers_TargetIntelRescanStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Benchmark is the server-side processing time for the request in seconds. Example: 0.122322 &#x3D; approximately 122 milliseconds | [optional] 
**data** | [**V3controllersTargetIntelRescanStatusResponse**](V3controllersTargetIntelRescanStatusResponse.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.render_response_v3controllers_target_intel_rescan_status_response import RenderResponseV3controllersTargetIntelRescanStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RenderResponseV3controllersTargetIntelRescanStatusResponse from a JSON string
render_response_v3controllers_target_intel_rescan_status_response_instance = RenderResponseV3controllersTargetIntelRescanStatusResponse.from_json(json)
# print the JSON string representation of the object
print(RenderResponseV3controllersTargetIntelRescanStatusResponse.to_json())

# convert the object into a dict
render_response_v3controllers_target_intel_rescan_status_response_dict = render_response_v3controllers_target_intel_rescan_status_response_instance.to_dict()
# create an instance of RenderResponseV3controllersTargetIntelRescanStatusResponse from a dict
render_response_v3controllers_target_intel_rescan_status_response_from_dict = RenderResponseV3controllersTargetIntelRescanStatusResponse.from_dict(render_response_v3controllers_target_intel_rescan_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


