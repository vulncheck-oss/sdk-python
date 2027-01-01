# FileDataset

Dataset describes the loaded file, so a response can say what answered.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ecosystems** | **List[str]** | The purl types the file records span: the registries and upstream projects the build hashed (cargo, gem, generic, golang, npm, pypi today), never an OS ecosystem, since the dataset is built from upstream sources, not distro packages. A purl of any other type answers an empty 200, not a 422; the ecosystem filter accepts exactly these values. | 
**generated_at** | **datetime** | When the whole dataset was built: it is rebuilt whole, so this dates every record. | 
**name** | **str** | The build the dataset came from. | 
**rows** | **int** | How many file rows the dataset holds. | 
**tiers** | **List[str]** | The evidence tiers the rows carry (see EvidenceTier), strongest first; a withheld reason served only under tier&#x3D;all follows the usual four. | 

## Example

```python
from vulncheck_sdk.models.file_dataset import FileDataset

# TODO update the JSON string below
json = "{}"
# create an instance of FileDataset from a JSON string
file_dataset_instance = FileDataset.from_json(json)
# print the JSON string representation of the object
print(FileDataset.to_json())

# convert the object into a dict
file_dataset_dict = file_dataset_instance.to_dict()
# create an instance of FileDataset from a dict
file_dataset_from_dict = FileDataset.from_dict(file_dataset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


