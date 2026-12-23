# PackageBatchRequest

The body of POST /package-intel/v1/packages/batch: at least one of purls or hashes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**algorithm** | **str** | Algorithm applies to every hash (md5, sha1, sha256, sha512 or blake2b-256, as GET /packages&#39; algorithm), else each is inferred from its length. | [optional] 
**entitlements** | **List[str]** | GET /packages&#39; entitlements parameter, applied to every purl and hash: an array of channels. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 
**hashes** | **List[str]** | Artifact checksums, looked up as GET /packages?hash&#x3D; does, up to MaxBatchHashes. | [optional] 
**purls** | **List[str]** | Looked up as GET /packages?purl&#x3D; does, up to MaxBatchPurls. | [optional] 
**status** | [**List[StatusFilter]**](StatusFilter.md) | GET /packages&#39; status parameter, applied to every purl and hash: an array of statuses. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 

## Example

```python
from vulncheck_sdk.models.package_batch_request import PackageBatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PackageBatchRequest from a JSON string
package_batch_request_instance = PackageBatchRequest.from_json(json)
# print the JSON string representation of the object
print(PackageBatchRequest.to_json())

# convert the object into a dict
package_batch_request_dict = package_batch_request_instance.to_dict()
# create an instance of PackageBatchRequest from a dict
package_batch_request_from_dict = PackageBatchRequest.from_dict(package_batch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


