# AdvisoryWordfenceSoftware

advisory.WordfenceSoftware

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affected_versions** | [**List[AdvisoryWordfenceVersionRange]**](AdvisoryWordfenceVersionRange.md) |  | [optional] 
**name** | **str** |  | [optional] 
**patched** | **bool** |  | [optional] 
**patched_versions** | **List[str]** |  | [optional] 
**remediation** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**type** | **str** | plugin | theme | core | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_wordfence_software import AdvisoryWordfenceSoftware

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryWordfenceSoftware from a JSON string
advisory_wordfence_software_instance = AdvisoryWordfenceSoftware.from_json(json)
# print the JSON string representation of the object
print(AdvisoryWordfenceSoftware.to_json())

# convert the object into a dict
advisory_wordfence_software_dict = advisory_wordfence_software_instance.to_dict()
# create an instance of AdvisoryWordfenceSoftware from a dict
advisory_wordfence_software_from_dict = AdvisoryWordfenceSoftware.from_dict(advisory_wordfence_software_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


