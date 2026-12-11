# AdvisoryLiberica

advisory.Liberica

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cve** | **List[str]** |  | [optional] 
**date_added** | **str** |  | [optional] 
**id** | **str** |  | [optional] 
**summary** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**url** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_liberica import AdvisoryLiberica

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryLiberica from a JSON string
advisory_liberica_instance = AdvisoryLiberica.from_json(json)
# print the JSON string representation of the object
print(AdvisoryLiberica.to_json())

# convert the object into a dict
advisory_liberica_dict = advisory_liberica_instance.to_dict()
# create an instance of AdvisoryLiberica from a dict
advisory_liberica_from_dict = AdvisoryLiberica.from_dict(advisory_liberica_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


