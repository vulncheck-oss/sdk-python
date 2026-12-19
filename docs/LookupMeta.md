# LookupMeta

The response's _meta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**Coverage**](Coverage.md) | Which ecosystem, and for a distro which release, answered. An empty vulnerabilities[] is a clean result only with decided: true and the ecosystem covered; with decided: false nothing answered for the version, however covered the ecosystem. | [optional] 
**decided** | **bool** | True when data holds the answer for this version: an exact match, or a distro&#39;s package match, where the release&#39;s range statements decide any version. False when nothing answered for the version: a language package match (other versions are known, this one is not) or none. A client branches on this, not on match and the ecosystem&#39;s kind. | 
**match** | **str** | How much was known (the layout&#39;s levels): exact, this version has a stored document; package, the package is known but not this version as a document (a distro answer decided from its release&#39;s range statements, with a record in data; a language miss, with none); none, nothing in a covered ecosystem answered. Decided says which of the two a package match is. | 
**query** | [**Query**](Query.md) | what was searched (query.go) | 
**timestamp** | **datetime** | time of the transaction | 
**total_documents** | **int** | package records in data | 
**undetermined** | **List[str]** | CVEs with a statement whose bounds could not be compared with this version. They are never reported as clean. | 

## Example

```python
from vulncheck_sdk.models.lookup_meta import LookupMeta

# TODO update the JSON string below
json = "{}"
# create an instance of LookupMeta from a JSON string
lookup_meta_instance = LookupMeta.from_json(json)
# print the JSON string representation of the object
print(LookupMeta.to_json())

# convert the object into a dict
lookup_meta_dict = lookup_meta_instance.to_dict()
# create an instance of LookupMeta from a dict
lookup_meta_from_dict = LookupMeta.from_dict(lookup_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


