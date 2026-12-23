# ParentFix

A rebuild parent's fix the distro has not shipped yet.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**advisory** | **str** |  | [optional] 
**distro** | **str** |  | 
**version** | **str** |  | 

## Example

```python
from vulncheck_sdk.models.parent_fix import ParentFix

# TODO update the JSON string below
json = "{}"
# create an instance of ParentFix from a JSON string
parent_fix_instance = ParentFix.from_json(json)
# print the JSON string representation of the object
print(ParentFix.to_json())

# convert the object into a dict
parent_fix_dict = parent_fix_instance.to_dict()
# create an instance of ParentFix from a dict
parent_fix_from_dict = ParentFix.from_dict(parent_fix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


