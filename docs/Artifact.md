# Artifact

One file the version ships, with the checksums the registry publishes for it: a hash= lookup matches against these.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filename** | **str** |  | [optional] 
**hashes** | **Dict[str, str]** | Keyed by algorithm as the registry names it: md5, sha1, sha256, sha512, blake2b-256. | 
**kind** | **str** | Binary or source, as the dataset files it. | 
**matched** | **bool** | Set on the artifact a hash&#x3D; lookup matched. | [optional] 
**reference** | **str** | The VCS reference of a repository artifact. | [optional] 
**url** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.artifact import Artifact

# TODO update the JSON string below
json = "{}"
# create an instance of Artifact from a JSON string
artifact_instance = Artifact.from_json(json)
# print the JSON string representation of the object
print(Artifact.to_json())

# convert the object into a dict
artifact_dict = artifact_instance.to_dict()
# create an instance of Artifact from a dict
artifact_from_dict = Artifact.from_dict(artifact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


