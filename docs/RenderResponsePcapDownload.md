# RenderResponsePcapDownload

render.Response-pcap_Download

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Benchmark is the server-side processing time for the request in seconds. Example: 0.122322 &#x3D; approximately 122 milliseconds | [optional] 
**data** | [**PcapDownload**](PcapDownload.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.render_response_pcap_download import RenderResponsePcapDownload

# TODO update the JSON string below
json = "{}"
# create an instance of RenderResponsePcapDownload from a JSON string
render_response_pcap_download_instance = RenderResponsePcapDownload.from_json(json)
# print the JSON string representation of the object
print(RenderResponsePcapDownload.to_json())

# convert the object into a dict
render_response_pcap_download_dict = render_response_pcap_download_instance.to_dict()
# create an instance of RenderResponsePcapDownload from a dict
render_response_pcap_download_from_dict = RenderResponsePcapDownload.from_dict(render_response_pcap_download_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


