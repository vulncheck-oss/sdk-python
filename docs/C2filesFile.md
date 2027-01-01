# C2filesFile

c2files.File

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cve** | **List[str]** | CVE lists the CVEs the attack was matched to | [optional] 
**downloaded_at** | **str** | DownloadedAt is when the file was downloaded from source_url | [optional] 
**error** | **str** | Error is set in place of the link when the file can&#39;t be served: \&quot;file unavailable\&quot; | [optional] 
**md5** | **str** | MD5 is the hex MD5 of the file | [optional] 
**mime_type** | **str** | MIMEType is the file&#39;s type as given by the attacker&#39;s server, which can be wrong | [optional] 
**sha1** | **str** | SHA1 is the hex SHA-1 of the file | [optional] 
**sha256** | **str** | SHA256 is the hex SHA-256 of the file | [optional] 
**size** | **int** | Size is the file&#39;s size in bytes | [optional] 
**source_url** | **str** | SourceURL is the attacker&#39;s link the file was downloaded from | [optional] 
**url** | **str** | URL downloads the file until the download&#39;s expires_at | [optional] 

## Example

```python
from vulncheck_sdk.models.c2files_file import C2filesFile

# TODO update the JSON string below
json = "{}"
# create an instance of C2filesFile from a JSON string
c2files_file_instance = C2filesFile.from_json(json)
# print the JSON string representation of the object
print(C2filesFile.to_json())

# convert the object into a dict
c2files_file_dict = c2files_file_instance.to_dict()
# create an instance of C2filesFile from a dict
c2files_file_from_dict = C2filesFile.from_dict(c2files_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


