
## Issue Summary


## Proposed


## Proposed Model

Model for IndicatorType showing Sightings removed

![](https://github.com/StrategicCTI/stix-2.0/raw/master/Indicator-centric.jpg)

Model for new Sightings constructs

![](https://github.com/StrategicCTI/stix-2.0/raw/master/Sighting-centric.jpg)

## Examples

Example #1: simple +1 Quick Sighting

Example #2: simple +1 Quick Sighting with Source attribution

Example #3: simple Sighting

Example #4: simple sighting with simple associated Observation 


### JSON Schema Serialization snippets

Example #1:

```json
{
	"id": "example:sight-b686e902-3ee1-4d7e-a54f-448ccd741651",
	"type": "quick-sighting",
	"timestamp": {"value" : "2015-12-21T20:49:08.000000+00:00"},
	"to": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432"
}
```

Example #2:

```json
{
	"id": "example:sight-b686e902-3ee1-4d7e-a54f-448ccd741651",
	"type": "quick-sighting",
	"timestamp": {"value" : "2015-12-21T20:49:08.000000+00:00"},
	"to": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432"
}

{
	"id": "example:rel-9d0c539e-a874-42c7-a055-3e900b98724f",
	"type": "related-source",
	"timestamp": {"value" : "2015-12-21T19:59:12.000000+00:00"},
	"from": "example:sight-b686e902-3ee1-4d7e-a54f-448ccd741651",
	"to": "example:src-83dc6b53-ac3d-40e0-82ef-eab173c7ee1e",
	"relationship_nature": {
		"value": "Has Source"
	}
}
```

Example #3:

```json
{
	"id": "example:sight-cbc7d591-87f1-4765-a15e-c39e7b9d12ba",
	"type": "sighting",
	"timestamp": {"value" : "2015-12-21T20:49:08.000000+00:00"},
	"to": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"count": "2",
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
}

{
	"id": "example:rel-9d0c539e-a874-42c7-a055-3e900b98724f",
	"type": "related-source",
	"timestamp": {"value" : "2015-12-21T19:59:12.000000+00:00"},
	"from": "example:sight-cbc7d591-87f1-4765-a15e-c39e7b9d12ba",
	"to": "example:src-83dc6b53-ac3d-40e0-82ef-eab173c7ee1e",
	"relationship_nature": {
		"value": "Has Source"
	}
}
```

Example #4:

```json
{
	"id": "example:sight-cbc7d591-87f1-4765-a15e-c39e7b9d12ba",
	"type": "sighting",
	"timestamp": {"value" : "2015-12-21T20:49:08.000000+00:00"},
	"to": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"count": "2",
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
}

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

{
	"id": "example:rel-9d0c539e-a874-42c7-a055-3e900b98724f",
	"type": "related-observation",
	"timestamp": {"value" : "2015-12-21T19:59:12.000000+00:00"},
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
	},
	"from": "example:sight-cbc7d591-87f1-4765-a15e-c39e7b9d12ba",
	"to": "example:obj-fa7de07b-ee02-4773-8cac-fa7161a7f998",
	"relationship_nature": {
		"value": "Sighted As"
	}
}
```

### JSON Serialization example snippets


## Open Questions

* Should Sightings be able to point to IDable constructs other than Indicators?