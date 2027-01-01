# C2filesDownload

Data is the data returned by the endpoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** | EventID is the event_id asked for | [optional] 
**expires_at** | **str** | ExpiresAt is when the links stop working | [optional] 
**files** | [**List[C2filesFile]**](C2filesFile.md) | Files are the saved files, oldest download first | [optional] 

## Example

```python
from vulncheck_sdk.models.c2files_download import C2filesDownload

# TODO update the JSON string below
json = "{}"
# create an instance of C2filesDownload from a JSON string
c2files_download_instance = C2filesDownload.from_json(json)
# print the JSON string representation of the object
print(C2filesDownload.to_json())

# convert the object into a dict
c2files_download_dict = c2files_download_instance.to_dict()
# create an instance of C2filesDownload from a dict
c2files_download_from_dict = C2filesDownload.from_dict(c2files_download_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


