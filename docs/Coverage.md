# Coverage

_meta.coverage of one purl lookup: the ecosystem id as the ecosystem catalog lists it, the distro release when there is one, and whether the answer was decided in covered data: the ecosystem has data and, for a distro, the release is one its catalog entry lists in releases[]. An ecosystem the catalog lists without data, or a distro= qualifier naming a release the catalog does not list, answers 200 with covered: false; an ecosystem it doesn't list is a 422.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**covered** | **bool** |  | 
**ecosystem** | **str** |  | 
**release** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.coverage import Coverage

# TODO update the JSON string below
json = "{}"
# create an instance of Coverage from a JSON string
coverage_instance = Coverage.from_json(json)
# print the JSON string representation of the object
print(Coverage.to_json())

# convert the object into a dict
coverage_dict = coverage_instance.to_dict()
# create an instance of Coverage from a dict
coverage_from_dict = Coverage.from_dict(coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


