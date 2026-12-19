# Reputation

What research flagged about the package. Every flag the stored research_attributes can carry is here, so nothing /v3/purl reports is missing on v1.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**abandoned** | [**ReputationFlag**](ReputationFlag.md) |  | [optional] 
**eol** | [**ReputationFlag**](ReputationFlag.md) | Set when research marked the package end-of-life. | [optional] 
**hijackable** | [**ReputationFlag**](ReputationFlag.md) | Set when the package&#39;s source repository can be taken over (repojacking), so an update could carry someone else&#39;s code. /v3/purl reports it as &#x60;repo_hijackable&#x60;. | [optional] 
**malicious** | [**ReputationFlag**](ReputationFlag.md) |  | [optional] 
**typosquat** | [**ReputationFlag**](ReputationFlag.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.reputation import Reputation

# TODO update the JSON string below
json = "{}"
# create an instance of Reputation from a JSON string
reputation_instance = Reputation.from_json(json)
# print the JSON string representation of the object
print(Reputation.to_json())

# convert the object into a dict
reputation_dict = reputation_instance.to_dict()
# create an instance of Reputation from a dict
reputation_from_dict = Reputation.from_dict(reputation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


