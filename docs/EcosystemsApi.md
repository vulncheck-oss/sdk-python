# vulncheck_sdk.EcosystemsApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**browse_packages**](EcosystemsApi.md#browse_packages) | **GET** /package-intel/v1/ecosystems/{eco}/packages | Walk one ecosystem&#39;s dataset, the stored documents raw
[**get_ecosystem**](EcosystemsApi.md#get_ecosystem) | **GET** /package-intel/v1/ecosystems/{eco} | One ecosystem in full
[**get_ecosystem_backup**](EcosystemsApi.md#get_ecosystem_backup) | **GET** /package-intel/v1/ecosystems/{eco}/backup | The signed offline copy of one dataset
[**list_ecosystems**](EcosystemsApi.md#list_ecosystems) | **GET** /package-intel/v1/ecosystems | List covered ecosystems with their features and freshness


# **browse_packages**
> BrowsePageResponse browse_packages(eco, cursor=cursor, limit=limit, name=name, namespace=namespace, cve=cve, release=release, arch=arch, updated_since=updated_since)

Walk one ecosystem's dataset, the stored documents raw

The raw dataset export, a page at a time: a cursor walk over the ecosystem's stored package documents exactly as the dataset stores them (`StoredPackage`, the vulncheck/feeds record), the same documents `GET /ecosystems/{eco}/backup` ships whole. This is not the lookup's canonical record and is not meant to be parsed as one: `purl` is a list of spellings, vulnerabilities are the stored `cves[]` and `vulnerabilities[]`, and there is no `reputation`. For a version's canonical record, call `GET /packages?purl=` with the document's first purl. `limit` up to 1,000, `_meta.next_cursor` to continue; absent once the walk is over. A page can hold fewer records than `limit` with `_meta.truncated: true` (more follow), or more than `limit`: records that sort equally are never split across pages, so a walk neither repeats nor skips. There is no `page=` parameter and no deep-offset ceiling to explain: anyone who wants everything takes the backup.

Filters narrow the walk: `name` (exact, case folded where the registry folds), `cve` (exact), `namespace` (language ecosystems: the purl namespace, such as a Maven group or an npm scope), `release` (OS ecosystems: a release id as `GET /ecosystems/{eco}` lists it, matched on the purl's `distro=` qualifier or, where the dataset's purls carry none, on the version's dist tag, so `release=9` finds Rocky's `.el9` builds; any other value is a `400` naming the accepted ones), `arch` (the purl's `arch=`), `updated_since`. An ecosystem the catalog lists with `features.browse: false` has no dataset to browse yet and answers `404`.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.browse_page_response import BrowsePageResponse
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
    api_instance = vulncheck_sdk.EcosystemsApi(api_client)
    eco = 'eco_example' # str | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.
    cursor = 'cursor_example' # str | Opaque cursor from `_meta.next_cursor`. (optional)
    limit = 100 # int |  (optional) (default to 100)
    name = 'name_example' # str | Exact package name after canonicalization. (optional)
    namespace = 'namespace_example' # str | Exact package namespace (Maven group, npm scope, Go module host path). Language ecosystems only. (optional)
    cve = 'cve_example' # str | Only records associated with this CVE. (optional)
    release = 'release_example' # str | A distro release, spelled as `GET /ecosystems/{eco}` lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On `/packages` it overrides the purl's `distro=` qualifier and version tail. (optional)
    arch = 'arch_example' # str | Narrow `artifacts[]` to one architecture. (optional)
    updated_since = '2013-10-20T19:20:30+01:00' # datetime | Only records updated at or after this time. (optional)

    try:
        # Walk one ecosystem's dataset, the stored documents raw
        api_response = api_instance.browse_packages(eco, cursor=cursor, limit=limit, name=name, namespace=namespace, cve=cve, release=release, arch=arch, updated_since=updated_since)
        print("The response of EcosystemsApi->browse_packages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcosystemsApi->browse_packages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **eco** | **str**| Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 
 **cursor** | **str**| Opaque cursor from &#x60;_meta.next_cursor&#x60;. | [optional] 
 **limit** | **int**|  | [optional] [default to 100]
 **name** | **str**| Exact package name after canonicalization. | [optional] 
 **namespace** | **str**| Exact package namespace (Maven group, npm scope, Go module host path). Language ecosystems only. | [optional] 
 **cve** | **str**| Only records associated with this CVE. | [optional] 
 **release** | **str**| A distro release, spelled as &#x60;GET /ecosystems/{eco}&#x60; lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On &#x60;/packages&#x60; it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | [optional] 
 **arch** | **str**| Narrow &#x60;artifacts[]&#x60; to one architecture. | [optional] 
 **updated_since** | **datetime**| Only records updated at or after this time. | [optional] 

### Return type

[**BrowsePageResponse**](BrowsePageResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of the dataset&#39;s stored documents, raw. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |
**404** | The ecosystem is in the catalog but has no dataset to browse yet (&#x60;features.browse&#x60; is false). |  -  |
**422** | The purl type or namespace, or the &#x60;eco&#x60; path segment, is not one VulnCheck covers. &#x60;errors[]&#x60; names it and points at &#x60;/ecosystems&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ecosystem**
> GetEcosystem200Response get_ecosystem(eco)

One ecosystem in full

The catalog row plus, for distros, the releases the range records cover. Any valid token; aliases (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …) resolve to the catalog id.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.get_ecosystem200_response import GetEcosystem200Response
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
    api_instance = vulncheck_sdk.EcosystemsApi(api_client)
    eco = 'eco_example' # str | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.

    try:
        # One ecosystem in full
        api_response = api_instance.get_ecosystem(eco)
        print("The response of EcosystemsApi->get_ecosystem:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcosystemsApi->get_ecosystem: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **eco** | **str**| Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 

### Return type

[**GetEcosystem200Response**](GetEcosystem200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The ecosystem. |  -  |
**401** | Missing or invalid token. |  -  |
**422** | The purl type or namespace, or the &#x60;eco&#x60; path segment, is not one VulnCheck covers. &#x60;errors[]&#x60; names it and points at &#x60;/ecosystems&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ecosystem_backup**
> BackupResponse get_ecosystem_backup(eco)

The signed offline copy of one dataset

The files of the ecosystem's published backup, signed: what the browse walks, as one `packages` part per file, with its checksum and when it was published. The URLs expire at `url_expires`; ask again for fresh ones. Signed the way `/v3/backup/{index}` signs, and the issuance is audited the same way. An ecosystem the catalog lists with `features.browse: false` has no dataset to copy yet and answers `404`, as does one whose copy is not published yet.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.backup_response import BackupResponse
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
    api_instance = vulncheck_sdk.EcosystemsApi(api_client)
    eco = 'eco_example' # str | Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (`almalinux`, `rhel`, `opensuse`, `cbl-mariner`, …), which resolves to the id. See `EcosystemId`; an unknown one is a `422` naming it, not a `400`.

    try:
        # The signed offline copy of one dataset
        api_response = api_instance.get_ecosystem_backup(eco)
        print("The response of EcosystemsApi->get_ecosystem_backup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcosystemsApi->get_ecosystem_backup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **eco** | **str**| Ecosystem id (the purl type for language ecosystems, the purl namespace for distros), or an alias of one (&#x60;almalinux&#x60;, &#x60;rhel&#x60;, &#x60;opensuse&#x60;, &#x60;cbl-mariner&#x60;, …), which resolves to the id. See &#x60;EcosystemId&#x60;; an unknown one is a &#x60;422&#x60; naming it, not a &#x60;400&#x60;. | 

### Return type

[**BackupResponse**](BackupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The backup. |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |
**404** | The ecosystem is in the catalog but has no published backup; &#x60;errors[]&#x60; says whether there is no dataset yet or no copy of it yet. |  -  |
**422** | The purl type or namespace, or the &#x60;eco&#x60; path segment, is not one VulnCheck covers. &#x60;errors[]&#x60; names it and points at &#x60;/ecosystems&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_ecosystems**
> ListEcosystems200Response list_ecosystems(kind=kind)

List covered ecosystems with their features and freshness

One row per ecosystem. Readable with any valid token, without the Package Intelligence role: unentitled callers get the catalog with `entitled: false` on every row. Discovery is marketing; data is product.

`package_count` and `last_published` are read from each ecosystem's index and refreshed every ten minutes. An ecosystem listed without data (`package_lookup: later`, no `package_count`) is in the catalog so a lookup against it answers `covered: false` rather than an error.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.ecosystem_kind import EcosystemKind
from vulncheck_sdk.models.list_ecosystems200_response import ListEcosystems200Response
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
    api_instance = vulncheck_sdk.EcosystemsApi(api_client)
    kind = vulncheck_sdk.EcosystemKind() # EcosystemKind |  (optional)

    try:
        # List covered ecosystems with their features and freshness
        api_response = api_instance.list_ecosystems(kind=kind)
        print("The response of EcosystemsApi->list_ecosystems:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcosystemsApi->list_ecosystems: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | [**EcosystemKind**](.md)|  | [optional] 

### Return type

[**ListEcosystems200Response**](ListEcosystems200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The catalog. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

