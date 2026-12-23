# vulncheck_sdk.PackagesApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batch_packages**](PackagesApi.md#batch_packages) | **POST** /package-intel/v1/packages/batch | Up to 100 purls in one request
[**get_package**](PackagesApi.md#get_package) | **GET** /package-intel/v1/packages | One package version by purl or by artifact checksum


# **batch_packages**
> PackageBatchResponse batch_packages(package_batch_request)

Up to 100 purls in one request

Each purl is its own search, so purls cap at 100. `data[]` holds the matched records; `_meta.total_submitted`, `_meta.matched` and `_meta.unmatched[]` account for every input, so a caller never has to diff its input against the response.

One batch's answers hold at most 150,000 vulnerabilities in all; past that the batch is a `400` `batch_too_large`, and the caller sends fewer purls per request. An old Debian kernel image alone answers about 10,700.

A purl that cannot be read is a `400` for the batch and one outside the covered ecosystems a `422`, naming the purl, as on `GET /packages`; only a covered ecosystem's miss lands in `unmatched[]`. `hashes[]` are artifact checksums, up to 1,000, looked up as `GET /packages?hash=` does in one search per ecosystem; `algorithm` applies to all of them, else each is inferred from its length. A hash that is not a digest is a `400` for the batch. `data[]` holds the purls' records then the hashes'; `unmatched[]` the purls then the hashes, as submitted.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.package_batch_request import PackageBatchRequest
from vulncheck_sdk.models.package_batch_response import PackageBatchResponse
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
    api_instance = vulncheck_sdk.PackagesApi(api_client)
    package_batch_request = vulncheck_sdk.PackageBatchRequest() # PackageBatchRequest | 

    try:
        # Up to 100 purls in one request
        api_response = api_instance.batch_packages(package_batch_request)
        print("The response of PackagesApi->batch_packages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PackagesApi->batch_packages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **package_batch_request** | [**PackageBatchRequest**](PackageBatchRequest.md)|  | 

### Return type

[**PackageBatchResponse**](PackageBatchResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matched package versions. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |
**422** | The purl type or namespace, or the &#x60;eco&#x60; path segment, is not one VulnCheck covers. &#x60;errors[]&#x60; names it and points at &#x60;/ecosystems&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_package**
> PackageLookupResponse get_package(purl=purl, hash=hash, algorithm=algorithm, release=release, arch=arch, package_type=package_type, status=status, entitlements=entitlements)

One package version by purl or by artifact checksum

Exactly one of `purl` or `hash`, else `400`. By purl the record for that version. By hash the record whose `artifacts[]` carries that checksum, with the matching artifact flagged `matched: true`; the hash is searched across every language ecosystem at once, and `_meta.query` echoes the digest lowercased and the algorithm given or inferred from its length. A 64-character digest is searched as SHA-256 and BLAKE2b-256 unless `algorithm` names one. Which checksums a registry publishes varies (see `Hashes`), so a miss by hash says nothing about the version by purl.

Purls are canonicalized before matching and the canonical form is echoed in `_meta.query`: Go versions with or without the `v` prefix, PEP 503 names for PyPI, case-insensitive npm names, namespace aliases (`almalinux`, `cbl-mariner`, `rhel`), `#subpath` stripped, unknown qualifiers ignored and listed.

An empty result is never silent: `_meta.decided` says whether `data` holds the answer for this version, `_meta.match` how it was known (`exact`, a stored document; `package`, the package without this version as a document, which for a distro is still decided from its release's range statements and for a language ecosystem is not), and `_meta.coverage` whether the ecosystem and release are covered at all. Branch on `decided`: a clean result is `decided: true` with an empty `vulnerabilities[]`.


### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.hash_algorithm import HashAlgorithm
from vulncheck_sdk.models.package_lookup_response import PackageLookupResponse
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
    api_instance = vulncheck_sdk.PackagesApi(api_client)
    purl = 'purl_example' # str | A versioned Package URL. Canonicalized before matching; the canonical form is echoed in `_meta.query`. Two qualifiers are read on a distro purl, `distro=` (the release, spelled `<distro>-<number>` as `debian-12` or `rhel-9.2`; a codename names no release. A version that carries a release tail, `~deb12u1`, `.el9`, `.fc35`, is placed by the tail, so a `distro=` naming another release, or none, is ignored and listed in `_meta.query.ignored_qualifiers`; the conformance table says when the qualifier is needed) and `upstream=` (the source package a binary was built from). On an rpm purl `epoch=` is read too and folded into the compared version (`epoch=1` on `3.0.7-27.el9` compares as `1:3.0.7-27.el9`; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in `_meta.query.ignored_qualifiers`. (optional)
    hash = 'hash_example' # str | A hex digest. Algorithm inferred from length unless `algorithm` is given. Case-insensitive. (optional)
    algorithm = vulncheck_sdk.HashAlgorithm() # HashAlgorithm | Override the length-based inference; must fit the digest's length, else `400`. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. (optional)
    release = 'release_example' # str | A distro release, spelled as `GET /ecosystems/{eco}` lists it in `releases[].id` and as `ecosystem_detail.release` returns it: the number (`12`, `9`, `22.04`, `3.20`), `leap-15.6` for openSUSE Leap, `rolling` for a rolling distro. Codenames (`bookworm`) and dist tags (`el9`) are not releases; a value the ecosystem does not list is a `400` naming the accepted ones, never an empty page. On `/packages` it overrides the purl's `distro=` qualifier and version tail. (optional)
    arch = 'arch_example' # str | Narrow `artifacts[]` to one architecture. (optional)
    package_type = 'package_type_example' # str | Resolve the purl as a source or a binary package name when the ecosystem distinguishes them (Debian source versus Rocky binary). (optional)
    status = [vulncheck_sdk.StatusFilter()] # List[StatusFilter] | The statuses to include in `vulnerabilities[]` (see `VulnerabilityStatus`), sent as one comma-separated value (`status=affected,fixed`); `affected` and `under_investigation` by default; `fixed` for the CVEs a fix at or below this version resolves (a distro statement; a language row is always `affected`); `all` for everything. Any other value is a `400`. (optional)
    entitlements = ['entitlements_example'] # List[str] | The paid channels the caller can install from, sent as one comma-separated value (`entitlements=ubuntu-pro,freexian-elts`): a product (`ubuntu-pro`, every channel under it) or a channel id (`ubuntu-pro:esm-infra`, `ubuntu-pro:esm-apps`, `freexian-elts`), as `remediations[].entitlement` spells them; their fixes then count toward `fixed_version` and `upgrade[]`. The channel ids an ecosystem sells are `entitlements[]` on its `GET /ecosystems/{eco}` row; a product is the part before the colon. (optional)

    try:
        # One package version by purl or by artifact checksum
        api_response = api_instance.get_package(purl=purl, hash=hash, algorithm=algorithm, release=release, arch=arch, package_type=package_type, status=status, entitlements=entitlements)
        print("The response of PackagesApi->get_package:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PackagesApi->get_package: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **purl** | **str**| A versioned Package URL. Canonicalized before matching; the canonical form is echoed in &#x60;_meta.query&#x60;. Two qualifiers are read on a distro purl, &#x60;distro&#x3D;&#x60; (the release, spelled &#x60;&lt;distro&gt;-&lt;number&gt;&#x60; as &#x60;debian-12&#x60; or &#x60;rhel-9.2&#x60;; a codename names no release. A version that carries a release tail, &#x60;~deb12u1&#x60;, &#x60;.el9&#x60;, &#x60;.fc35&#x60;, is placed by the tail, so a &#x60;distro&#x3D;&#x60; naming another release, or none, is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;; the conformance table says when the qualifier is needed) and &#x60;upstream&#x3D;&#x60; (the source package a binary was built from). On an rpm purl &#x60;epoch&#x3D;&#x60; is read too and folded into the compared version (&#x60;epoch&#x3D;1&#x60; on &#x60;3.0.7-27.el9&#x60; compares as &#x60;1:3.0.7-27.el9&#x60;; a deb or apk epoch lives inside the version, so there the qualifier is not read). Every other qualifier is ignored and listed in &#x60;_meta.query.ignored_qualifiers&#x60;. | [optional] 
 **hash** | **str**| A hex digest. Algorithm inferred from length unless &#x60;algorithm&#x60; is given. Case-insensitive. | [optional] 
 **algorithm** | [**HashAlgorithm**](.md)| Override the length-based inference; must fit the digest&#39;s length, else &#x60;400&#x60;. SHA-256 and BLAKE2b-256 share a length; both are searched unless one is named here. | [optional] 
 **release** | **str**| A distro release, spelled as &#x60;GET /ecosystems/{eco}&#x60; lists it in &#x60;releases[].id&#x60; and as &#x60;ecosystem_detail.release&#x60; returns it: the number (&#x60;12&#x60;, &#x60;9&#x60;, &#x60;22.04&#x60;, &#x60;3.20&#x60;), &#x60;leap-15.6&#x60; for openSUSE Leap, &#x60;rolling&#x60; for a rolling distro. Codenames (&#x60;bookworm&#x60;) and dist tags (&#x60;el9&#x60;) are not releases; a value the ecosystem does not list is a &#x60;400&#x60; naming the accepted ones, never an empty page. On &#x60;/packages&#x60; it overrides the purl&#39;s &#x60;distro&#x3D;&#x60; qualifier and version tail. | [optional] 
 **arch** | **str**| Narrow &#x60;artifacts[]&#x60; to one architecture. | [optional] 
 **package_type** | **str**| Resolve the purl as a source or a binary package name when the ecosystem distinguishes them (Debian source versus Rocky binary). | [optional] 
 **status** | [**List[StatusFilter]**](StatusFilter.md)| The statuses to include in &#x60;vulnerabilities[]&#x60; (see &#x60;VulnerabilityStatus&#x60;), sent as one comma-separated value (&#x60;status&#x3D;affected,fixed&#x60;); &#x60;affected&#x60; and &#x60;under_investigation&#x60; by default; &#x60;fixed&#x60; for the CVEs a fix at or below this version resolves (a distro statement; a language row is always &#x60;affected&#x60;); &#x60;all&#x60; for everything. Any other value is a &#x60;400&#x60;. | [optional] 
 **entitlements** | [**List[str]**](str.md)| The paid channels the caller can install from, sent as one comma-separated value (&#x60;entitlements&#x3D;ubuntu-pro,freexian-elts&#x60;): a product (&#x60;ubuntu-pro&#x60;, every channel under it) or a channel id (&#x60;ubuntu-pro:esm-infra&#x60;, &#x60;ubuntu-pro:esm-apps&#x60;, &#x60;freexian-elts&#x60;), as &#x60;remediations[].entitlement&#x60; spells them; their fixes then count toward &#x60;fixed_version&#x60; and &#x60;upgrade[]&#x60;. The channel ids an ecosystem sells are &#x60;entitlements[]&#x60; on its &#x60;GET /ecosystems/{eco}&#x60; row; a product is the part before the colon. | [optional] 

### Return type

[**PackageLookupResponse**](PackageLookupResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The package-version records that answer, always an array: one when &#x60;_meta.decided&#x60; is true, none otherwise, with &#x60;_meta.match&#x60; saying how the version was known. |  -  |
**400** | Invalid parameters (for example both &#x60;purl&#x60; and &#x60;hash&#x60;, or a batch over its cap). |  -  |
**401** | Missing or invalid token. |  -  |
**402** | The token lacks the Package Intelligence entitlement. |  -  |
**422** | The purl type or namespace, or the &#x60;eco&#x60; path segment, is not one VulnCheck covers. &#x60;errors[]&#x60; names it and points at &#x60;/ecosystems&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

