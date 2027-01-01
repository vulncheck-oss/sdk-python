# vulncheck_sdk.BackupApi

All URIs are relative to *https://api.vulncheck.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**v4_get_backup_by_name**](BackupApi.md#v4_get_backup_by_name) | **GET** /v4/backup/{index} | Get backup by feed name
[**v4_list_backups**](BackupApi.md#v4_list_backups) | **GET** /v4/backup | List available backups


# **v4_get_backup_by_name**
> BackupBackupResponse v4_get_backup_by_name(index)

Get backup by feed name

Validates the feed, generates a fresh backup zip if the source parquet is newer, and returns a pre-signed download URL
{eco}-packages (for example npm-packages, debian-packages) is the Package Intelligence backup of that ecosystem's package dataset, for a Package Intelligence subscription or trial: eco is the ecosystem's canonical id, spelled exactly (no alias, no other case).
It is resolved before the advisory feeds, so on v4 debian-packages is the Package Intelligence Debian dataset. available is false while the ecosystem has no published backup.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.backup_backup_response import BackupBackupResponse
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
    api_instance = vulncheck_sdk.BackupApi(api_client)
    index = 'index_example' # str | Feed name (e.g. 'vulncheck'), or {eco}-packages for a Package Intelligence backup (e.g. 'npm-packages')

    try:
        # Get backup by feed name
        api_response = api_instance.v4_get_backup_by_name(index)
        print("The response of BackupApi->v4_get_backup_by_name:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BackupApi->v4_get_backup_by_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **index** | **str**| Feed name (e.g. &#39;vulncheck&#39;), or {eco}-packages for a Package Intelligence backup (e.g. &#39;npm-packages&#39;) | 

### Return type

[**BackupBackupResponse**](BackupBackupResponse.md)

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
**404** | Not Found |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v4_list_backups**
> BackupListBackupsResponse v4_list_backups(view=view)

List available backups

Returns the list of advisory feeds for which a backup can be requested, each with its name, a short title and an href.
With view=full, each feed also carries description, its prose description.
With a Package Intelligence subscription or trial, the list also has a {eco}-packages backup for every ecosystem the Package Intelligence browse covers (for example npm-packages, debian-packages), after the advisory feeds: the offline copy of that ecosystem's package dataset, with a title and no description in either view.
A caller with Package Intelligence but not the v4 advisory subscription gets only the {eco}-packages backups.

### Example

* Api Key Authentication (Bearer):

```python
import vulncheck_sdk
from vulncheck_sdk.models.backup_list_backups_response import BackupListBackupsResponse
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
    api_instance = vulncheck_sdk.BackupApi(api_client)
    view = 'basic' # str | basic (default) lists each feed's name, title and href; full adds description, the feed's prose description (optional) (default to 'basic')

    try:
        # List available backups
        api_response = api_instance.v4_list_backups(view=view)
        print("The response of BackupApi->v4_list_backups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BackupApi->v4_list_backups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **view** | **str**| basic (default) lists each feed&#39;s name, title and href; full adds description, the feed&#39;s prose description | [optional] [default to &#39;basic&#39;]

### Return type

[**BackupListBackupsResponse**](BackupListBackupsResponse.md)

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
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

