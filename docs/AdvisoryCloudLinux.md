# AdvisoryCloudLinux

advisory.CloudLinux

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cve** | **List[str]** |  | [optional] 
**date_added** | **str** |  | [optional] 
**id** | **str** |  | [optional] 
**packages** | [**List[AdvisoryCloudLinuxPackage]**](AdvisoryCloudLinuxPackage.md) |  | [optional] 
**summary** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**url** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_cloud_linux import AdvisoryCloudLinux

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryCloudLinux from a JSON string
advisory_cloud_linux_instance = AdvisoryCloudLinux.from_json(json)
# print the JSON string representation of the object
print(AdvisoryCloudLinux.to_json())

# convert the object into a dict
advisory_cloud_linux_dict = advisory_cloud_linux_instance.to_dict()
# create an instance of AdvisoryCloudLinux from a dict
advisory_cloud_linux_from_dict = AdvisoryCloudLinux.from_dict(advisory_cloud_linux_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


