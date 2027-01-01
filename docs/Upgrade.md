# Upgrade

A version the caller could move to and how many of the listed vulnerabilities it resolves: per channel, the one that clears the most.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entitlement** | **str** | The paid channel the version ships in; null for the free archive. | 
**remaining** | **int** |  | 
**resolves** | **int** |  | 
**version** | **str** |  | 

## Example

```python
from vulncheck_sdk.models.upgrade import Upgrade

# TODO update the JSON string below
json = "{}"
# create an instance of Upgrade from a JSON string
upgrade_instance = Upgrade.from_json(json)
# print the JSON string representation of the object
print(Upgrade.to_json())

# convert the object into a dict
upgrade_dict = upgrade_instance.to_dict()
# create an instance of Upgrade from a dict
upgrade_from_dict = Upgrade.from_dict(upgrade_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


