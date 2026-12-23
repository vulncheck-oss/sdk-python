# BackupPart

One file of the copy, signed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_added** | **datetime** |  | 
**filename** | **str** |  | 
**name** | **str** |  | 
**sha256** | **str** |  | 
**url** | **str** | Signed and expires at URLExpires. | 
**url_cloudfront** | **str** |  | [optional] 
**url_expires** | **datetime** |  | 

## Example

```python
from vulncheck_sdk.models.backup_part import BackupPart

# TODO update the JSON string below
json = "{}"
# create an instance of BackupPart from a JSON string
backup_part_instance = BackupPart.from_json(json)
# print the JSON string representation of the object
print(BackupPart.to_json())

# convert the object into a dict
backup_part_dict = backup_part_instance.to_dict()
# create an instance of BackupPart from a dict
backup_part_from_dict = BackupPart.from_dict(backup_part_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


