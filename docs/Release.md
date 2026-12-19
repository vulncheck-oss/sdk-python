# Release

One distro release the range records cover, spelled as the records stream it: the number (12, 9, 22.04, 3.20), leap-15.6 for openSUSE Leap, rolling for a rolling distro; never a codename or a dist tag. The release= filter on /packages, /ecosystems/{eco}/packages and /vulnerabilities/{id}/packages accepts exactly these ids. Listed means covered; an object rather than a string so an end-of-life date can be added when a source for one exists.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**distro** | **str** | The value the purl&#39;s distro&#x3D; qualifier takes to place a package in this release, as _meta.query.purl_canonical echoes it (redhat-8, ubuntu-22.04, sles-15.6, opensuse-leap-15.6, opensuse-tumbleweed). It is the canonical spelling, not the only one: the lookup reads the release from the first number in any distro&#x3D; value (rhel-8, el8 and redhat-enterprise-linux-8.0 all resolve to 8), so what matters is the number. Absent on a rolling release, whose purls carry no distro&#x3D; qualifier. | [optional] 
**id** | **str** |  | 

## Example

```python
from vulncheck_sdk.models.release import Release

# TODO update the JSON string below
json = "{}"
# create an instance of Release from a JSON string
release_instance = Release.from_json(json)
# print the JSON string representation of the object
print(Release.to_json())

# convert the object into a dict
release_dict = release_instance.to_dict()
# create an instance of Release from a dict
release_from_dict = Release.from_dict(release_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


