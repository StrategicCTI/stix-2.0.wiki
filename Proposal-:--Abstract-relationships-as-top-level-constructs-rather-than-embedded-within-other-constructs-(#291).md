
## Issue Summary


## Proposed

* Create a new AssertionType class within stixCommon that is a specialization of the [IDableConstructType class]() and currently has a single property "Confidence" of ConfidenceType [0..1].
* Create a new "relationship" package/namespace within the STIX model.
* Create a new abstract RelationshipBaseType class within the "relationship" package that is a specialization of AssertionType and has the following properties:
  * Is_Bidirectional : Boolean [1]
  * Relationship_Nature : ControlledVocabularyStringType [0..1]
  * To : IdentifierType [1]
  * From : IdentifierType [1]
* Create new classes for each specific type of CTI relationship (e.g., "RelatedTTPType") within the "relationship" package as a specialization of RelationshipBaseType.

## Proposed Model



## JSON Schema Serialization snippets



## JSON Serialization example snippets


## Open Questions