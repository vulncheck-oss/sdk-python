# AffectedRange

The range that decided the status, as the distro states it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fixed** | **str** | The version the range ends at, null when it is open. | 
**introduced** | **str** |  | 
**last_affected** | **str** | The last version known affected when no fix exists. | [optional] 

## Example

```python
from vulncheck_sdk.models.affected_range import AffectedRange

# TODO update the JSON string below
json = "{}"
# create an instance of AffectedRange from a JSON string
affected_range_instance = AffectedRange.from_json(json)
# print the JSON string representation of the object
print(AffectedRange.to_json())

# convert the object into a dict
affected_range_dict = affected_range_instance.to_dict()
# create an instance of AffectedRange from a dict
affected_range_from_dict = AffectedRange.from_dict(affected_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


