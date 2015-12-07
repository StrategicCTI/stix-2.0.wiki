
## Issue Summary

Currently all core "IDable" constructs in STIX are defined separately with each one redefining the same set of basic shared properties. This leads to unnecessary complexity and maintainability issues.

## Proposed Solution

Define a new single base class for core "IDable" constructs specifying the set of shared properties and have each core "IDable" construct class be defined as an extension from the base class.

This lends simplicity and maintainability to the data model but would not be visible in serialized instance content.

### Set of shared properties

* Id
* Idref???
* Timestamp
* Version
* Title
* Description
* Alternative_IDs
* Confidence???
* Information_Source
* Handling

### List of core "IDable" constructs

* IndicatorBaseType
* IncidentBaseType
* TTPBaseType
* ThreatActorBaseType
* CampaignBaseType
* ExploitTargetBaseType
* CourseOfActionBaseType
* ReportBaseType
* IdentityType
* StructuredTextType
* KillChainType
* KillChainPhaseType
* ObservableType

CybOX IDable constructs:

* EventType
* ActionType
* ObjectType
* ToolInformationType
* BaseObjectPropertyGroup
* LocationType
* DataSegmentType

## Proposed Model



## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions