# vulncheck_sdk.EndpointsApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**backup_get**](EndpointsApi.md#backup_get) | **GET** /v3/backup | Return a list of indexes with backup and endpoint links
[**backup_index_get**](EndpointsApi.md#backup_index_get) | **GET** /v3/backup/{index} | Retrieve a list of backups by index
[**c2_files_event_id_get**](EndpointsApi.md#c2_files_event_id_get) | **GET** /v3/c2-files/{event_id} | Download the C2 files of a canary alert
[**cpe_get**](EndpointsApi.md#cpe_get) | **GET** /v3/cpe | Return CVE &#39;s associated with a specific NIST CPE
[**entitlements_get**](EndpointsApi.md#entitlements_get) | **GET** /v3/entitlements | Retrieve user entitlements
[**index_get**](EndpointsApi.md#index_get) | **GET** /v3/index | Return a list of available indexes with endpoint links
[**openapi_get**](EndpointsApi.md#openapi_get) | **GET** /v3/openapi | Return OpenAPI specification
[**pcap_event_id_get**](EndpointsApi.md#pcap_event_id_get) | **GET** /v3/pcap/{event_id} | Download the packet capture of a canary alert
[**pdns_vulncheck_c2_get**](EndpointsApi.md#pdns_vulncheck_c2_get) | **GET** /v3/pdns/vulncheck-c2 | Retrieve a list of C2 Hostnames
[**purl_get**](EndpointsApi.md#purl_get) | **GET** /v3/purl | Request vulnerabilities related to a PURL
[**purls_post**](EndpointsApi.md#purls_post) | **POST** /v3/purls | Request vulnerabilities related to a list of PURLs
[**rules_initial_access_type_get**](EndpointsApi.md#rules_initial_access_type_get) | **GET** /v3/rules/initial-access/{type} | Retrieve set of initial-access detection rules
[**search_cpe_get**](EndpointsApi.md#search_cpe_get) | **GET** /v3/search/cpe | Return CPEs and associated CPEs by searching CPE fields
[**search_cve_get**](EndpointsApi.md#search_cve_get) | **GET** /v3/search/cve | Search all indices for a CVE
[**tags_vulncheck_c2_get**](EndpointsApi.md#tags_vulncheck_c2_get) | **GET** /v3/tags/vulncheck-c2 | Retrieve a list of C2 IP addresses
[**target_intel_rescan_get**](EndpointsApi.md#target_intel_rescan_get) | **GET** /v3/target-intel/rescan | List your organization&#39;s Target Intelligence rescan requests
[**target_intel_rescan_id_get**](EndpointsApi.md#target_intel_rescan_id_get) | **GET** /v3/target-intel/rescan/{id} | Report the status of a Target Intelligence rescan request
[**target_intel_rescan_post**](EndpointsApi.md#target_intel_rescan_post) | **POST** /v3/target-intel/rescan | Request a rescan of Target Intelligence targets


# **backup_get**
> RenderResponseArrayParamsIndexBackupList backup_get(view=view)

Return a list of indexes with backup and endpoint links

Return a list of indexes with backup and endpoint links that the user has access to.
Each index has a name, a short title and an href. With view=full, description is the index's prose description: what one record is, where the data comes from and what is in it.
With view=basic, description repeats the title for existing callers; it is deprecated there, so read title instead.
Any other query parameter, or any other view, is rejected with 400.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_array_params_index_backup_list import RenderResponseArrayParamsIndexBackupList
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    view = 'basic' # str | basic (default) lists each index's name, title and href; full adds description, the index's prose description (optional) (default to 'basic')

    try:
        # Return a list of indexes with backup and endpoint links
        api_response = api_instance.backup_get(view=view)
        print("The response of EndpointsApi->backup_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->backup_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **view** | **str**| basic (default) lists each index&#39;s name, title and href; full adds description, the index&#39;s prose description | [optional] [default to &#39;basic&#39;]

### Return type

[**RenderResponseArrayParamsIndexBackupList**](RenderResponseArrayParamsIndexBackupList.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **backup_index_get**
> RenderResponseWithMetadataV3controllersBackupResponseDataV3controllersBackupResponseMetadata backup_index_get(index)

Retrieve a list of backups by index

Retrieve a list of VulnCheck backups by index

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_v3controllers_backup_response_data_v3controllers_backup_response_metadata import RenderResponseWithMetadataV3controllersBackupResponseDataV3controllersBackupResponseMetadata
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    index = 'index_example' # str | Name of an exploit, vulnerability, or advisory index

    try:
        # Retrieve a list of backups by index
        api_response = api_instance.backup_index_get(index)
        print("The response of EndpointsApi->backup_index_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->backup_index_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index** | **str**| Name of an exploit, vulnerability, or advisory index | 

### Return type

[**RenderResponseWithMetadataV3controllersBackupResponseDataV3controllersBackupResponseMetadata**](RenderResponseWithMetadataV3controllersBackupResponseDataV3controllersBackupResponseMetadata.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **c2_files_event_id_get**
> RenderResponseC2filesDownload c2_files_event_id_get(event_id)

Download the C2 files of a canary alert

Returns the files that the attack in the canary alert with this event_id tried to download, the event_id of a vulncheck-canaries record. Each file has its metadata, the attacker's link it came from and a signed download link that works for 15 minutes, until expires_at. The files are kept exactly as the attacker served them and can be live malware: handle them with care. A file that can't be served has an error in place of its link, and the other files are still returned. An alert whose attack linked to no file, or whose files could not be saved, answers 404. Requires the Canary Intelligence subscription; trials are not eligible.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_c2files_download import RenderResponseC2filesDownload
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    event_id = 'event_id_example' # str | event_id of a vulncheck-canaries record

    try:
        # Download the C2 files of a canary alert
        api_response = api_instance.c2_files_event_id_get(event_id)
        print("The response of EndpointsApi->c2_files_event_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->c2_files_event_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**| event_id of a vulncheck-canaries record | 

### Return type

[**RenderResponseC2filesDownload**](RenderResponseC2filesDownload.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cpe_get**
> RenderResponseWithMetadataArrayStringV3controllersResponseMetadata cpe_get(cpe, is_vulnerable=is_vulnerable)

Return CVE 's associated with a specific NIST CPE

Based on the specified CPE (Common Platform Enumeration) URI string, this endpoint will return a list of vulnerabilities that are related to the package. We support v2.2 and v2.3

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_array_string_v3controllers_response_metadata import RenderResponseWithMetadataArrayStringV3controllersResponseMetadata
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    cpe = 'cpe_example' # str | CPE designation to lookup
    is_vulnerable = 'is_vulnerable_example' # str | Filter by vulnerability status (true/false). Defaults to false if not provided. (optional)

    try:
        # Return CVE 's associated with a specific NIST CPE
        api_response = api_instance.cpe_get(cpe, is_vulnerable=is_vulnerable)
        print("The response of EndpointsApi->cpe_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->cpe_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cpe** | **str**| CPE designation to lookup | 
 **is_vulnerable** | **str**| Filter by vulnerability status (true/false). Defaults to false if not provided. | [optional] 

### Return type

[**RenderResponseWithMetadataArrayStringV3controllersResponseMetadata**](RenderResponseWithMetadataArrayStringV3controllersResponseMetadata.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **entitlements_get**
> ModelsEntitlements entitlements_get()

Retrieve user entitlements

Retrieve entitlements for the current user

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.models_entitlements import ModelsEntitlements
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)

    try:
        # Retrieve user entitlements
        api_response = api_instance.entitlements_get()
        print("The response of EndpointsApi->entitlements_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->entitlements_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ModelsEntitlements**](ModelsEntitlements.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **index_get**
> RenderResponseArrayParamsIndexList index_get(view=view)

Return a list of available indexes with endpoint links

Return a list of available indexes with endpoint links that the user has access to.
Each index has a name, a short title and an href. With view=full, description is the index's prose description: what one record is, where the data comes from and what is in it.
With view=basic, description repeats the title for existing callers; it is deprecated there, so read title instead.
Any other query parameter, or any other view, is rejected with 400.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_array_params_index_list import RenderResponseArrayParamsIndexList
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    view = 'basic' # str | basic (default) lists each index's name, title and href; full adds description, the index's prose description (optional) (default to 'basic')

    try:
        # Return a list of available indexes with endpoint links
        api_response = api_instance.index_get(view=view)
        print("The response of EndpointsApi->index_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->index_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **view** | **str**| basic (default) lists each index&#39;s name, title and href; full adds description, the index&#39;s prose description | [optional] [default to &#39;basic&#39;]

### Return type

[**RenderResponseArrayParamsIndexList**](RenderResponseArrayParamsIndexList.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **openapi_get**
> Dict[str, Optional[object]] openapi_get()

Return OpenAPI specification

Return the VulnCheck API (v3) OpenAPI specification

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)

    try:
        # Return OpenAPI specification
        api_response = api_instance.openapi_get()
        print("The response of EndpointsApi->openapi_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->openapi_get: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, Optional[object]]**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pcap_event_id_get**
> RenderResponsePcapDownload pcap_event_id_get(event_id, format=format)

Download the packet capture of a canary alert

Returns signed download links to the packet capture (PCAP) of the canary alert with this event_id, the event_id of a vulncheck-canaries record. The canary's own addresses are redacted from the files. Each link works for 15 minutes, until expires_at. By default both the pcap and the pcapng file are returned; format picks one. A file that can't be served has an error in place of its link, and the other file is still returned. Requires the Canary Intelligence subscription; trials are not eligible.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_pcap_download import RenderResponsePcapDownload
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    event_id = 'event_id_example' # str | event_id of a vulncheck-canaries record
    format = 'both' # str | which files to return (optional) (default to 'both')

    try:
        # Download the packet capture of a canary alert
        api_response = api_instance.pcap_event_id_get(event_id, format=format)
        print("The response of EndpointsApi->pcap_event_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->pcap_event_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_id** | **str**| event_id of a vulncheck-canaries record | 
 **format** | **str**| which files to return | [optional] [default to &#39;both&#39;]

### Return type

[**RenderResponsePcapDownload**](RenderResponsePcapDownload.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pdns_vulncheck_c2_get**
> str pdns_vulncheck_c2_get(format=format)

Retrieve a list of C2 Hostnames

Retrieve a list of hostnames, identified as running Command & Control infrastructure.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    format = 'format_example' # str | Format of the Hostnames in the response (Defaults To: text) (optional)

    try:
        # Retrieve a list of C2 Hostnames
        api_response = api_instance.pdns_vulncheck_c2_get(format=format)
        print("The response of EndpointsApi->pdns_vulncheck_c2_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->pdns_vulncheck_c2_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format of the Hostnames in the response (Defaults To: text) | [optional] 

### Return type

**str**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **purl_get**
> RenderResponseWithMetadataV3controllersPurlResponseDataV3controllersPurlResponseMetadata purl_get(purl)

Request vulnerabilities related to a PURL

Based on the specified PURL, this endpoint will return a list of vulnerabilities that are related to the package. We currently support hex, golang, hackage, npm, and pypi

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_v3controllers_purl_response_data_v3controllers_purl_response_metadata import RenderResponseWithMetadataV3controllersPurlResponseDataV3controllersPurlResponseMetadata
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    purl = 'purl_example' # str | URL string used to identify and locate a software package

    try:
        # Request vulnerabilities related to a PURL
        api_response = api_instance.purl_get(purl)
        print("The response of EndpointsApi->purl_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->purl_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **purl** | **str**| URL string used to identify and locate a software package | 

### Return type

[**RenderResponseWithMetadataV3controllersPurlResponseDataV3controllersPurlResponseMetadata**](RenderResponseWithMetadataV3controllersPurlResponseDataV3controllersPurlResponseMetadata.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **purls_post**
> RenderResponseWithMetadataV3controllersPurlsResponseDataV3controllersPurlsResponseMetadata purls_post(request_body)

Request vulnerabilities related to a list of PURLs

Accepts a JSON array of PURLs in the request body and returns a list of vulnerabilities

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_v3controllers_purls_response_data_v3controllers_purls_response_metadata import RenderResponseWithMetadataV3controllersPurlsResponseDataV3controllersPurlsResponseMetadata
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    request_body = ['request_body_example'] # List[str] | PURL strings used to identify and locate software packages

    try:
        # Request vulnerabilities related to a list of PURLs
        api_response = api_instance.purls_post(request_body)
        print("The response of EndpointsApi->purls_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->purls_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_body** | [**List[str]**](str.md)| PURL strings used to identify and locate software packages | 

### Return type

[**RenderResponseWithMetadataV3controllersPurlsResponseDataV3controllersPurlsResponseMetadata**](RenderResponseWithMetadataV3controllersPurlsResponseDataV3controllersPurlsResponseMetadata.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rules_initial_access_type_get**
> str rules_initial_access_type_get(type)

Retrieve set of initial-access detection rules

Retrieve set of initial-access detection rules by type

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    type = 'type_example' # str | Type of ruleset to retrieve

    try:
        # Retrieve set of initial-access detection rules
        api_response = api_instance.rules_initial_access_type_get(type)
        print("The response of EndpointsApi->rules_initial_access_type_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->rules_initial_access_type_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **str**| Type of ruleset to retrieve | 

### Return type

**str**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_cpe_get**
> RenderResponseWithMetadataSearchResponsesPaginatePagination search_cpe_get(part=part, vendor=vendor, product=product, version=version, is_vulnerable=is_vulnerable)

Return CPEs and associated CPEs by searching CPE fields

Based on the specified CPE (Common Platform Enumeration) fields, this endpoint will return a list of matching CPEs and the related CVE vulnerabilities.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_search_responses_paginate_pagination import RenderResponseWithMetadataSearchResponsesPaginatePagination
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    part = '[a]pplication, [o]perating system, [h]ardware' # str | CPE part to lookup (optional)
    vendor = 'vendor_example' # str | CPE vendor to lookup (optional)
    product = 'product_example' # str | CPE product to lookup (optional)
    version = 'version_example' # str | CPE version to lookup (optional)
    is_vulnerable = 'is_vulnerable_example' # str | Filter by vulnerability status (true/false). Defaults to false if not provided. (optional)

    try:
        # Return CPEs and associated CPEs by searching CPE fields
        api_response = api_instance.search_cpe_get(part=part, vendor=vendor, product=product, version=version, is_vulnerable=is_vulnerable)
        print("The response of EndpointsApi->search_cpe_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->search_cpe_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **part** | **str**| CPE part to lookup | [optional] 
 **vendor** | **str**| CPE vendor to lookup | [optional] 
 **product** | **str**| CPE product to lookup | [optional] 
 **version** | **str**| CPE version to lookup | [optional] 
 **is_vulnerable** | **str**| Filter by vulnerability status (true/false). Defaults to false if not provided. | [optional] 

### Return type

[**RenderResponseWithMetadataSearchResponsesPaginatePagination**](RenderResponseWithMetadataSearchResponsesPaginatePagination.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_cve_get**
> RenderResponseWithMetadataArrayIndexCveSearchHitIndexCveSearchMeta search_cve_get(cve, page=page, limit=limit, cursor=cursor, start_cursor=start_cursor)

Search all indices for a CVE

Returns all records referencing the specified CVE across all accessible indices. Results are aggregated
from multiple data sources including advisories, exploits, threat intelligence, and vulnerability databases.
Metadata is returned in the _meta field.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_array_index_cve_search_hit_index_cve_search_meta import RenderResponseWithMetadataArrayIndexCveSearchHitIndexCveSearchMeta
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    cve = 'cve_example' # str | CVE ID to search for (e.g. CVE-2024-1234)
    page = 56 # int | Page number (default: 1, page mode only) (optional)
    limit = 56 # int | Maximum number of results per page (default: 500, max: 1000) (optional)
    cursor = 'cursor_example' # str | Continue cursor paging, or use an empty value to start cursor paging (optional)
    start_cursor = 'start_cursor_example' # str | Start cursor paging (optional)

    try:
        # Search all indices for a CVE
        api_response = api_instance.search_cve_get(cve, page=page, limit=limit, cursor=cursor, start_cursor=start_cursor)
        print("The response of EndpointsApi->search_cve_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->search_cve_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cve** | **str**| CVE ID to search for (e.g. CVE-2024-1234) | 
 **page** | **int**| Page number (default: 1, page mode only) | [optional] 
 **limit** | **int**| Maximum number of results per page (default: 500, max: 1000) | [optional] 
 **cursor** | **str**| Continue cursor paging, or use an empty value to start cursor paging | [optional] 
 **start_cursor** | **str**| Start cursor paging | [optional] 

### Return type

[**RenderResponseWithMetadataArrayIndexCveSearchHitIndexCveSearchMeta**](RenderResponseWithMetadataArrayIndexCveSearchHitIndexCveSearchMeta.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tags_vulncheck_c2_get**
> str tags_vulncheck_c2_get(format=format)

Retrieve a list of C2 IP addresses

Retrieve a list of IP addresses, identified as running Command & Control infrastructure

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    format = 'format_example' # str | Format of the IP Addresses in the response (Defaults To: text) (optional)

    try:
        # Retrieve a list of C2 IP addresses
        api_response = api_instance.tags_vulncheck_c2_get(format=format)
        print("The response of EndpointsApi->tags_vulncheck_c2_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->tags_vulncheck_c2_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format of the IP Addresses in the response (Defaults To: text) | [optional] 

### Return type

**str**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **target_intel_rescan_get**
> RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination target_intel_rescan_get(page=page, limit=limit)

List your organization's Target Intelligence rescan requests

Lists the rescan requests made by your organization, newest first, each with the status that GET /target-intel/rescan/{id} reports for it. Requires the Target Intel subscription; trials are not eligible.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_with_metadata_array_v3controllers_target_intel_rescan_status_response_paginate_pagination import RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    page = 56 # int | page number, from 1 (optional)
    limit = 100 # int | requests per page, 1 to 500 (optional) (default to 100)

    try:
        # List your organization's Target Intelligence rescan requests
        api_response = api_instance.target_intel_rescan_get(page=page, limit=limit)
        print("The response of EndpointsApi->target_intel_rescan_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->target_intel_rescan_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| page number, from 1 | [optional] 
 **limit** | **int**| requests per page, 1 to 500 | [optional] [default to 100]

### Return type

[**RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination**](RenderResponseWithMetadataArrayV3controllersTargetIntelRescanStatusResponsePaginatePagination.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **target_intel_rescan_id_get**
> RenderResponseV3controllersTargetIntelRescanStatusResponse target_intel_rescan_id_get(id)

Report the status of a Target Intelligence rescan request

Reports how far a rescan request made by your organization has got, worked out from the target-intel index: a target is completed once the index holds records carrying the request's id within it; it stays queued until then, becomes no_response once the wait window has passed with nothing in it answering, and stale once your organization has requested the same target again. The records themselves (the open ip:ports found) are paged from GET /index/target-intel?scan_id=<id>. Results reach the index with the daily export, so a completed scan can take more than a day to show. Requires the Target Intel subscription; trials are not eligible.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_v3controllers_target_intel_rescan_status_response import RenderResponseV3controllersTargetIntelRescanStatusResponse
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    id = 'id_example' # str | Rescan request id

    try:
        # Report the status of a Target Intelligence rescan request
        api_response = api_instance.target_intel_rescan_id_get(id)
        print("The response of EndpointsApi->target_intel_rescan_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->target_intel_rescan_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Rescan request id | 

### Return type

[**RenderResponseV3controllersTargetIntelRescanStatusResponse**](RenderResponseV3controllersTargetIntelRescanStatusResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**404** | Not Found |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **target_intel_rescan_post**
> RenderResponseV3controllersTargetIntelRescanResponse target_intel_rescan_post(target_intel_rescan_post_request)

Request a rescan of Target Intelligence targets

Queues fresh scans of up to 25 targets. Each target is a public IPv4 CIDR from /24 to /32 (a bare address means /32), a list of ports and a-b port ranges, and a transport (tcp or udp); UDP ports the scanner has no probe for are skipped. A single-address tcp target may also list up to 64 hostnames: each is grabbed on the address as a virtual host, sent as the TLS SNI and HTTP Host beside the plain grab. Limitation: those per-hostname results are scanned and stored but not yet exported to the target-intel index, so GET /index/target-intel?scan_id=<id> returns only the plain grab of a named target, and the target's status is completed on that row alone. A target may cover at most 16,776,960 ip:port pairs (a /24 on all ports), and a request at most 50,330,880 (three of them). Quota is counted in ip:port pairs; hostnames are free. The request is asynchronous and gets one id: rows produced by the rescan reach the target-intel index with the next daily export, with scan_id set to that id. Each target reports whether it was queued under this request, deduplicated (the same organization requested it, with the same hostnames, within the last 24 hours, and its scan_id names that earlier request) or ineligible. Requires the Target Intel subscription; trials are not eligible.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.render_response_v3controllers_target_intel_rescan_response import RenderResponseV3controllersTargetIntelRescanResponse
from vulncheck_sdk.models.target_intel_rescan_post_request import TargetIntelRescanPostRequest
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
    api_instance = vulncheck_sdk.EndpointsApi(api_client)
    target_intel_rescan_post_request = vulncheck_sdk.TargetIntelRescanPostRequest() # TargetIntelRescanPostRequest | Targets to rescan

    try:
        # Request a rescan of Target Intelligence targets
        api_response = api_instance.target_intel_rescan_post(target_intel_rescan_post_request)
        print("The response of EndpointsApi->target_intel_rescan_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EndpointsApi->target_intel_rescan_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **target_intel_rescan_post_request** | [**TargetIntelRescanPostRequest**](TargetIntelRescanPostRequest.md)| Targets to rescan | 

### Return type

[**RenderResponseV3controllersTargetIntelRescanResponse**](RenderResponseV3controllersTargetIntelRescanResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**402** | Payment Required |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

