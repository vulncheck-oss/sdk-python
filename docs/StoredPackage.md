# StoredPackage

One package version as the dataset stores it (the vulncheck/feeds record): a language index document or a distro's `-purls` manifest document, the raw shape the browse and the backup share. Not the lookup's `PackageVersion`: the package lookup with the first `purl` as its `purl=` gives that. Fields beyond these may appear as the datasets grow; clients must tolerate them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **datetime** | When this document was last written. | [optional] 
**artifacts** | **Dict[str, object]** | Source and binary artifacts with their checksums, when the registry publishes them. | [optional] 
**cves** | **List[str]** |  | [optional] 
**licenses** | **List[str]** |  | [optional] 
**name** | **str** |  | 
**published_date** | **datetime** |  | [optional] 
**purl** | **List[str]** | Every spelling the dataset stores for this version; the first is canonical. | 
**version** | **str** |  | 
**vulnerabilities** | [**List[StoredPackageVulnerabilitiesInner]**](StoredPackageVulnerabilitiesInner.md) | Per CVE, the fix as the dataset states it. | [optional] 

## Example

```python
from vulncheck_sdk.models.stored_package import StoredPackage

# TODO update the JSON string below
json = "{}"
# create an instance of StoredPackage from a JSON string
stored_package_instance = StoredPackage.from_json(json)
# print the JSON string representation of the object
print(StoredPackage.to_json())

# convert the object into a dict
stored_package_dict = stored_package_instance.to_dict()
# create an instance of StoredPackage from a dict
stored_package_from_dict = StoredPackage.from_dict(stored_package_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


