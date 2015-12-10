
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
* Alternative_ID
* Confidence??? (not applicable to all IDable constructs)
* Information_Source
* Data_Markings

### List of core "IDable" constructs

* STIXType (Package)
* IndicatorBaseType
* IncidentBaseType
* TTPBaseType
* ThreatActorBaseType
* CampaignBaseType
* ExploitTargetBaseType
* CourseOfActionBaseType
* ReportBaseType
* cyboxObservableType
* IdentityType
* StructuredTextType
* KillChainType???
* KillChainPhaseType???

CybOX IDable constructs:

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
* Modify each IDableConstruct extension point base type (e.g. IndicatorBaseType) for the IDableConstruct types identified above by making them extensions of the IDableConstruct class and removing any property definitions that are redundant with the shared properties defined on the IDableConstruct class
* Modify each of the IDableConstruct types identified above by removing anyObservable property definitions that are redundant with the shared properties defined on the IDableConstruct class


Significantly simplifies the model and removes a TON of redundant property specifications.

## Proposed Model



## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions

* Should Data Markings be applicable for all IDable constructs or only at STIX "top-level" core constructs (Indicator, TTP, etc.)?