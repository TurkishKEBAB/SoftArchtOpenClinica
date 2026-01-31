# OpenClinica Connectors View

## PlantUML Version

```plantuml
@startuml OpenClinica Connectors View
skinparam rectangle {
    BackgroundColor<<pres>> #B3D9FF
    BackgroundColor<<app>> #B3FFB3
    BackgroundColor<<data>> #FFFFB3
    BackgroundColor<<ext>> #E0E0E0
}

title OpenClinica Connectors View

rectangle "Presentation Layer" <<pres>> {
    [Browser] as B
    [Web UI] as WUI
}

rectangle "Application Layer" <<app>> {
    [Controllers] as CTRL
    [Business Services] as SVC
    [Integration Adapters] as INTEG
}

rectangle "Data Layer" <<data>> {
    [DAO] as DAO
    database "Database" as DB
}

' External systems - separate, not chained
rectangle "EHR" <<ext>> as EHR
rectangle "Lab" <<ext>> as LIS
rectangle "Randomization" <<ext>> as RAND
rectangle "Email" <<ext>> as EMAIL
rectangle "Statistics" <<ext>> as STAT

' Internal connectors
B --> WUI : "C1: HTTPS"
WUI --> CTRL : "C2: HTTP/REST"
CTRL --> SVC : "C3: Method Call"
SVC --> DAO : "C4: Method Call"
DAO --> DB : "C5: JDBC"

' Integration through business services
INTEG --> SVC : "C6: Method Call"

' External connectors - each independent
EHR --> INTEG : "C7: HL7 FHIR"
LIS --> INTEG : "C8: HL7 v2"
RAND --> INTEG : "C9: REST"
INTEG --> EMAIL : "C10: SMTP"
INTEG --> STAT : "C11: Files"

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    subgraph PRES["Presentation Layer"]
        B["Browser"]
        WUI["Web UI"]
    end
    
    subgraph APP["Application Layer"]
        CTRL["Controllers"]
        SVC["Business Services"]
        INTEG["Integration Adapters"]
    end
    
    subgraph DATA["Data Layer"]
        DAO["DAO"]
        DB[("Database")]
    end
    
    EHR["EHR"]
    LIS["Lab"]
    RAND["Randomization"]
    EMAIL["Email"]
    STAT["Statistics"]
    
    B -->|C1: HTTPS| WUI
    WUI -->|C2: HTTP/REST| CTRL
    CTRL -->|C3: Method Call| SVC
    SVC -->|C4: Method Call| DAO
    DAO -->|C5: JDBC| DB
    
    INTEG -->|C6: Method Call| SVC
    
    EHR -->|C7: HL7 FHIR| INTEG
    LIS -->|C8: HL7 v2| INTEG
    RAND -->|C9: REST| INTEG
    INTEG -->|C10: SMTP| EMAIL
    INTEG -->|C11: Files| STAT
```

## Connector Inventory

| ID | From | To | Type | Sync/Async | Protocol |
|----|------|-----|------|------------|----------|
| C1 | Browser | Web UI | Procedure | Sync | HTTPS |
| C2 | Web UI | Controllers | REST | Sync | HTTP |
| C3 | Controllers | Business Services | Method | Sync | In-process |
| C4 | Business Services | DAO | Method | Sync | In-process |
| C5 | DAO | Database | Data Access | Sync | JDBC |
| C6 | Integration | Business Services | Method | Sync | In-process |
| C7 | EHR | Integration | REST | Sync | HTTPS |
| C8 | Lab | Integration | Batch | Async | SFTP |
| C9 | Randomization | Integration | REST | Sync | HTTPS |
| C10 | Integration | Email | Event | Async | SMTP |
| C11 | Integration | Statistics | File | Async | Export |

## Key Changes
- Each connector has unique label (C1-C11)
- External systems connect independently (not chained)
- Integration Adapters connect through Business Services
- C2 and C3 are now separate (Controllers vs Business)
- Connector details in table, diagram simplified


