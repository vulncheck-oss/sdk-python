# Status

The body of GET /package-intel/v1/status: the product's one word and one row per dataset.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**datasets** | [**List[DatasetStatus]**](DatasetStatus.md) |  | 
**degraded_by** | **List[str]** | Why the status is what it is: the ecosystems whose row is counted and not ok, has a mode that does not answer, or whose backup is late (see &#x60;backup_published&#x60;), or &#x60;catalog&#x60; when the catalog could not be read. Empty when the product is ok. | 
**status** | [**ProductHealth**](ProductHealth.md) |  | 

## Example

```python
from vulncheck_sdk.models.status import Status

# TODO update the JSON string below
json = "{}"
# create an instance of Status from a JSON string
status_instance = Status.from_json(json)
# print the JSON string representation of the object
print(Status.to_json())

# convert the object into a dict
status_dict = status_instance.to_dict()
# create an instance of Status from a dict
status_from_dict = Status.from_dict(status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


