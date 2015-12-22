
## Issue Summary


## Proposed

* Create new "observable" package/namespace
* Create new cyboxObservationType class in "observable" package/namespace as specialization of both IDableConstructType and CYBOX:cybox_core:ObservableType.


## Proposed Model


![](https://github.com/StrategicCTI/stix-2.0/raw/master/Observable-centric.jpg)


## Examples

Example #1: simple observation of a file with a particular hash

### JSON Schema Serialization snippets

Example #1:

```json
{
	"id": "example:obj-fa7de07b-ee02-4773-8cac-fa7161a7f998",
	"type": "file-object-observation",
	"timestamp": { "value" : "2015-12-21T22:45:12.000000+00:00" },
	"title": "Suspicious File",
	"hashes": [
		{
			"type": "md5",
			"hash_value": "3773a88f65a5e780c8dff9cdc3a056f3",
		}
	]
}
```

### JSON Serialization example snippets


## Open Questions