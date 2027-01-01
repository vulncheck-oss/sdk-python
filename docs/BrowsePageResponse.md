# BrowsePageResponse

BrowsePageResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**BrowseMeta**](BrowseMeta.md) |  | 
**data** | [**List[StoredPackage]**](StoredPackage.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.browse_page_response import BrowsePageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrowsePageResponse from a JSON string
browse_page_response_instance = BrowsePageResponse.from_json(json)
# print the JSON string representation of the object
print(BrowsePageResponse.to_json())

# convert the object into a dict
browse_page_response_dict = browse_page_response_instance.to_dict()
# create an instance of BrowsePageResponse from a dict
browse_page_response_from_dict = BrowsePageResponse.from_dict(browse_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


