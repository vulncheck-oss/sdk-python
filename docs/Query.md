# Query

What was actually searched. Makes normalization visible instead of silent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**algorithm** | **str** | The algorithm given or inferred from the digest&#39;s length. | [optional] 
**hash** | **str** | A hash lookup&#39;s digest, lowercased. A purl lookup has the purl keys, a hash lookup these two; never both. | [optional] 
**ignored_qualifiers** | **List[str]** | The input&#39;s qualifiers that played no part, sorted, so an &#x60;arch&#x3D;&#x60; that did nothing is visible. | [optional] 
**purl_canonical** | **str** | The spelling the lookup ran, with the resolved release for a distro. | [optional] 
**purl_input** | **str** | The purl as sent. | [optional] 
**stripped_subpath** | **str** | The &#x60;#subpath&#x60; removed before matching. | [optional] 

## Example

```python
from vulncheck_sdk.models.query import Query

# TODO update the JSON string below
json = "{}"
# create an instance of Query from a JSON string
query_instance = Query.from_json(json)
# print the JSON string representation of the object
print(Query.to_json())

# convert the object into a dict
query_dict = query_instance.to_dict()
# create an instance of Query from a dict
query_from_dict = Query.from_dict(query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


