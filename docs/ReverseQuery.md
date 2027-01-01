# ReverseQuery

The canonical form of what was asked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**binary** | **bool** |  | 
**id** | **str** |  | 

## Example

```python
from vulncheck_sdk.models.reverse_query import ReverseQuery

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseQuery from a JSON string
reverse_query_instance = ReverseQuery.from_json(json)
# print the JSON string representation of the object
print(ReverseQuery.to_json())

# convert the object into a dict
reverse_query_dict = reverse_query_instance.to_dict()
# create an instance of ReverseQuery from a dict
reverse_query_from_dict = ReverseQuery.from_dict(reverse_query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


