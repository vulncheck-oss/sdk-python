# DatasetHealth

One dataset's row: planned when nothing produces the dataset yet (listed so the ecosystem is known, not counted), missing when it holds nothing, unknown when it holds data but no publication time (a feed nobody runs looks like this), stale when it was last published more than seven days (StaleAfter) ago, else ok. The values are a closed set within v1: a dataset that is loaded and fresh but cannot answer one of its modes stays ok and names the mode in UnavailableModes instead.

## Enum

* `DATASETHEALTH_OK` (value: `'ok'`)

* `DATASETHEALTH_STALE` (value: `'stale'`)

* `DATASETHEALTH_MISSING` (value: `'missing'`)

* `DATASETHEALTH_UNKNOWN` (value: `'unknown'`)

* `DATASETHEALTH_PLANNED` (value: `'planned'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


