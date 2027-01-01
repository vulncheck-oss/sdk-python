# PackageLookupResponse

PackageLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**LookupMeta**](LookupMeta.md) |  | 
**data** | [**List[PackageVersion]**](PackageVersion.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.package_lookup_response import PackageLookupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PackageLookupResponse from a JSON string
package_lookup_response_instance = PackageLookupResponse.from_json(json)
# print the JSON string representation of the object
print(PackageLookupResponse.to_json())

# convert the object into a dict
package_lookup_response_dict = package_lookup_response_instance.to_dict()
# create an instance of PackageLookupResponse from a dict
package_lookup_response_from_dict = PackageLookupResponse.from_dict(package_lookup_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


