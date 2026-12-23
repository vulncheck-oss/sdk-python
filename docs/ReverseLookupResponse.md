# ReverseLookupResponse

ReverseLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**ReverseMeta**](ReverseMeta.md) |  | 
**data** | [**List[ReverseEntry]**](ReverseEntry.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.reverse_lookup_response import ReverseLookupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseLookupResponse from a JSON string
reverse_lookup_response_instance = ReverseLookupResponse.from_json(json)
# print the JSON string representation of the object
print(ReverseLookupResponse.to_json())

# convert the object into a dict
reverse_lookup_response_dict = reverse_lookup_response_instance.to_dict()
# create an instance of ReverseLookupResponse from a dict
reverse_lookup_response_from_dict = ReverseLookupResponse.from_dict(reverse_lookup_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


