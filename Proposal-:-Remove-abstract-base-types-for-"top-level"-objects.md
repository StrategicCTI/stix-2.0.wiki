
## Issue Summary


## Proposed

It is proposed that each of the abstract base types for the "top-level" objects be removed from the model and each "top-level" object type stand on its own.

## Proposed Model

The orange classes in the below model diagram are the "top level" objects and as you can see they would now extend directly from IDableConstructType or via a contextual intermediary like IdentityType or AssertionType.

![](https://github.com/StrategicCTI/stix-2.0/raw/master/IDableConstruct-centric.jpg)

## Examples

### JSON Schema Serialization snippets



### JSON Serialization example snippets


## Open Questions