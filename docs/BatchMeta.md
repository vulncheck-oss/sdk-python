# BatchMeta

The batch's _meta: every submitted purl and hash is accounted for, matched in data, the rest in Unmatched, so a caller never diffs its input against the response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**matched** | **int** | distinct purls and hashes that answered a record | 
**timestamp** | **datetime** |  | 
**total_documents** | **int** | package records returned | 
**total_submitted** | **int** | purls and hashes submitted, duplicates included | 
**undetermined** | **Dict[str, List[str]]** | Undetermined lists, per matched purl, the CVEs whose statement could not be compared with its version; as Metadata.Undetermined, never clean. | [optional] 
**unmatched** | **List[str]** | distinct purls and hashes, as submitted, that nothing answered | 

## Example

```python
from vulncheck_sdk.models.batch_meta import BatchMeta

# TODO update the JSON string below
json = "{}"
# create an instance of BatchMeta from a JSON string
batch_meta_instance = BatchMeta.from_json(json)
# print the JSON string representation of the object
print(BatchMeta.to_json())

# convert the object into a dict
batch_meta_dict = batch_meta_instance.to_dict()
# create an instance of BatchMeta from a dict
batch_meta_from_dict = BatchMeta.from_dict(batch_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


