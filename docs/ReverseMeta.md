# ReverseMeta

The reverse lookup's _meta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**List[ReverseCoverage]**](ReverseCoverage.md) |  | 
**next_cursor** | **str** | Passed back as cursor&#x3D; for the next page; null on the last. | 
**query** | [**ReverseQuery**](ReverseQuery.md) |  | 
**timestamp** | **datetime** |  | 
**total_documents** | **int** | records on this page | 

## Example

```python
from vulncheck_sdk.models.reverse_meta import ReverseMeta

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseMeta from a JSON string
reverse_meta_instance = ReverseMeta.from_json(json)
# print the JSON string representation of the object
print(ReverseMeta.to_json())

# convert the object into a dict
reverse_meta_dict = reverse_meta_instance.to_dict()
# create an instance of ReverseMeta from a dict
reverse_meta_from_dict = ReverseMeta.from_dict(reverse_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


