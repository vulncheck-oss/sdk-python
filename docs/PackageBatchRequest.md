# PackageBatchRequest

The body of a package batch: at least one of purls or hashes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**algorithm** | **str** | Algorithm applies to every hash (md5, sha1, sha256, sha512 or blake2b-256, as the package lookup&#39;s algorithm), else each is inferred from its length. | [optional] 
**entitlements** | **List[str]** | The package lookup&#39;s entitlements parameter, applied to every purl and hash: an array of channels. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 
**hashes** | **List[str]** | Artifact checksums, each looked up as the package lookup&#39;s hash&#x3D; is, up to MaxBatchHashes. | [optional] 
**purls** | **List[str]** | Each looked up as the package lookup&#39;s purl&#x3D; is, up to MaxBatchPurls. | [optional] 
**status** | [**List[StatusFilter]**](StatusFilter.md) | The package lookup&#39;s status parameter, applied to every purl and hash: an array of statuses. The older form, one comma-separated string, is accepted for compatibility until v2, which takes the array only. | [optional] 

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


