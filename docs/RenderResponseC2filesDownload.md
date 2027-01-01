# RenderResponseC2filesDownload

render.Response-c2files_Download

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Benchmark is the server-side processing time for the request in seconds. Example: 0.122322 &#x3D; approximately 122 milliseconds | [optional] 
**data** | [**C2filesDownload**](C2filesDownload.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.render_response_c2files_download import RenderResponseC2filesDownload

# TODO update the JSON string below
json = "{}"
# create an instance of RenderResponseC2filesDownload from a JSON string
render_response_c2files_download_instance = RenderResponseC2filesDownload.from_json(json)
# print the JSON string representation of the object
print(RenderResponseC2filesDownload.to_json())

# convert the object into a dict
render_response_c2files_download_dict = render_response_c2files_download_instance.to_dict()
# create an instance of RenderResponseC2filesDownload from a dict
render_response_c2files_download_from_dict = RenderResponseC2filesDownload.from_dict(render_response_c2files_download_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


