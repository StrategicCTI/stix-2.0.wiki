

## Consensus Properties
|Property Name|Type|Description|
|---|---|---|
|id (required)|IDFormat|A globally unique identifier for this object|
|type (required)|String|The type of construct being represented. This is a fixed value for each top-level object, formatted as all lowercase with ‘-’ as a separator (e.g. attack-pattern). This is a serialization-based field and derives from the type of the construct in the model.|
|



## Non-consensus Properties
|Property Name|Type|Description|Consensus gap|
|---|---|---|---|
|created_at (required)|Timestamp|The time that the object with this ID was created|Specific name of property field|
|created_by_ref (optional)|String|The ID of the Identity Object that describes who created this Object. Please note this is not who produced the analysis of information referred to contained within the Object, but who actually created the Object itself.|Open question of whether this should be embedded here as an exception to the "one way of doing things" for relationships or if it should be captured as separate relationship|
|revision (optional - although required in some circumstances)| Integer|This field is ONLY used if the object is a revision of an original object. The original version of the object is not allowed to contain a revision field.| Open question that must be resolved by full discussion and consensus on the broader topic of Versioning|
|revoked (optional)|Boolean|This field identifies that all versions of the Object identified by the id field are ‘revoked’ and should be considered invalid. Only the producer of the information can revoke the object. The revoked field MUST only be used when a producer wishes to revoke some information they have shared previously. The revoked field MUST be accompanied by a revision field indicating this as the newest version. A revoked object cannot be ‘unprovoked’.| Open question that must be resolved by full discussion and consensus on the broader topic of Versioning|