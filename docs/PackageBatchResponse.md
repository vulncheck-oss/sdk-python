# PackageBatchResponse

PackageBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**BatchMeta**](BatchMeta.md) |  | 
**data** | [**List[PackageVersion]**](PackageVersion.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.package_batch_response import PackageBatchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PackageBatchResponse from a JSON string
package_batch_response_instance = PackageBatchResponse.from_json(json)
# print the JSON string representation of the object
print(PackageBatchResponse.to_json())

# convert the object into a dict
package_batch_response_dict = package_batch_response_instance.to_dict()
# create an instance of PackageBatchResponse from a dict
package_batch_response_from_dict = PackageBatchResponse.from_dict(package_batch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


