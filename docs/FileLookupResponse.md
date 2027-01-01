# FileLookupResponse

FileLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**FileLookupMeta**](FileLookupMeta.md) |  | 
**data** | [**List[FileRecord]**](FileRecord.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.file_lookup_response import FileLookupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FileLookupResponse from a JSON string
file_lookup_response_instance = FileLookupResponse.from_json(json)
# print the JSON string representation of the object
print(FileLookupResponse.to_json())

# convert the object into a dict
file_lookup_response_dict = file_lookup_response_instance.to_dict()
# create an instance of FileLookupResponse from a dict
file_lookup_response_from_dict = FileLookupResponse.from_dict(file_lookup_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


