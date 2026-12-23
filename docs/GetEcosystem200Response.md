# GetEcosystem200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**benchmark** | **float** | Server-side processing time in seconds. | 
**meta** | [**Meta**](Meta.md) |  | 
**data** | [**Ecosystem**](Ecosystem.md) |  | [optional] 

## Example

```python
from vulncheck_sdk.models.get_ecosystem200_response import GetEcosystem200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetEcosystem200Response from a JSON string
get_ecosystem200_response_instance = GetEcosystem200Response.from_json(json)
# print the JSON string representation of the object
print(GetEcosystem200Response.to_json())

# convert the object into a dict
get_ecosystem200_response_dict = get_ecosystem200_response_instance.to_dict()
# create an instance of GetEcosystem200Response from a dict
get_ecosystem200_response_from_dict = GetEcosystem200Response.from_dict(get_ecosystem200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


