# AdvisoryCloudLinuxPackage

advisory.CloudLinuxPackage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**arch** | **str** |  | [optional] 
**checksum** | **str** |  | [optional] 
**package** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.advisory_cloud_linux_package import AdvisoryCloudLinuxPackage

# TODO update the JSON string below
json = "{}"
# create an instance of AdvisoryCloudLinuxPackage from a JSON string
advisory_cloud_linux_package_instance = AdvisoryCloudLinuxPackage.from_json(json)
# print the JSON string representation of the object
print(AdvisoryCloudLinuxPackage.to_json())

# convert the object into a dict
advisory_cloud_linux_package_dict = advisory_cloud_linux_package_instance.to_dict()
# create an instance of AdvisoryCloudLinuxPackage from a dict
advisory_cloud_linux_package_from_dict = AdvisoryCloudLinuxPackage.from_dict(advisory_cloud_linux_package_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


