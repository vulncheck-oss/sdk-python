# AdvisoryWordfenceVersionRange

advisory.WordfenceVersionRange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_inclusive** | **bool** |  | [optional] 
**from_version** | **str** |  | [optional] 
**label** | **str** | feed&#39;s range key, e.g. \&quot;[*, 0.9.138)\&quot; | [optional] 
**to_inclusive** | **bool** |  | [optional] 
**to_version** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_wordfence_version_range import AdvisoryWordfenceVersionRange

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryWordfenceVersionRange from a JSON string
advisory_wordfence_version_range_instance = AdvisoryWordfenceVersionRange.from_json(json)
# print the JSON string representation of the object
print(AdvisoryWordfenceVersionRange.to_json())

# convert the object into a dict
advisory_wordfence_version_range_dict = advisory_wordfence_version_range_instance.to_dict()
# create an instance of AdvisoryWordfenceVersionRange from a dict
advisory_wordfence_version_range_from_dict = AdvisoryWordfenceVersionRange.from_dict(advisory_wordfence_version_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


