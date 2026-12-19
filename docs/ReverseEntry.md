# ReverseEntry

One reverse-lookup record: what a distro states for the CVE about one package in one release, the source package unless binary=true was asked. It names no version: affected_range says which versions are affected, and the forward lookup decides one. A CVE fixed on several maintenance branches gives one record per branch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affected_range** | [**AffectedRange**](AffectedRange.md) |  | 
**binaries** | **List[str]** | The binaries a source package&#39;s range is limited to; absent when it states the range for all of them, and on a binary row. | [optional] 
**ecosystem** | **str** |  | 
**ecosystem_detail** | [**EcosystemDetail**](EcosystemDetail.md) | The distro-specific fields; absent on a language row. | [optional] 
**fixed_version** | **str** |  | 
**inherited_from** | **str** |  | 
**kind** | **str** |  | 
**name** | **str** |  | 
**namespace** | **str** |  | 
**purl** | **str** |  | 
**remediations** | [**List[Remediation]**](Remediation.md) |  | 
**source** | **str** |  | 
**status** | [**VulnerabilityStatus**](VulnerabilityStatus.md) |  | 

## Example

```python
from vulncheck_sdk.models.reverse_entry import ReverseEntry

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseEntry from a JSON string
reverse_entry_instance = ReverseEntry.from_json(json)
# print the JSON string representation of the object
print(ReverseEntry.to_json())

# convert the object into a dict
reverse_entry_dict = reverse_entry_instance.to_dict()
# create an instance of ReverseEntry from a dict
reverse_entry_from_dict = ReverseEntry.from_dict(reverse_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


