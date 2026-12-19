# vulncheck_sdk.ServiceApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_open_api**](ServiceApi.md#get_open_api) | **GET** /package-intel/v1/openapi.json | This document
[**get_status**](ServiceApi.md#get_status) | **GET** /package-intel/v1/status | Product health


# **get_open_api**
> object get_open_api()

This document

The product's own spec; source for the SDK, CLI, MCP server and docs.

### Example


```python
import vulncheck_sdk
from vulncheck_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.vulncheck.com
# See configuration.py for a list of all supported configuration parameters.
configuration = vulncheck_sdk.Configuration(
    host = "https://api.vulncheck.com"
)


# Enter a context with an instance of the API client
with vulncheck_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = vulncheck_sdk.ServiceApi(api_client)

    try:
        # This document
        api_response = api_instance.get_open_api()
        print("The response of ServiceApi->get_open_api:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceApi->get_open_api: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The OpenAPI document. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_status**
> GetStatus200Response get_status()

Product health

Separate from the platform `/status`, so a dataset problem shows here and not as "the API is down". One row per catalog ecosystem plus `files`. A row is `planned` when nothing produces its dataset yet (`centos`, which purls name but no range writer exists for), `missing` when the dataset holds nothing, `unknown` when it holds data but no publication time (a feed nobody runs looks like this), `stale` when it was last published more than seven days ago, else `ok`. A row that is loaded but cannot answer one of its modes keeps its status and names the mode in `unavailable_modes` (`cve` on `files` when the dataset was loaded by a tool that predates the CVE index, so `GET /files?cve=` answers `503` until it is loaded again with the current tool). An ecosystem row carries `backup_published`, when the copy `GET /ecosystems/{eco}/backup` signs was generated, absent when none is published; the row's status measures the live dataset, never the copy. The product is `down` when the catalog cannot be read or no dataset is `ok` (a `503`), `degraded` when any counted row is not `ok`, has an unavailable mode, or is late for its backup (a copy older than seven days, or none while the catalog row says `features.browse: true`; still a `200`, so a probe does not flap on one ecosystem), else `ok`; a `planned` row is listed, not counted. `degraded_by` says why: the rows that are counted and not `ok`, have an unavailable mode or are late for their backup, or `catalog` when the catalog could not be read, and `[]` when the product is `ok`. A row listed there that is `ok` with no `unavailable_modes` is late for its backup.


### Example


```python
import vulncheck_sdk
from vulncheck_sdk.models.get_status200_response import GetStatus200Response
from vulncheck_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.vulncheck.com
# See configuration.py for a list of all supported configuration parameters.
configuration = vulncheck_sdk.Configuration(
    host = "https://api.vulncheck.com"
)


# Enter a context with an instance of the API client
with vulncheck_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = vulncheck_sdk.ServiceApi(api_client)

    try:
        # Product health
        api_response = api_instance.get_status()
        print("The response of ServiceApi->get_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceApi->get_status: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetStatus200Response**](GetStatus200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Healthy or degraded. |  -  |
**503** | The product is down; the body still lists every dataset. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

