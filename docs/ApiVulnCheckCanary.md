# ApiVulnCheckCanary

api.VulnCheckCanary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attacker_infrastructure** | **List[str]** |  | [optional] 
**attacker_infrastructure_frequency_3d** | [**List[ApiC2Frequency]**](ApiC2Frequency.md) |  | [optional] 
**c2_frequency_3d** | [**List[ApiC2Frequency]**](ApiC2Frequency.md) |  | [optional] 
**c2_location** | **List[str]** |  | [optional] 
**canary_cves** | **List[str]** |  | [optional] 
**canary_id** | **str** | CanaryID is a correlation ID (UUID) bound to the canary that observed the event. | [optional] 
**canary_product** | **str** |  | [optional] 
**canary_vendor** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**client_fingerprints** | [**ApiClientFingerprints**](ApiClientFingerprints.md) |  | [optional] 
**cve** | **str** |  | [optional] 
**dst_country** | **str** |  | [optional] 
**event_id** | **str** | EventID is a unique correlation ID (UUID) bound to a single event. | [optional] 
**http** | [**ApiHTTPDetails**](ApiHTTPDetails.md) |  | [optional] 
**payload** | **str** |  | [optional] 
**payload_tlsh** | **str** |  | [optional] 
**payload_tooling** | **List[str]** |  | [optional] 
**pre_exploitation_activity** | [**List[ApiPreExploitationRequest]**](ApiPreExploitationRequest.md) | PreExploitationActivity is up to 10 of the attacking IP&#39;s most recent HTTP requests to the canary in the hour before this event, oldest first. | [optional] 
**severity** | **int** |  | [optional] 
**signature** | **str** |  | [optional] 
**signature_id** | **int** |  | [optional] 
**src_as_domain** | **str** |  | [optional] 
**src_as_name** | **str** |  | [optional] 
**src_asn** | **str** |  | [optional] 
**src_country** | **str** |  | [optional] 
**src_ip** | **str** |  | [optional] 
**src_ip_freq_3d** | **int** |  | [optional] 
**src_ip_freq_3d_canary** | **int** |  | [optional] 
**src_ip_type_findings** | **List[str]** |  | [optional] 
**src_port** | **int** |  | [optional] 
**tech_vertical** | **List[str]** |  | [optional] 
**timestamp** | **str** |  | [optional] 

## Example

```python
from vulncheck_sdk.models.api_vuln_check_canary import ApiVulnCheckCanary

# TODO update the JSON string below
json = "{}"
# create an instance of ApiVulnCheckCanary from a JSON string
api_vuln_check_canary_instance = ApiVulnCheckCanary.from_json(json)
# print the JSON string representation of the object
print(ApiVulnCheckCanary.to_json())

# convert the object into a dict
api_vuln_check_canary_dict = api_vuln_check_canary_instance.to_dict()
# create an instance of ApiVulnCheckCanary from a dict
api_vuln_check_canary_from_dict = ApiVulnCheckCanary.from_dict(api_vuln_check_canary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


