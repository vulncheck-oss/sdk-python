# PcapDownload

Data is the data returned by the endpoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** | EventID is the event_id asked for | [optional] 
**expires_at** | **str** | ExpiresAt is when the links stop working | [optional] 
**pcap** | [**PcapFile**](PcapFile.md) |  | [optional] 
**pcapng** | [**PcapFile**](PcapFile.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.pcap_download import PcapDownload

# TODO update the JSON string below
json = "{}"
# create an instance of PcapDownload from a JSON string
pcap_download_instance = PcapDownload.from_json(json)
# print the JSON string representation of the object
print(PcapDownload.to_json())

# convert the object into a dict
pcap_download_dict = pcap_download_instance.to_dict()
# create an instance of PcapDownload from a dict
pcap_download_from_dict = PcapDownload.from_dict(pcap_download_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


