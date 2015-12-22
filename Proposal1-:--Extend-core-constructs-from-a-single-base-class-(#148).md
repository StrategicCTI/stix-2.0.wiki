
## Issue Summary

Currently all core "IDable" constructs in STIX are defined separately with each one redefining the same set of basic shared properties. This leads to unnecessary complexity and maintainability issues.

## Proposed Solution

Define a new single base class for core "IDable" constructs specifying the set of shared properties and have each core "IDable" construct class be defined as an extension from the base class.

This lends simplicity and maintainability to the data model but would not be visible in serialized instance content.

### Set of shared properties

* Id
* Timestamp
* Version
* Title
* Description
* Alternative_ID
* Data_Markings

### List of properties explicitly not shared on the base class

* Idref (this solution presumes that issue [#201](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:-Remove-either-embedded-or-referenced-relationships-(%23201)) will be resolved to deprecate embedded nesting of IDable constructs within each other thus eliminating the need for the idref property)
* Confidence (not applicable to all IDable constructs and so will be added only to those appropriate)
* Information_Source (presumes that issue [#233](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal:-Abstract-Source-to-top-level-construct-rather-than-embedded-only-within-other-constructs-(%23233)) will be resolved to abstract Source to its own IDable construct level, that issue [#291](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:--Abstract-relationships-as-top-level-constructs-rather-than-embedded-within-other-constructs-(%23291)) will be resolved to abstract relationships to their own IDable construct level and that issue [#201](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:-Remove-either-embedded-or-referenced-relationships-(%23201)) will be resolved to deprecate embedded nesting of IDable constructs within each other. Thus information source for each IDable construct will be asserted via a relationship to a Source instance rather than as a direct property of the IDable construct.)

### List of core "IDable" constructs 
(**bold** entries are currently existing "IDable constructs"; _italic_ entries are new "IDable constructs" depending on acceptance of other issue proposals)

* **PackageType** (Presumes approval of [proposal for issue #???]())
* **IndicatorBaseType** (this is an abstract extension point)
  * **IndicatorType** (this is the concrete STIX class)
* **IncidentBaseType**(this is an abstract extension point)
  * **IncidentType** (this is the concrete STIX class)
* **TTPBaseType** (this is an abstract extension point)
  * **TTPType** (this is the concrete STIX class)
    * _AttackPatternType_ (Presumes approval of [proposal for issue #???]())
    * _MalwareInstanceType_ (Presumes approval of [proposal for issue #???]())
    * _ExploitType_ (Presumes approval of [proposal for issue #???]())
    * _InfrastructureType_ (Presumes approval of [proposal for issue #???]())
    * _AttackToolInformationType_ (Presumes approval of [proposal for issue #???]())
    * _PersonaType_ (Presumes approval of [proposal for issue #???]())
    * _KillChainType_ (Presumes approval of [proposal for issue #???]())
    * _KillChainPhaseType_ (Presumes approval of [proposal for issue #???]())
* **ThreatActorBaseType** (this is an abstract extension point)
  * **ThreatActorType** (this is the concrete STIX class)
* **CampaignBaseType** (this is an abstract extension point)
  * **CampaignType** (this is the concrete STIX class)
* **ExploitTargetBaseType** (this is an abstract extension point)
  * **ExploitTargetType** (this is the concrete STIX class)
    * _VulnerabilityType_ (Presumes approval of [proposal for issue #???]())
    * _WeaknessType_ (Presumes approval of [proposal for issue #???]())
    * _ConfigurationType_ (Presumes approval of [proposal for issue #???]())
* **CourseOfActionBaseType** (this is an abstract extension point)
  * **CourseOfActionType** (this is the concrete STIX class)
* **ReportBaseType** (this is an abstract extension point)
  * **ReportType** (this is the concrete STIX class)
* ObservableBaseType
  * ObservableType (Presumes approval of [proposal for issue #???]())
* **IdentityType**
* _AssertionType_ (Presumes approval of [proposal for issue #???]())
* _RelationshipBaseType_ (Presumes approval of [proposal for issue #???]())
  * There will be various specific relationship types derived from the base type
* _SightingType_ (Presumes approval of [proposal for issue #???]())
* _VictimType_ (Presumes approval of [proposal for issue #???]())
* _SourceType_ (Presumes approval of [proposal for issue #???]())

CybOX IDable constructs (this list is not asserted as complete):

* EventType
* ActionType
* ObjectType
* ToolInformationType
* BaseObjectPropertyGroup
* LocationType
* DataSegmentType


Actions:

* Create a new IDableConstruct class in stixCommon with properties for the shared properties listed above
* Create new VersionType enumeration in stixCommon with a single literal of "stix-2.0"
* Modify each IDableConstruct type (e.g. IndicatorBaseType) identified above by making them specializations of the IDableConstructType class and removing any property definitions that are redundant with the shared properties defined on the IDableConstruct class


Significantly simplifies the model and removes a TON of redundant property specifications.

## Proposed Model


![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstructType.jpg)


![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstruct-centric.jpg)


## Examples

Example #1: simple TTP with id, timestamp, title

Example #2: simple indicator with id, timestamp, title, pattern, Indicator_Type

Example #3: simple Related_TTP relationship from the Indicator to the TTP with id, timestamp, confidence, and Relationship_nature

### JSON Schema Serialization snippets

Example #1:

```json
{
	"id": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
	"type": "malware-instance",
	"timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
	"title": "Sakurel Malware"
}
```

Example #2:

```json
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
```

Example #3:

```json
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


### JSON Serialization example snippets


## Open Questions

* Should Timestamp be required?
* Should Version be required?
* Should Data Markings be applicable for all IDable constructs or only at STIX "top-level" core constructs (Indicator, TTP, etc.)?