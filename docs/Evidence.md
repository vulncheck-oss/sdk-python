# Evidence

How the file was tied to the vulnerabilities: the row tier (fix-commit, distro-patch, version-diff, whole-release), the fix commit (or, for distro-patch, the patch URL) when known and what kind of file it is. Fix-commit and distro-patch evidence also give the file's path as the commit or patch names it (CommitPath) and how that path was mapped onto the match's Path inside the package (PathMatch).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commit** | **str** | The upstream fix commit (fix-commit) or the distribution patch (distro-patch) that touched the file, when known. | [optional] 
**commit_path** | **str** | The file&#39;s path as the commit or patch names it; fix-commit and distro-patch only. | [optional] 
**kind** | **str** | What kind of file matched, source or binary. | 
**method** | **str** | The evidence tier, strongest first: fix-commit (the file is one the upstream fix commit touched), distro-patch (as strong, from a public distribution patch), version-diff (the file differs between the affected and the fixed version), whole-release (every file of an affected release). | 
**path_match** | **str** | How CommitPath was mapped onto the match&#39;s path inside the package: exact (the package&#39;s folder in its repository is known), root (the package is assumed to sit at the repository root), suffix (the package path was matched against the end of the commit path). | [optional] 

## Example

```python
from vulncheck_sdk.models.evidence import Evidence

# TODO update the JSON string below
json = "{}"
# create an instance of Evidence from a JSON string
evidence_instance = Evidence.from_json(json)
# print the JSON string representation of the object
print(Evidence.to_json())

# convert the object into a dict
evidence_dict = evidence_instance.to_dict()
# create an instance of Evidence from a dict
evidence_from_dict = Evidence.from_dict(evidence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


