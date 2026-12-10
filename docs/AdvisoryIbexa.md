# AdvisoryIbexa

advisory.Ibexa

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affected** | **str** |  | [optional] 
**cve** | **List[str]** |  | [optional] 
**date_added** | **str** |  | [optional] 
**fixed** | **str** |  | [optional] 
**id** | **str** |  | [optional] 
**summary** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**url** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_ibexa import AdvisoryIbexa

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryIbexa from a JSON string
advisory_ibexa_instance = AdvisoryIbexa.from_json(json)
# print the JSON string representation of the object
print(AdvisoryIbexa.to_json())

# convert the object into a dict
advisory_ibexa_dict = advisory_ibexa_instance.to_dict()
# create an instance of AdvisoryIbexa from a dict
advisory_ibexa_from_dict = AdvisoryIbexa.from_dict(advisory_ibexa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


