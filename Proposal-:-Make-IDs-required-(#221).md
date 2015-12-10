
## Issue Summary


Dependent on resolving Issue [#148](https://github.com/STIXProject/schemas/issues/148) according to the proposal outlined [here[(https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:--Extend-core-constructs-from-a-single-base-type-(%23148)), the set of constructs that this change would affect are:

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
* KillChainTyp
* KillChainPhaseType


## Proposed

Dependent on resolving Issue [#148](https://github.com/STIXProject/schemas/issues/148) according to the proposal outlined [here[(https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:--Extend-core-constructs-from-a-single-base-type-(%23148)), it is proposed to set the multiplicity on the "id" property of IDableConstructType to "1".

## Proposed Model



## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions