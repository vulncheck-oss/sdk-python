# PageMeta

PageMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **datetime** |  | 
**total_documents** | **int** | The records in &#x60;data&#x60;. | [optional] 
**limit** | **int** |  | [optional] 
**next_cursor** | **str** | Absent once the walk is over. Follow it while it is present, whatever the page&#39;s size. | [optional] 
**truncated** | **bool** | True when the page holds fewer records than &#x60;limit&#x60; but more follow: it stopped before a run of records that sort equally rather than inside it. | [optional] 

## Example

```python
from vulncheck_sdk.models.page_meta import PageMeta

# TODO update the JSON string below
json = "{}"
# create an instance of PageMeta from a JSON string
page_meta_instance = PageMeta.from_json(json)
# print the JSON string representation of the object
print(PageMeta.to_json())

# convert the object into a dict
page_meta_dict = page_meta_instance.to_dict()
# create an instance of PageMeta from a dict
page_meta_from_dict = PageMeta.from_dict(page_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


