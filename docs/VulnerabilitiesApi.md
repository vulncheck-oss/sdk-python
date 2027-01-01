# vulncheck_sdk.VulnerabilitiesApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_vulnerability_packages_v4**](VulnerabilitiesApi.md#list_vulnerability_packages_v4) | **GET** /v4/package/vulnerability/{id} | Every package a vulnerability affects, across all ecosystems


# **list_vulnerability_packages_v4**
> ReverseLookupResponse list_vulnerability_packages_v4(id, ecosystem=ecosystem, release=release, status=status, entitlements=entitlements, binary=binary, cursor=cursor, limit=limit)

Every package a vulnerability affects, across all ecosystems

`id` is a CVE id (aliases come later, with `_meta.resolved_id`). One record per package and what the CVE states for it, not one per affected version: a distro row states a range per release, so the response paginates through kernel-sized CVEs, and the forward lookup (`/package?purl=`) decides any one version. The route reads thin per-CVE reverse indexes, never the live package indices: the distro ecosystems answer today, and a language ecosystem answers in the same shape as soon as fetchsvc publishes its reverse index, listed in `_meta.coverage` as `covered: false` until then. Filtering on `ecosystem` is encouraged for large CVEs.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.ecosystem_id import EcosystemId
from vulncheck_sdk.models.reverse_lookup_response import ReverseLookupResponse
from vulncheck_sdk.models.status_filter import StatusFilter
from vulncheck_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.vulncheck.com
# See configuration.py for a list of all supported configuration parameters.
configuration = vulncheck_sdk.Configuration(
    host = "https://api.vulncheck.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: Bearer
configuration.api_key['Bearer'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['Bearer'] = 'Bearer'

# Enter a context with an instance of the API client
with vulncheck_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = vulncheck_sdk.VulnerabilitiesApi(api_client)
    id = 'id_example' # str | A CVE id, in either case; anything else is a `400`.
    ecosystem = [vulncheck_sdk.EcosystemId()] # List[EcosystemId] | The ecosystems to search, as catalog ids (`GET /package/ecosystem`) sent as one comma-separated value (`ecosystem=ubuntu,debian`); every one asked for is reported in `_meta.coverage`, covered or not. Any other value is a `400`. (optional)
    release = 'release_example' # str | A distro release, spelled as the ecosystem's catalog entry lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On the package lookup it overrides the purl's `distro=` qualifier and version tail. (optional)
    status = [vulncheck_sdk.StatusFilter()] # List[StatusFilter] | The statuses to list, sent as one comma-separated value (`status=affected,fixed`); `affected` and `under_investigation` by default; `all` for everything. (optional)
    entitlements = ['entitlements_example'] # List[str] | As `GET /package`' `entitlements`, sent as one comma-separated value. (optional)
    binary = True # bool | `true` for one row per binary package instead of per source package (distros). (optional)
    cursor = 'cursor_example' # str | Opaque cursor from `_meta.next_cursor`. (optional)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # Every package a vulnerability affects, across all ecosystems
        api_response = api_instance.list_vulnerability_packages_v4(id, ecosystem=ecosystem, release=release, status=status, entitlements=entitlements, binary=binary, cursor=cursor, limit=limit)
        print("The response of VulnerabilitiesApi->list_vulnerability_packages_v4:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling VulnerabilitiesApi->list_vulnerability_packages_v4: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| A CVE id, in either case; anything else is a &#x60;400&#x60;. | 
 **ecosystem** | [**List[EcosystemId]**](EcosystemId.md)| The ecosystems to search, as catalog ids (&#x60;GET /package/ecosystem&#x60;) sent as one comma-separated value (&#x60;ecosystem&#x3D;ubuntu,debian&#x60;); every one asked for is reported in &#x60;_meta.coverage&#x60;, covered or not. Any other value is a &#x60;400&#x60;. | [optional] 
 **release** | **str**| A distro release, spelled as the ecosystem&#39;s catalog entry lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On the package lookup it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | [optional] 
 **status** | [**List[StatusFilter]**](StatusFilter.md)| The statuses to list, sent as one comma-separated value (&#x60;status&#x3D;affected,fixed&#x60;); &#x60;affected&#x60; and &#x60;under_investigation&#x60; by default; &#x60;all&#x60; for everything. | [optional] 
 **entitlements** | [**List[str]**](str.md)| As &#x60;GET /package&#x60;&#39; &#x60;entitlements&#x60;, sent as one comma-separated value. | [optional] 
 **binary** | **bool**| &#x60;true&#x60; for one row per binary package instead of per source package (distros). | [optional] 
 **cursor** | **str**| Opaque cursor from &#x60;_meta.next_cursor&#x60;. | [optional] 
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**ReverseLookupResponse**](ReverseLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of affected package versions. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |
**404** | No vulnerability with that ID or alias is indexed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

