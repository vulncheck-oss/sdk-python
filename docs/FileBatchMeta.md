# FileBatchMeta

The _meta of POST /package-intel/v1/files/batch. Every submitted hash is accounted for: matched records in data, the rest in Unmatched, so a harness can count unknowns without diffing its input.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dataset** | [**FileDataset**](FileDataset.md) | The file-hash dataset the lookup read; absent while none is loaded. | [optional] 
**matched** | **int** | Matched counts the distinct submitted hashes that matched a record. | 
**tiers** | **List[str]** | The evidence tiers read: the request&#39;s tier, or the default; [\&quot;all\&quot;] when every tier was read. | 
**timestamp** | **datetime** |  | 
**total_documents** | **int** | The file records returned. | 
**total_submitted** | **int** | TotalSubmitted counts the hashes submitted, duplicates included. | 
**unmatched** | **List[str]** | The normalised (lower-case, de-duplicated) hashes with no record in the tiers read. | 

## Example

```python
from vulncheck_sdk.models.file_batch_meta import FileBatchMeta

# TODO update the JSON string below
json = "{}"
# create an instance of FileBatchMeta from a JSON string
file_batch_meta_instance = FileBatchMeta.from_json(json)
# print the JSON string representation of the object
print(FileBatchMeta.to_json())

# convert the object into a dict
file_batch_meta_dict = file_batch_meta_instance.to_dict()
# create an instance of FileBatchMeta from a dict
file_batch_meta_from_dict = FileBatchMeta.from_dict(file_batch_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


