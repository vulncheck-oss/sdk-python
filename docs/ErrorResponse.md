# ErrorResponse

The `/v3` error body with a machine-readable `code` added: no envelope, `error` always true, `errors[]` the messages for a person, `code` the one value a program branches on, `details` what the code is about when the handler knows it. A `/v3` client's parse of it is unchanged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Stable across messages and releases; new values may be added, none renamed within v1. &#x60;purl_invalid&#x60;, &#x60;hash_invalid&#x60;: the input does not parse (&#x60;details.purl&#x60; / &#x60;details.hash&#x60;). &#x60;query_invalid&#x60;: a query parameter&#39;s value (&#x60;details.param&#x60;). &#x60;request_invalid&#x60;: the request&#39;s shape, such as both or neither of &#x60;purl&#x60; and &#x60;hash&#x60;, or an unreadable body. &#x60;batch_too_large&#x60;: more inputs than the batch limit, or answers holding more than 150,000 vulnerabilities. &#x60;id_invalid&#x60;: a vulnerability id that is not a CVE id (422, &#x60;details.id&#x60;). &#x60;ecosystem_not_covered&#x60;: a purl type or ecosystem id the catalog does not list (422, &#x60;details.purl&#x60; or &#x60;details.ecosystem&#x60;). &#x60;not_found&#x60;: an ecosystem with no dataset to browse or back up (404, &#x60;details.ecosystem&#x60;). &#x60;unauthorized&#x60; (401), &#x60;role_required&#x60; (402: the Package Intelligence role). &#x60;dataset_unavailable&#x60;: a dataset is loading or not configured (503). &#x60;internal&#x60; (5xx). | 
**details** | **Dict[str, str]** | What the code is about, when the handler knows it: &#x60;purl&#x60;, &#x60;hash&#x60;, &#x60;param&#x60; (the query parameter), &#x60;id&#x60; or &#x60;ecosystem&#x60;. Absent otherwise. | [optional] 
**error** | **bool** |  | 
**errors** | **List[str]** |  | 

## Example

```python
from vulncheck_sdk.models.error_response import ErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorResponse from a JSON string
error_response_instance = ErrorResponse.from_json(json)
# print the JSON string representation of the object
print(ErrorResponse.to_json())

# convert the object into a dict
error_response_dict = error_response_instance.to_dict()
# create an instance of ErrorResponse from a dict
error_response_from_dict = ErrorResponse.from_dict(error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


