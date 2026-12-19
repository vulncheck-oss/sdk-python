# FileBatchRequest

The body of POST /package-intel/v1/files/batch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hashes** | **List[str]** |  | 
**tier** | [**List[TierFilter]**](TierFilter.md) | The tiers to read, as GET&#39;s ?tier&#x3D;: an array of tiers; none reads the default tiers. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 

## Example

```python
from vulncheck_sdk.models.file_batch_request import FileBatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FileBatchRequest from a JSON string
file_batch_request_instance = FileBatchRequest.from_json(json)
# print the JSON string representation of the object
print(FileBatchRequest.to_json())

# convert the object into a dict
file_batch_request_dict = file_batch_request_instance.to_dict()
# create an instance of FileBatchRequest from a dict
file_batch_request_from_dict = FileBatchRequest.from_dict(file_batch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


