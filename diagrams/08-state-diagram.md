# Query Resolution State Diagram

## PlantUML Version

```plantuml
@startuml Query State Diagram
skinparam state {
    BackgroundColor<<active>> #B3FFB3
    BackgroundColor<<waiting>> #FFFFB3
    BackgroundColor<<final>> #E0E0E0
}

title Discrepancy Note State Diagram

[*] --> NEW : Created by DM

state NEW <<active>>
state OPEN <<waiting>>
state ANSWERED <<waiting>>
state ESCALATED <<waiting>>
state CLOSED <<final>>

NEW --> OPEN : Assigned to site
OPEN --> ANSWERED : Site submits response
ANSWERED --> CLOSED : DM accepts response
ANSWERED --> OPEN : DM rejects response
OPEN --> ESCALATED : DM escalates
ESCALATED --> CLOSED : Resolved by sponsor
CLOSED --> [*]

note right of OPEN
  Waiting for site
  investigator response
end note

note right of ANSWERED
  Waiting for data
  manager review
end note

@enduml
```

## Mermaid Version

```mermaid
stateDiagram-v2
    [*] --> NEW: Created by DM
    NEW --> OPEN: Assigned to site
    OPEN --> ANSWERED: Site submits response
    ANSWERED --> CLOSED: DM accepts
    ANSWERED --> OPEN: DM rejects
    OPEN --> ESCALATED: DM escalates
    ESCALATED --> CLOSED: Resolved
    CLOSED --> [*]
```

## State Descriptions

| State | Description | Actor Responsibility |
|-------|-------------|---------------------|
| NEW | Query just created | Data Manager |
| OPEN | Assigned, awaiting response | Site Investigator |
| ANSWERED | Response submitted | Data Manager |
| ESCALATED | Escalated to sponsor | Sponsor |
| CLOSED | Query resolved | - |

## Key Changes
- Renamed file (was wrongly named as sequence)
- Different labels for transitions (Accepts vs Rejects)
- State descriptions in table


