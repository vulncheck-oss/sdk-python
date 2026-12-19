# FileLookupMeta

The _meta of GET /package-intel/v1/files.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset** | [**FileDataset**](FileDataset.md) | The file-hash dataset the lookup read; absent while none is loaded. | [optional] 
**limit** | **int** | The page size of a cve&#x3D; browse; absent on a lookup by hash or purl. | [optional] 
**next_cursor** | **str** | Passed back as cursor&#x3D; for the next page of a cve&#x3D; browse; absent on a lookup by hash or purl, and once the walk is over. The browse pages whole records, so there is no truncated. | [optional] 
**tiers** | **List[str]** | The evidence tiers read, strongest first: the request&#39;s tier, or the default; [\&quot;all\&quot;] when every tier was read. | 
**timestamp** | **datetime** |  | 
**total_documents** | **int** | The file records returned. | 

## Example

```python
from vulncheck_sdk.models.file_lookup_meta import FileLookupMeta

# TODO update the JSON string below
json = "{}"
# create an instance of FileLookupMeta from a JSON string
file_lookup_meta_instance = FileLookupMeta.from_json(json)
# print the JSON string representation of the object
print(FileLookupMeta.to_json())

# convert the object into a dict
file_lookup_meta_dict = file_lookup_meta_instance.to_dict()
# create an instance of FileLookupMeta from a dict
file_lookup_meta_from_dict = FileLookupMeta.from_dict(file_lookup_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


