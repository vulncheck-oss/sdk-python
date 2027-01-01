# FileRecord

The lookup result for one file content: the package versions that ship it, each with the vulnerabilities the file evidences. It is the Package Intelligence file lookup's record.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**git_blob_sha1** | **str** |  | 
**matched_as** | **str** | The stored hash the query matched; absent on a lookup by purl. Plain SHA-1 and Git blob SHA-1 cannot be told apart from the digest alone, so this says which it was. | [optional] 
**matches** | [**List[FileMatch]**](FileMatch.md) |  | 
**sha1** | **str** |  | 
**sha256** | **str** |  | 
**size** | **int** |  | 

## Example

```python
from vulncheck_sdk.models.file_record import FileRecord

# TODO update the JSON string below
json = "{}"
# create an instance of FileRecord from a JSON string
file_record_instance = FileRecord.from_json(json)
# print the JSON string representation of the object
print(FileRecord.to_json())

# convert the object into a dict
file_record_dict = file_record_instance.to_dict()
# create an instance of FileRecord from a dict
file_record_from_dict = FileRecord.from_dict(file_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


