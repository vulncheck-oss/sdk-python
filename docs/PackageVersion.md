# PackageVersion

One package version and what affects it: one shape for every ecosystem, with the distro-specific fields under ecosystem_detail so the top level never drifts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**artifacts** | [**List[Artifact]**](Artifact.md) | The files the version ships, with their checksums. Empty for a distro row and for a registry that publishes none, never null. | 
**ecosystem** | **str** | The catalog id, as the ecosystem catalog lists it. | 
**ecosystem_detail** | [**EcosystemDetail**](EcosystemDetail.md) | The distro-specific fields; absent for a language. | [optional] 
**kind** | **str** |  | 
**licenses** | **List[str]** | The SPDX identifiers, as the registry lists them. Empty for a distro row, never null. | 
**name** | **str** |  | 
**namespace** | **str** |  | 
**published_at** | **datetime** | When the registry published the version. Null for a distro row, whose record is decided from range statements rather than read from a document. | 
**purl** | **str** | Canonical: exactly what the package lookup&#39;s purl&#x3D; accepts. | 
**reputation** | [**Reputation**](Reputation.md) | What research flagged about the package; null when nothing. | 
**updated_at** | **datetime** | When the dataset last wrote the record. Null for a distro row. | 
**upgrade** | [**List[Upgrade]**](Upgrade.md) | Candidate versions to move to, best first. | 
**version** | **str** |  | 
**vulnerabilities** | [**List[Vulnerability]**](Vulnerability.md) | The CVEs stated for the version, filtered by the status parameter. | 

## Example

```python
from vulncheck_sdk.models.package_version import PackageVersion

# TODO update the JSON string below
json = "{}"
# create an instance of PackageVersion from a JSON string
package_version_instance = PackageVersion.from_json(json)
# print the JSON string representation of the object
print(PackageVersion.to_json())

# convert the object into a dict
package_version_dict = package_version_instance.to_dict()
# create an instance of PackageVersion from a dict
package_version_from_dict = PackageVersion.from_dict(package_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


