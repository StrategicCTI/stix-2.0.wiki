
## Issue Summary


## Proposed

* Create a new AssertionType class within stixCommon that is a specialization of the [IDableConstructType class]() and currently has a single property "Confidence" of ConfidenceType [0..1].
* Create a new "relationship" package/namespace within the STIX model.
* Create a new abstract RelationshipBaseType class within the "relationship" package that is a specialization of AssertionType and has the following properties:
  * Is_Bidirectional : Boolean [1]
    * _this property specifies whether or not the assertion relationship should be interpreted in both directions_
  * Relationship_Nature : ControlledVocabularyStringType [0..1]
    * _this property allows characterization of the nature of the relationship being asserted (e.g., "AKA/Alias" between to Threat Actors)_
  * To : IdentifierType [1]
    * _this property asserts the identifier of the target construct instance for the asserted relationship_
  * From : IdentifierType [1]
    * _this property asserts the identifier of the source construct instance for the asserted relationship_
* Create new classes for each specific type of CTI relationship (e.g., "RelatedTTPType") within the "relationship" package as a specialization of RelationshipBaseType.

## Proposed Model

![](https://github.com/StrategicCTI/stix-2.0/raw/master/Relationship-centric.jpg)


## Examples

Example #1: simple TTP, simple Indicator, and simple Related_TTP relationship from the Indicator to the TTP

Example #2: simple indicator, simple Source, and simple Related_Source relationship from Indicator to Source with Relationship_Nature ="Has Source"

Example #3: simple Threat Actor, simple ttp, simple Related_TTP relationship from TA to TTP with Relationship_Nature = "Observed TTP"

use example from "Report refactoring" proposal

### JSON Schema Serialization snippets

Example #1:

```json
{
	"id": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"type": "malware-instance",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware"
}

{
	"id": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"type": "indicator",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware",
	"indicator_expression": "this would be an observable pattern for a particular file hash using the new CybOX patterning language under consideration",
	"indicator_type": [
		{
			"value": "File Hash Watchlist",
			"vocab": "indicator-type-vocab-1.1"			
		}
	]
}

{
	"id": "example:rel-fd81e9fb-5c3b-4922-9307-dd226079c00f",
	"type": "related-ttp",
	"timestamp": { "value" : "2015-12-21T19:59:12.000000+00:00" },
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
	},
	"from" : "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"to": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"relationship_nature": {
		"value": "Indicated TTP"
	}
}
```

Example #2:

```json
{
	"id": "example:src-83dc6b53-ac3d-40e0-82ef-eab173c7ee1e",
	"type": "source",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"name": "US-CERT"
}

{
	"id": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"type": "indicator",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware",
	"indicator_expression": "this would be an observable pattern for a particular file hash using the new CybOX patterning language under consideration",
	"indicator_type": [
		{
			"value": "File Hash Watchlist",
			"vocab": "indicator-type-vocab-1.1"			
		}
	]
}

{
	"id": "example:rel-9d0c539e-a874-42c7-a055-3e900b98724f",
	"type": "related-source",
	"timestamp": { "value" : "2015-12-21T19:59:12.000000+00:00" },
	"from": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
	"to": "example:src-83dc6b53-ac3d-40e0-82ef-eab173c7ee1e",
	"relationship_nature": {
		"value": "Has Source"
	}
}
```

Example #3:

```json
{
	"id": "example:ta-5971dd17-9930-45c9-9346-f33359fda030",
	"type": "threat-actor",
	"timestamp": {"value" : "2015-12-21T21:54:19.000000+00:00"},
	"name": "Black Vine"
}

{
	"id": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"type": "malware-instance",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware"
}

{
	"id": "example:rel-9d0c539e-a874-42c7-a055-3e900b98724f",
	"type": "related-ttp",
	"timestamp": { "value" : "2015-12-21T19:59:12.000000+00:00" },
	"confidence": {
		"value": {
			"value": "High",
			"vocab": "high-medium-low-vocab-1.0"
		}
	},
	"from": "example:ta-5971dd17-9930-45c9-9346-f33359fda030",
	"to": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"relationship_nature": {
		"value": "Observed TTP"
	}
}
```

### JSON Serialization example snippets


## Open Questions