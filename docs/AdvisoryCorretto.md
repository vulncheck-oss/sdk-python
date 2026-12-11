# AdvisoryCorretto

advisory.Corretto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cve** | **List[str]** |  | [optional] 
**date_added** | **str** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**url** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_corretto import AdvisoryCorretto

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryCorretto from a JSON string
advisory_corretto_instance = AdvisoryCorretto.from_json(json)
# print the JSON string representation of the object
print(AdvisoryCorretto.to_json())

# convert the object into a dict
advisory_corretto_dict = advisory_corretto_instance.to_dict()
# create an instance of AdvisoryCorretto from a dict
advisory_corretto_from_dict = AdvisoryCorretto.from_dict(advisory_corretto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


