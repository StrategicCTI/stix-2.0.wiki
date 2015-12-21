
## Issue Summary

While formal STIX-based identifiers are necessary for unambiguously addressing or relating STIX-based content it is also often useful to specify non-STIX-based identifiers for the content from other systems or contexts.

Such fields for alternative identifiers currently exist on Indicators (Alternative_ID) and on Incidents (External_ID).

It would be useful for such capabilities to exist for all STIX IDable constructs with a consistent naming convention.

This is the same issue as "[Add "External_ID" field to all major components (#187)](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:-Add-%22External_ID%22-field-to-all-major-components-(%23187))"

## Proposed

This proposal presumes the approval of the proposal to "[Extend core constructs from a single base type (#148)]()".

### Actions

* Create a new AlternativeIDType datatype in stixCommon that is a specialization of BasicString and has the following property:
  * source : SourceType [0..1]
    * _this property enables specifying a source/context for the alternative identifier_ (the use of SourceType presumes the approval of the proposal "[Abstract Source to top level construct rather than embedded only within other constructs (#233)](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal:-Abstract-Source-to-top-level-construct-rather-than-embedded-only-within-other-constructs-(%23233))"
* Create the following property on IDableConstructType (presumes the approval of the proposal "[Extend core constructs from a single base class (#148)](https://github.com/StrategicCTI/stix-2.0/wiki/Proposal-:--Extend-core-constructs-from-a-single-base-class-(%23148))"
  * Alternative_ID : AlternativeIDType [0..*]

## Proposed Model


![](https://github.com/StrategicCTI/stix-2.0/raw/master/Alternative_ID.jpg)


## Examples

simple Indicator with Alternative ID

simple Incident with Alternative_ID

simple Campaign with Alternative_ID

### JSON Schema Serialization snippets



### JSON Serialization example snippets


## Open Questions