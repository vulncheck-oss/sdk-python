# Remediation

One fix channel, or why there is none. A `vendor_fix` carries `version`, `entitlement`, `advisory` and `published_at` (null when unknown); any other category carries `reason` and, for `awaiting_rebuild`, `parent_fix`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**advisory** | **str** |  | [optional] 
**category** | **str** | &#x60;vendor_fix&#x60;: a fixed version ships in the channel &#x60;entitlement&#x60; names. &#x60;none_available&#x60;: no fix yet, &#x60;reason&#x60; says why. &#x60;no_fix_planned&#x60;: the distro has decided not to fix it, &#x60;reason&#x60; says why. | 
**entitlement** | **str** | The paid channel this fix ships in, as &#x60;product:channel&#x60; where the distro sells one (&#x60;ubuntu-pro:esm-infra&#x60;, &#x60;ubuntu-pro:esm-apps&#x60;) else the channel&#39;s name (&#x60;freexian-elts&#x60;); null for the free archive. | [optional] 
**parent_fix** | [**ParentFix**](ParentFix.md) |  | [optional] 
**published_at** | **date** | The day the advisory behind the fix was issued, as the distro states it. | [optional] 
**reason** | **str** | Why there is no fix, as the distro states it; omitted when it gives none. Under &#x60;none_available&#x60;: &#x60;deferred&#x60;, &#x60;minor_issue&#x60;, &#x60;investigating&#x60;, &#x60;awaiting_rebuild&#x60; (a rebuild distro waiting on its parent&#39;s fix, see &#x60;parent_fix&#x60;). Under &#x60;no_fix_planned&#x60;: &#x60;wont_fix&#x60;, &#x60;end_of_life&#x60;, &#x60;negligible&#x60;. | [optional] 
**version** | **str** | The fixed version, on a &#x60;vendor_fix&#x60; only. | [optional] 

## Example

```python
from vulncheck_sdk.models.remediation import Remediation

# TODO update the JSON string below
json = "{}"
# create an instance of Remediation from a JSON string
remediation_instance = Remediation.from_json(json)
# print the JSON string representation of the object
print(Remediation.to_json())

# convert the object into a dict
remediation_dict = remediation_instance.to_dict()
# create an instance of Remediation from a dict
remediation_from_dict = Remediation.from_dict(remediation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


