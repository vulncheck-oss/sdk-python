# RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination

render.ResponseWithMetadata-array_v3controllers_TargetIntelRescanStatusResponse-paginate_Pagination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Benchmark is the server-side processing time for the request in seconds. Example: 0.122322 &#x3D; approximately 122 milliseconds | [optional] 
**meta** | [**PaginatePagination**](PaginatePagination.md) |  | [optional] 
**data** | [**List[V3controllersTargetIntelRescanStatusResponse]**](V3controllersTargetIntelRescanStatusResponse.md) | Data is the data returned by the endpoint | [optional] 

## Example

```python
from vulncheck_sdk.models.render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination import RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination

# TODO update the JSON string below
json = "{}"
# create an instance of RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination from a JSON string
render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination_instance = RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination.from_json(json)
# print the JSON string representation of the object
print(RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination.to_json())

# convert the object into a dict
render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination_dict = render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination_instance.to_dict()
# create an instance of RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination from a dict
render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination_from_dict = RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination.from_dict(render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


