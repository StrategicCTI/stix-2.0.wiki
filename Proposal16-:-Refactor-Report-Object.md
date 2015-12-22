
## Issue Summary

Given
no embedding
relationships are separate constructs

## Proposed

Report becomes more of a report cover page for asserting context
All relevant content for the report are asserted using separate relationships from the Report to the individual content

* Report is defined as a specialization/extension from AssertionType
* All content properties inside Report are removed and only Intent remains


New benefits:

* Can now specify Confidence associated with the Report
* Can now characterize the nature of relationship between the Report and each piece of associated content as well as assert Confidence on each asserted relationship

## Proposed Model


## Examples

Example #1: simple Report, simple Source, simple Contributing_Source relationship from the Report to the Source with Relationship_Indicator = "Contributing Source", simple Related_TTP from the Report to TTP with Relationship_Nature = "Related TTP, simple Related_Indicator from the Report to Indicator with Relationship_Nature = "Related_Indicator, simple Related_Campaign relationship from the Report to the Campaign with Relationship_Nature = "Related Campaign"
### JSON Schema Serialization snippets

Example #1:

    {
        "id": "example:rep-84e4d88f-44ea-4bcd-bbf3-b2c1c320bcbd",
        "type": "report",
        "timestamp": {"value": "2015-12-21T19:59:11.000000+00:00"},
        "title": "The Black Vine Cyberespionage Group",
        "description": "...",
        "intent": [
            {
                "value": "Threat Report", 
                "vocab": "report-intent-vocab-1.0"
            }
        ],
        "confidence": {
            "value": {
                "value": "High", 
                "vocab": "high-medium-low-vocab-1.0"
            }
        }
    }

    {
        "id": "example:src-a463ffb3-1bd9-4d94-b02d-74e4f1658283",
        "type": "source",
        "timestamp": {"value": "2015-12-21T19:59:11.000000+00:00"},
        "name": "Symantec",
        "role": {
            "value": "Initial Author", 
            "vocab": "information-source-role-vocab-1.0"
        },
        "references": ["http://www.symantec.com/content/en/us/enterprise/media/security_response/whitepapers/the-black-vine-cyberespionage-group.pdf"],
        "time": {
            "produced_time": {
                "value": "1015-07-28T00:00:00.000000+00:00", 
                "timestamp_precision": "day"
            }
        }
    }

    {
        "id": "example:rel-a05d8c6a-ccea-4a0a-a8e0-68dfe85fbfa9",
        "type": "contributing-source",
        "timestamp": {"value": "2015-12-21T19:59:14.000000+00:00"},
        "from": "example:rep-84e4d88f-44ea-4bcd-bbf3-b2c1c320bcbd",
        "to": "example:src-a463ffb3-1bd9-4d94-b02d-74e4f1658283",
        "relationship_nature": {"value": "Contributing Source"}
    }

    {
        "id": "example:rel-f82356ae-fe6c-437c-9c24-6b64314ae68a",
        "type": "related-ttp",
        "timestamp": {"value": "2015-12-21T19:59:17.000000+00:00"},
        "relationship_nature": "Related TTP",
        "from": "example:rep-84e4d88f-44ea-4bcd-bbf3-b2c1c320bcbd",
        "to": [
            "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
            ...
        ]
    }

    {
        "id": "example:rel-f82356ae-fe6c-437c-9c24-6b64314ae68a",
        "type": "related-indicator",
        "timestamp": {"value": "2015-12-21T19:59:17.000000+00:00"},
        "relationship_nature": "Related Indicator",
        "from": "example:rep-84e4d88f-44ea-4bcd-bbf3-b2c1c320bcbd",
        "to": [
            "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
            ...
        ]
    }

    {
        "id": "example:rel-72f666b6-f1db-4b2c-82e3-71ab49a84be1",
        "type": "related-campaign",
        "timestamp": {"value": "2015-12-21T19:59:17.000000+00:00"},
        "relationship_nature": "Related Campaign",
        "from": "example:rep-84e4d88f-44ea-4bcd-bbf3-b2c1c320bcbd",
        "to": [
            "example:cam-83422c77-904c-4dc1-aff5-5c38f3a2c55c",
            ...
        ]
    }
   

### JSON Serialization example snippets


## Open Questions