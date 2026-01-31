# OpenClinica C4 Component Diagram

## PlantUML Version

```plantuml
@startuml OpenClinica C4 Component
skinparam rectangle {
    BackgroundColor<<component>> #85BBF0
    FontColor<<component>> black
}

title C4 Component Diagram - Application Server

rectangle "Web UI" as WEBUI

rectangle "Application Server" {
    rectangle "Authentication\n[Spring Security]" <<component>> as AUTH
    rectangle "Study Management\n[Spring Service]" <<component>> as STUDY
    rectangle "Data Entry\n[Spring Service]" <<component>> as DATA
    rectangle "Query Management\n[Spring Service]" <<component>> as QUERY
    rectangle "Audit Trail\n[Spring Service]" <<component>> as AUDIT
    rectangle "Reporting\n[Spring Service]" <<component>> as REPORT
    rectangle "Integration\n[Spring Integration]" <<component>> as INTEG
}

database "Database" as DB
rectangle "External Systems" as EXT

' Web UI to components
WEBUI --> AUTH
WEBUI --> STUDY : "CRF design"
WEBUI --> DATA
WEBUI --> QUERY
WEBUI --> REPORT

' Component dependencies
DATA --> STUDY
DATA --> AUDIT
QUERY --> AUDIT
REPORT --> STUDY

' All to database
AUTH --> DB
STUDY --> DB
DATA --> DB
QUERY --> DB
AUDIT --> DB
REPORT --> DB

' Integration
INTEG --> STUDY
INTEG --> EXT

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    WEBUI["Web UI"]
    
    subgraph APP["Application Server"]
        AUTH["Authentication<br/>Spring Security"]
        STUDY["Study Management<br/>Spring Service"]
        DATA["Data Entry<br/>Spring Service"]
        QUERY["Query Management<br/>Spring Service"]
        AUDIT["Audit Trail<br/>Spring Service"]
        REPORT["Reporting<br/>Spring Service"]
        INTEG["Integration<br/>Spring Integration"]
    end
    
    DB[("Database")]
    EXT["External Systems"]
    
    WEBUI --> AUTH
    WEBUI --> STUDY
    WEBUI --> DATA
    WEBUI --> QUERY
    WEBUI --> REPORT
    
    DATA --> STUDY
    DATA --> AUDIT
    QUERY --> AUDIT
    REPORT --> STUDY
    INTEG --> STUDY
    
    AUTH --> DB
    STUDY --> DB
    DATA --> DB
    QUERY --> DB
    AUDIT --> DB
    REPORT --> DB
    
    INTEG --> EXT
```

## Key Changes
- Added Web UI → Study Management connection (CRF design)
- Query Management → Audit Trail connection added
- Integration → Study Management connection
- Reduced arrow overlap


