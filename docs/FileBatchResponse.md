# FileBatchResponse

FileBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**FileBatchMeta**](FileBatchMeta.md) |  | 
**data** | [**List[FileRecord]**](FileRecord.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.file_batch_response import FileBatchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FileBatchResponse from a JSON string
file_batch_response_instance = FileBatchResponse.from_json(json)
# print the JSON string representation of the object
print(FileBatchResponse.to_json())

# convert the object into a dict
file_batch_response_dict = file_batch_response_instance.to_dict()
# create an instance of FileBatchResponse from a dict
file_batch_response_from_dict = FileBatchResponse.from_dict(file_batch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


