# AdvisoryBrew

advisory.Brew

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**advisory** | [**AdvisoryOSVObj**](AdvisoryOSVObj.md) |  | [optional] 
**cve** | **List[str]** |  | [optional] 
**date_added** | **str** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_brew import AdvisoryBrew

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryBrew from a JSON string
advisory_brew_instance = AdvisoryBrew.from_json(json)
# print the JSON string representation of the object
print(AdvisoryBrew.to_json())

# convert the object into a dict
advisory_brew_dict = advisory_brew_instance.to_dict()
# create an instance of AdvisoryBrew from a dict
advisory_brew_from_dict = AdvisoryBrew.from_dict(advisory_brew_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


