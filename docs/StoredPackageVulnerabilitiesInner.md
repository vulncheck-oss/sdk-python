# StoredPackageVulnerabilitiesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**arch** | **str** |  | [optional] 
**detection** | **str** | The CVE id. | [optional] 
**fixed_version** | **str** |  | [optional] 
**remediation** | **str** | Why there is no fix: &#x60;wontfix&#x60;, &#x60;deferred&#x60; or &#x60;investigating&#x60;. | [optional] 
**subscription** | **str** | The paid channel that ships the fix, when one does. | [optional] 

## Example

```python
from vulncheck_sdk.models.stored_package_vulnerabilities_inner import StoredPackageVulnerabilitiesInner

# TODO update the JSON string below
json = "{}"
# create an instance of StoredPackageVulnerabilitiesInner from a JSON string
stored_package_vulnerabilities_inner_instance = StoredPackageVulnerabilitiesInner.from_json(json)
# print the JSON string representation of the object
print(StoredPackageVulnerabilitiesInner.to_json())

# convert the object into a dict
stored_package_vulnerabilities_inner_dict = stored_package_vulnerabilities_inner_instance.to_dict()
# create an instance of StoredPackageVulnerabilitiesInner from a dict
stored_package_vulnerabilities_inner_from_dict = StoredPackageVulnerabilitiesInner.from_dict(stored_package_vulnerabilities_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


