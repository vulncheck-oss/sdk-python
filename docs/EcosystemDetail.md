# EcosystemDetail

The distro-specific fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**binary_count** | **int** | How many binaries a source row&#39;s package builds; binary&#x3D;true lists them. | [optional] 
**package_type** | **str** | Whether the purl named a source or a binary package. | 
**release** | **str** |  | 
**source_package** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.ecosystem_detail import EcosystemDetail

# TODO update the JSON string below
json = "{}"
# create an instance of EcosystemDetail from a JSON string
ecosystem_detail_instance = EcosystemDetail.from_json(json)
# print the JSON string representation of the object
print(EcosystemDetail.to_json())

# convert the object into a dict
ecosystem_detail_dict = ecosystem_detail_instance.to_dict()
# create an instance of EcosystemDetail from a dict
ecosystem_detail_from_dict = EcosystemDetail.from_dict(ecosystem_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


