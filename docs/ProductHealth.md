# ProductHealth

The product's one word: down when the catalog cannot be read or no dataset is ok (a 503), degraded when a dataset that is counted is not ok (still a 200, so a probe does not flap on one ecosystem), else ok. A planned row is listed, not counted.

## Enum

* `PRODUCTHEALTH_OK` (value: `'ok'`)

* `PRODUCTHEALTH_DEGRADED` (value: `'degraded'`)

* `PRODUCTHEALTH_DOWN` (value: `'down'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


