
## Issue Summary

Victim information is currently represented in two places:

* In an Incident, you can describe the actual victims that were impacted by the incident.
* In a TTP, you can describe abstract victim targeting information, such as across several incidents or within a campaign or threat actor.

These are very similar constructs and it seems redundant and confusing to define them separately.

, does it make sense to create a top-level "Victim" construct and use references from Incident and TTP?

## Proposed

Create a new Victim class as a specialization of the IdentityType class to yield the ability to specify the identity of a specific victim or about targeting of particular victims.

Create a new VictimTargeting class as a specialization of both VictimType and TTPType with the following native properties from the current VictimTargeting structure:
* Targeted_Systems
* Targeted_Information
* Technical_Targeting_Details

Utilize new Related_Victim relationship type to associate Incidents with particular Victims and enable VictimTargetingType to be leveraged independently as a type of TTP.

## Proposed Model

![](https://github.com/StrategicCTI/stix-2.0/raw/master/Victim-centric.jpg)

## Examples

### JSON Schema Serialization snippets



### JSON Serialization example snippets


## Open Questions