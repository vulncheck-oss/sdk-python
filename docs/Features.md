# Features

Which of the product's lookups answer for the ecosystem today: a fact about the data, not a roadmap (when an operation ships is x-availability in the OpenAPI document). A lookup that answers for no ecosystem yet is not listed; it is added, additively, when it does.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backup** | **bool** | True only when a published copy of the browse index exists for the ecosystem&#39;s backup to sign, never because browse alone is true. | 
**browse** | **bool** | The browse: the ecosystem&#39;s stored package documents, a page at a time. | 
**package_lookup** | **bool** | The package lookup and the package batch. | 
**reverse_lookup** | **bool** | The reverse lookup: the packages a vulnerability affects. | 

## Example

```python
from vulncheck_sdk.models.features import Features

# TODO update the JSON string below
json = "{}"
# create an instance of Features from a JSON string
features_instance = Features.from_json(json)
# print the JSON string representation of the object
print(Features.to_json())

# convert the object into a dict
features_dict = features_instance.to_dict()
# create an instance of Features from a dict
features_from_dict = Features.from_dict(features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


