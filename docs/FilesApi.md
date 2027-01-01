# vulncheck_sdk.FilesApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batch_files_v4**](FilesApi.md#batch_files_v4) | **POST** /v4/package/file/batch | Up to 10,000 file hashes in one request
[**get_files_v4**](FilesApi.md#get_files_v4) | **GET** /v4/package/file | File records by hash, by purl, or by CVE


# **batch_files_v4**
> FileBatchResponse batch_files_v4(file_batch_request)

Up to 10,000 file hashes in one request

A keyed lookup, so cost is flat. Values are hex and case-insensitive; mixed algorithms are allowed. Misses are listed in `_meta.unmatched[]` so a scanning harness can count unknowns.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.file_batch_request import FileBatchRequest
from vulncheck_sdk.models.file_batch_response import FileBatchResponse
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
    api_instance = vulncheck_sdk.FilesApi(api_client)
    file_batch_request = vulncheck_sdk.FileBatchRequest() # FileBatchRequest | 

    try:
        # Up to 10,000 file hashes in one request
        api_response = api_instance.batch_files_v4(file_batch_request)
        print("The response of FilesApi->batch_files_v4:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilesApi->batch_files_v4: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_batch_request** | [**FileBatchRequest**](FileBatchRequest.md)|  | 

### Return type

[**FileBatchResponse**](FileBatchResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matched file records. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_files_v4**
> FileLookupResponse get_files_v4(hash=hash, algorithm=algorithm, purl=purl, tier=tier, cve=cve, ecosystem=ecosystem, cursor=cursor, limit=limit)

File records by hash, by purl, or by CVE

Three modes on one path:

* `hash=` – one file record: the package versions that ship this file, each with its path, the vulnerabilities the file evidences, and the evidence explaining why. This is the "deep scan" a from-source distro builder runs over every extracted file.
* `purl=` – every file record whose `matches[]` include that package version: the inventory question. One package version's files fit in one answer; it is not paginated.
* `cve=` alone – every file record that evidences the CVE, a page at a time in `git_blob_sha1` order: `limit` records (100 by default, 1,000 at most), then `cursor=` from `_meta.next_cursor` until it is absent. `_meta.limit` is present only in this mode.

`hash` and `purl` are mutually exclusive. `cve` and `ecosystem` also narrow a lookup by hash or purl: a record keeps only the matches that name the CVE, or sit in the ecosystem, and is left out when none do; a kept match keeps every vulnerability it evidences. `cursor` and `limit` belong to the `cve=` mode and are refused on a lookup. The dataset is rebuilt whole, so there is no per-record `updated_since`: `_meta.dataset.generated_at` dates the whole of it.

The algorithm is inferred from length (32 hex MD5, 40 SHA-1, 64 SHA-256, 128 SHA-512); plain SHA-1 and Git blob SHA-1 cannot be told apart, so both columns are searched and the record says which matched.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.ecosystem_id import EcosystemId
from vulncheck_sdk.models.file_lookup_response import FileLookupResponse
from vulncheck_sdk.models.hash_algorithm import HashAlgorithm
from vulncheck_sdk.models.tier_filter import TierFilter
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
    api_instance = vulncheck_sdk.FilesApi(api_client)
    hash = 'hash_example' # str | A hex digest. Algorithm inferred from length unless `algorithm` is given. Case-insensitive. (optional)
    algorithm = vulncheck_sdk.HashAlgorithm() # HashAlgorithm | Override the length-based inference; must fit the digest's length, else `400`. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. (optional)
    purl = 'purl_example' # str | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in `_meta.query`. Two qualifiers are read on a distro purl, `distro=` (the release, spelled `<distro>-<number>` as `debian-12` or `rhel-9.2`; a codename names no release. A version that carries a release tail, `~deb12u1`, `.el9`, `.fc35`, is placed by the tail, so a `distro=` naming another release, or none, is ignored and listed in `_meta.query.ignored_qualifiers`; the conformance table says when the qualifier is needed) and `upstream=` (the source package a binary was built from). On an rpm purl `epoch=` is read too and folded into the compared version (`epoch=1` on `3.0.7-27.el9` compares as `1:3.0.7-27.el9`; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in `_meta.query.ignored_qualifiers`. (optional)
    tier = [vulncheck_sdk.TierFilter()] # List[TierFilter] | The evidence tiers to read (see `TierFilter`), sent as one comma-separated value (`tier=fix-commit,version-diff`); `fix-commit` and `distro-patch` by default; `all` for every tier. `_meta.tiers` echoes what was read. (optional)
    cve = 'cve_example' # str | Alone, the CVE to browse; with `hash` or `purl`, keep only the matches naming it. Case-insensitive. (optional)
    ecosystem = vulncheck_sdk.EcosystemId() # EcosystemId | Keep only the matches in this ecosystem, one of `_meta.dataset.ecosystems`; any other is a `400`. (optional)
    cursor = 'cursor_example' # str | Opaque cursor from `_meta.next_cursor`. (optional)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # File records by hash, by purl, or by CVE
        api_response = api_instance.get_files_v4(hash=hash, algorithm=algorithm, purl=purl, tier=tier, cve=cve, ecosystem=ecosystem, cursor=cursor, limit=limit)
        print("The response of FilesApi->get_files_v4:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilesApi->get_files_v4: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **str**| A hex digest. Algorithm inferred from length unless &#x60;algorithm&#x60; is given. Case-insensitive. | [optional] 
 **algorithm** | [**HashAlgorithm**](.md)| Override the length-based inference; must fit the digest&#39;s length, else &#x60;400&#x60;. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. | [optional] 
 **purl** | **str**| A versioned Package URL. Canonicalized before matching; the canonical form is echoed in &#x60;_meta.query&#x60;. Two qualifiers are read on a distro purl, &#x60;distro&#x3D;&#x60; (the release, spelled &#x60;&lt;distro&gt;-&lt;number&gt;&#x60; as &#x60;debian-12&#x60; or &#x60;rhel-9.2&#x60;; a codename names no release. A version that carries a release tail, &#x60;~deb12u1&#x60;, &#x60;.el9&#x60;, &#x60;.fc35&#x60;, is placed by the tail, so a &#x60;distro&#x3D;&#x60; naming another release, or none, is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;; the conformance table says when the qualifier is needed) and &#x60;upstream&#x3D;&#x60; (the source package a binary was built from). On an rpm purl &#x60;epoch&#x3D;&#x60; is read too and folded into the compared version (&#x60;epoch&#x3D;1&#x60; on &#x60;3.0.7-27.el9&#x60; compares as &#x60;1:3.0.7-27.el9&#x60;; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;. | [optional] 
 **tier** | [**List[TierFilter]**](TierFilter.md)| The evidence tiers to read (see &#x60;TierFilter&#x60;), sent as one comma-separated value (&#x60;tier&#x3D;fix-commit,version-diff&#x60;); &#x60;fix-commit&#x60; and &#x60;distro-patch&#x60; by default; &#x60;all&#x60; for every tier. &#x60;_meta.tiers&#x60; echoes what was read. | [optional] 
 **cve** | **str**| Alone, the CVE to browse; with &#x60;hash&#x60; or &#x60;purl&#x60;, keep only the matches naming it. Case-insensitive. | [optional] 
 **ecosystem** | [**EcosystemId**](.md)| Keep only the matches in this ecosystem, one of &#x60;_meta.dataset.ecosystems&#x60;; any other is a &#x60;400&#x60;. | [optional] 
 **cursor** | **str**| Opaque cursor from &#x60;_meta.next_cursor&#x60;. | [optional] 
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**FileLookupResponse**](FileLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | File records; in the &#x60;cve&#x3D;&#x60; mode, one page of them. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

