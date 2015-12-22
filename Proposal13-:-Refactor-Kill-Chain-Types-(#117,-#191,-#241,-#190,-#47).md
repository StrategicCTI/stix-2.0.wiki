
## Issue Summary


## Proposed


## Proposed Model

![](https://github.com/StrategicCTI/stix-2.0/raw/master/KillChain-centric.jpg)

## Examples

Example #1: specifying the LM kill chain

Example #2: simple indicator with simple RelatedKillChainPhase relationship to phase in LM kill chain

Example #3: simple TTP with simple RelatedKillChainPhase relationship to phase in LM kill chain


### JSON Serialization example snippets

Example #1:

```json
    {
        "id": "example:ttp-af3e707f-2fb9-49e5-8c37-14026ca0a5ff",
        "type": "killchain",
        "timestamp": {"value": "2014-12-21T18:49:08.000134+00:00"},
        "title": "Lockheed Martin Kill Chain",
        "definer": "LMCO"
    }

    {
        "id": "example:ttp-af1016d6-a744-4ed7-ac91-00fe2272185a",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000167+00:00"},
        "name": "Reconnaissance"
    }

    {
        "id": "example:ttp-445b4827-3cca-42bd-8421-f2e947133c16",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000245+00:00"},
        "name": "Weaponization"
    }

    {
        "id": "example:ttp-79a0e041-9d5f-49bb-ada4-8322622b162d",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000355+00:00"},
        "name": "Delivery"
    }

    {
        "id": "example:ttp-f706e4e7-53d8-44ef-967f-81535c9db7d0",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000578+00:00"},
        "name": "Exploitation"
    }

    {
        "id": "example:ttp-e1e4e3f7-be3b-4b39-b80a-a593cfd99a4f",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000601+00:00"},
        "name": "Installation"
    }

    {
        "id": "example:ttp-d6dc32b9-2538-4951-8733-3cb9ef1daae2",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000734+00:00"},
        "name": "Command and Control"
    }

    {
        "id": "example:ttp-786ca8f9-2d9a-4213-b38e-399af4a2e5d6",
        "type": "killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000811+00:00"},
        "name": "Actions on Objectives"
    }

    {
        "id": "example:rel-b067ec9d-2bc4-4fd7-9c47-6acdcd6ba68b",
        "type": "contained-killchain-phase",
        "timestamp": {"value": "2014-12-21T18:49:08.000949+00:00"},
        "from": "example:ttp-af3e707f-2fb9-49e5-8c37-14026ca0a5ff",
        "to": [
            "example:ttp-af1016d6-a744-4ed7-ac91-00fe2272185a",
            "example:ttp-445b4827-3cca-42bd-8421-f2e947133c16",
            "example:ttp-79a0e041-9d5f-49bb-ada4-8322622b162d",
            "example:ttp-f706e4e7-53d8-44ef-967f-81535c9db7d0",
            "example:ttp-e1e4e3f7-be3b-4b39-b80a-a593cfd99a4f",
            "example:ttp-d6dc32b9-2538-4951-8733-3cb9ef1daae2",
            "example:ttp-786ca8f9-2d9a-4213-b38e-399af4a2e5d6"
        ],
        "relationship_nature": {"value": "Contained Killchain Phase"}
    }
```

Example #2:

```json
    {
        "id": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
        "type": "indicator",
        "timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
        "title": "Sakurel Malware",
        "indicator_expression": "this would be an observable pattern for a particular file hash using the new CybOX patterning language under consideration",
        "indicator_type": [
            {
                "value": "File Hash Watchlist",
                "vocab": "indicator-type-vocab-1.1"			
            }
        ]
    }

    {
        "id": "example:rel-65a02cec-cf23-4dfe-a29b-986a392206c6",
        "type": "related-killchain-phase",
        "timestamp": {"value": "2015-12-21T19:59:50.000259+00:00"},
        "from": "example:ind-b8e37090-5d62-45a1-ac2e-a88601b08432",
        "to": "example:ttp-e1e4e3f7-be3b-4b39-b80a-a593cfd99a4f",
        "relationship_nature": {"value": "Related Killchain Phase"}	
    }
```
      

Example #3:

```json
    {
        "id": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
        "type": "malware-instance",
        "timestamp": { "value" : "2015-12-21T19:59:11.000000+00:00" },
        "title": "Sakurel Malware"
    }

    {
        "id": "example:rel-65a02cec-cf23-4dfe-a29b-986a392206c6",
        "type": "related-killchain-phase",
        "timestamp": {"value": "2015-12-21T19:59:50.000259+00:00"},
        "from": "example:ttp-6796e1db-a84d-4017-87d5-cdebfe4303be",
        "to": "example:ttp-e1e4e3f7-be3b-4b39-b80a-a593cfd99a4f"
        "relationship_nature": {"value": "Related Killchain Phase"}	
    }

    ...

    {
        "id": "example:ttp-e1e4e3f7-be3b-4b39-b80a-a593cfd99a4f",
        "type": "killchain-phase",
    	"timestamp": {"value": "2014-12-21T18:49:08.000601+00:00"},
        "name": "Installation"
    }
```

### JSON Schema Serialization snippets


## Open Questions