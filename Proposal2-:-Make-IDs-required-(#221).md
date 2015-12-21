
## Issue Summary

**_the below needs updated_**

Currently the parsing of STIX content is complicated by an uncertainty whether or not constructs that are allowed to have IDs specified actually have them specified.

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
* KillChainType
* KillChainPhaseType

Making IDs required would force all instances of the above constructs to always include ID properties with set values.

Allows relationships to be defined to or from the IDable construct.

## Proposed

Dependent on resolving Issue [#148](https://github.com/STIXProject/schemas/issues/148) according to the proposal outlined [here[(https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:--Extend-core-constructs-from-a-single-base-type-(%23148)), it is proposed to set the multiplicity on the "id" property of IDableConstructType to "1".

## Proposed Model

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstructType.jpg)

## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions