# AdvisoryAggregateSeverity

Aggregate severity is a vehicle that is provided by the document producer to convey the urgency and criticality with which the one or more vulnerabilities reported should be addressed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**namespace** | **str** |  | [optional] 
**text** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_aggregate_severity import AdvisoryAggregateSeverity

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryAggregateSeverity from a JSON string
advisory_aggregate_severity_instance = AdvisoryAggregateSeverity.from_json(json)
# print the JSON string representation of the object
print(AdvisoryAggregateSeverity.to_json())

# convert the object into a dict
advisory_aggregate_severity_dict = advisory_aggregate_severity_instance.to_dict()
# create an instance of AdvisoryAggregateSeverity from a dict
advisory_aggregate_severity_from_dict = AdvisoryAggregateSeverity.from_dict(advisory_aggregate_severity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


