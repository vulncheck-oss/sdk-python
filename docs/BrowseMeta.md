# BrowseMeta

The browse's _meta: the page and how to continue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ecosystem** | **str** |  | 
**limit** | **int** |  | 
**next_cursor** | **str** | Passed back as cursor&#x3D; for the next page; absent once the walk is over. | [optional] 
**timestamp** | **datetime** |  | 
**total_documents** | **int** | records on this page | 
**truncated** | **bool** | True when the page holds fewer records than Limit but more follow: the walk never ends inside a run of records that sort equally. | [optional] 

## Example

```python
from vulncheck_sdk.models.browse_meta import BrowseMeta

# TODO update the JSON string below
json = "{}"
# create an instance of BrowseMeta from a JSON string
browse_meta_instance = BrowseMeta.from_json(json)
# print the JSON string representation of the object
print(BrowseMeta.to_json())

# convert the object into a dict
browse_meta_dict = browse_meta_instance.to_dict()
# create an instance of BrowseMeta from a dict
browse_meta_from_dict = BrowseMeta.from_dict(browse_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


