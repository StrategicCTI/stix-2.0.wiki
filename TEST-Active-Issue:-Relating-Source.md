
## Consensus
Information identifying and characterizing sources of CTI information should be broken out into a separate "top level" Source construct rather than embedded within each "top level" construct.

## Open Questions
1. How should the relationship between a "top level" construct instance and its Source be asserted?


### Questions to consider
1. Should Source follow the "one way to do things" with relationships or should it be an exception to the rule?
2. Should there be a distinction between the producer of the STIX and the source of the content?
  1. If so, how should that distinction be conveyed?
3. How do we deal with anonymous sources?
  1. Separate Source object each time an anonymous source is asserted or one general anonymous Source object that is related to for each anonymous source assertion?
4. How do we deal with deanonymizing an anonymous source?
5. How do we deal with third party source assertions?
6. How do we deal with complex source chains (e.g., Z sends me STIX that is a translation of STIX produced by Y that was a STIX codification of information created by X)?
7. How do we deal with uncertainty/confidence on source assertions?
1. How important is bandwidth efficiency?
  1. What are the best approaches for dealing with the issue?


## Proposal #1



