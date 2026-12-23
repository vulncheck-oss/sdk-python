# Ecosystem

One catalog row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entitled** | **bool** |  | 
**entitlements** | **List[str]** | The paid channel ids this ecosystem&#39;s remediations can carry in &#x60;entitlement&#x60;, spelled as &#x60;entitlements&#x3D;&#x60; accepts them (&#x60;ubuntu-pro:esm-infra&#x60;); absent when every fix is in the free archive. | [optional] 
**features** | [**Features**](Features.md) |  | 
**id** | **str** |  | 
**kind** | **str** |  | 
**last_published** | **datetime** |  | [optional] 
**package_count** | **int** | The documents in the ecosystem&#39;s index: package versions for a language, source-package range records for a distro. | [optional] 
**purl_types** | **List[str]** |  | 
**releases** | [**List[Release]**](Release.md) | The distro releases the range records cover; never on a language row. Absent on a distro whose repositories are per package format rather than per release (nodesource): the purl type picks the repository, the purl takes no distro&#x3D; qualifier, and release&#x3D; names nothing for it. | [optional] 

## Example

```python
from vulncheck_sdk.models.ecosystem import Ecosystem

# TODO update the JSON string below
json = "{}"
# create an instance of Ecosystem from a JSON string
ecosystem_instance = Ecosystem.from_json(json)
# print the JSON string representation of the object
print(Ecosystem.to_json())

# convert the object into a dict
ecosystem_dict = ecosystem_instance.to_dict()
# create an instance of Ecosystem from a dict
ecosystem_from_dict = Ecosystem.from_dict(ecosystem_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


