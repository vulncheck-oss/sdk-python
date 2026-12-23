# DatasetStatus

One /status row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backup_published** | **datetime** | When the ecosystem&#39;s published backup was generated (&#x60;generated_at&#x60; on &#x60;GET /ecosystems/{eco}/backup&#x60;), absent when no copy is published. The row&#39;s status never speaks for the backup: a counted row whose copy is older than seven days, or missing while the catalog row says &#x60;features.browse: true&#x60;, is listed in degraded_by with its status untouched, so a row that is ok with no unavailable_modes and listed there is late for its backup. | [optional] 
**ecosystem** | **str** |  | 
**last_published** | **datetime** |  | [optional] 
**status** | [**DatasetHealth**](DatasetHealth.md) |  | 
**unavailable_modes** | **List[str]** | The modes of a loaded dataset that answer 503 although the rest of it answers: &#x60;cve&#x60; on &#x60;files&#x60; when the dataset was loaded by a tool that predates the CVE index, so &#x60;GET /files?cve&#x3D;&#x60; is a 503 until it is loaded again with the current tool. Absent when every mode answers. A row with any is counted as not ok for the product&#39;s word and listed in degraded_by, whatever its own status says. | [optional] 

## Example

```python
from vulncheck_sdk.models.dataset_status import DatasetStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DatasetStatus from a JSON string
dataset_status_instance = DatasetStatus.from_json(json)
# print the JSON string representation of the object
print(DatasetStatus.to_json())

# convert the object into a dict
dataset_status_dict = dataset_status_instance.to_dict()
# create an instance of DatasetStatus from a dict
dataset_status_from_dict = DatasetStatus.from_dict(dataset_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


