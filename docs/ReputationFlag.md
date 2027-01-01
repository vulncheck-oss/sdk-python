# ReputationFlag

One flag: the advisories behind it, where it came from, and for a typosquat the package it squats.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **List[str]** |  | 
**source** | **str** |  | 
**target** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.reputation_flag import ReputationFlag

# TODO update the JSON string below
json = "{}"
# create an instance of ReputationFlag from a JSON string
reputation_flag_instance = ReputationFlag.from_json(json)
# print the JSON string representation of the object
print(ReputationFlag.to_json())

# convert the object into a dict
reputation_flag_dict = reputation_flag_instance.to_dict()
# create an instance of ReputationFlag from a dict
reputation_flag_from_dict = ReputationFlag.from_dict(reputation_flag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


