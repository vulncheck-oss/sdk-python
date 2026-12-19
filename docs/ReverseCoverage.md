# ReverseCoverage

Whether one ecosystem was searched and, when it was, how many of its source packages state a range for the CVE, as of the walk's first page: later pages carry that count forward.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**covered** | **bool** |  | 
**ecosystem** | **str** |  | 
**source_packages** | **int** |  | 

## Example

```python
from vulncheck_sdk.models.reverse_coverage import ReverseCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseCoverage from a JSON string
reverse_coverage_instance = ReverseCoverage.from_json(json)
# print the JSON string representation of the object
print(ReverseCoverage.to_json())

# convert the object into a dict
reverse_coverage_dict = reverse_coverage_instance.to_dict()
# create an instance of ReverseCoverage from a dict
reverse_coverage_from_dict = ReverseCoverage.from_dict(reverse_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


