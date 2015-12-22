
## Issue Summary


## Proposed

It is proposed that each of the abstract base types for the "top-level" objects be removed from the model and each "top-level" object type stand on its own.

## Proposed Model

The orange classes in the below model diagram are the "top level" objects and as you can see they would now extend directly from IDableConstructType or via a contextual intermediary like IdentityType or AssertionType.

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstruct-centric.jpg)

## Examples

This change would make no difference at the serialization level other than it may require some special serialization binding rules for explicit serializations such as XML Schema to enable loose coupling.

### JSON Schema Serialization snippets

N/A

### JSON Serialization example snippets

N/A

## Open Questions