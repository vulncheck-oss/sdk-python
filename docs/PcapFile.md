# PcapFile

Pcapng is the pcapng file, when asked for

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** | Error is set in place of the link when the file can&#39;t be served: \&quot;file not found\&quot; or \&quot;file unavailable\&quot; | [optional] 
**sha256** | **str** | SHA256 is the hex SHA-256 of the file | [optional] 
**size** | **int** | Size is the file&#39;s size in bytes | [optional] 
**url** | **str** | URL downloads the file until the download&#39;s expires_at | [optional] 

## Example

```python
from vulncheck_sdk.models.pcap_file import PcapFile

# TODO update the JSON string below
json = "{}"
# create an instance of PcapFile from a JSON string
pcap_file_instance = PcapFile.from_json(json)
# print the JSON string representation of the object
print(PcapFile.to_json())

# convert the object into a dict
pcap_file_dict = pcap_file_instance.to_dict()
# create an instance of PcapFile from a dict
pcap_file_from_dict = PcapFile.from_dict(pcap_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


