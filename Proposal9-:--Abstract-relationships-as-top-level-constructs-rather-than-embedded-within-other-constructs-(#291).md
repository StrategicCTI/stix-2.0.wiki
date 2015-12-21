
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

Use indicator+ttp+relationship example from proposal 1

use example from proposal 5

simple Threat Actor ; ttp example proposal 1; simple Related_TTP relationship from TA to TTP with Relationship_Nature = "Observed TTP"

use example from "Report refactoring" proposal

### JSON Schema Serialization snippets



### JSON Serialization example snippets


## Open Questions