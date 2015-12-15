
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

* PackageType (Presumes approval of [proposal for issue #???]())
* IndicatorBaseType (this is an abstract extension point)
  * IndicatorType (this is the concrete STIX class)
* IncidentBaseType(this is an abstract extension point)
  * IncidentType (this is the concrete STIX class)
* TTPBaseType (this is an abstract extension point)
  * TTPType (this is the concrete STIX class)
    * AttackPatternType (Presumes approval of [proposal for issue #???]())
    * MalwareInstanceType (Presumes approval of [proposal for issue #???]())
    * ExploitType (Presumes approval of [proposal for issue #???]())
    * InfrastructureType (Presumes approval of [proposal for issue #???]())
    * AttackToolInformationType (Presumes approval of [proposal for issue #???]())
    * PersonaType (Presumes approval of [proposal for issue #???]())
    * KillChainType (Presumes approval of [proposal for issue #???]())
    * KillChainPhaseType (Presumes approval of [proposal for issue #???]())
* ThreatActorBaseType (this is an abstract extension point)
  * ThreatActorType (this is the concrete STIX class)
* CampaignBaseType (this is an abstract extension point)
  * CampaignType (this is the concrete STIX class)
* ExploitTargetBaseType (this is an abstract extension point)
  * ExploitTargetType (this is the concrete STIX class)
    * VulnerabilityType (Presumes approval of [proposal for issue #???]())
    * WeaknessType (Presumes approval of [proposal for issue #???]())
    * ConfigurationType (Presumes approval of [proposal for issue #???]())
* CourseOfActionBaseType (this is an abstract extension point)
  * CourseOfActionType (this is the concrete STIX class)
* ReportBaseType (this is an abstract extension point)
  * ReportType (this is the concrete STIX class)
* ObservableBaseType
  * ObservableType (Presumes approval of [proposal for issue #???]())
* IdentityType
* StructuredTextType
* KillChainType
* KillChainPhaseType
* AssertionType (Presumes approval of [proposal for issue #???]())
* RelationshipBaseType (Presumes approval of [proposal for issue #???]())
  * There will be various specific relationship types derived from the base type
* SightingType (Presumes approval of [proposal for issue #???]())
* VictimType (Presumes approval of [proposal for issue #???]())
* SourceType (Presumes approval of [proposal for issue #???]())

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
* Modify each IDableConstruct extension point base type (e.g. IndicatorBaseType) for the IDableConstruct types identified above by making them extensions of the IDableConstruct class and removing any property definitions that are redundant with the shared properties defined on the IDableConstruct class
* Modify each of the IDableConstruct types identified above by removing anyObservable property definitions that are redundant with the shared properties defined on the IDableConstruct class


Significantly simplifies the model and removes a TON of redundant property specifications.

## Proposed Model



## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions

* Should Data Markings be applicable for all IDable constructs or only at STIX "top-level" core constructs (Indicator, TTP, etc.)?