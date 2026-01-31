# OpenClinica C4 Container Diagram

## PlantUML Version

```plantuml
@startuml OpenClinica C4 Container
skinparam rectangle {
    BackgroundColor<<container>> #438DD5
    FontColor<<container>> white
    BackgroundColor<<database>> #438DD5
    FontColor<<database>> white
    BackgroundColor<<external>> #999999
    FontColor<<external>> white
}

title C4 Container Diagram - OpenClinica EDC

actor "Clinical User" as USER

rectangle "OpenClinica EDC Platform" {
    rectangle "Web UI\n[Container: JSP/HTML/JS]\n\nStateless presentation" <<container>> as WEBUI
    rectangle "Application Server\n[Container: Java/Spring/Tomcat]\n\nBusiness logic" <<container>> as APP
    database "Clinical Database\n[Container: PostgreSQL]\n\nData storage" <<database>> as DB
}

' External systems - each independent
rectangle "EHR System" <<external>> as EHR
rectangle "Lab System" <<external>> as LIS
rectangle "Randomization" <<external>> as RAND
rectangle "Email Service" <<external>> as EMAIL
rectangle "Statistics" <<external>> as STAT

' User flow
USER --> WEBUI : "HTTPS"
WEBUI --> APP : "HTTP/REST"
APP --> DB : "JDBC/SQL"

' External connections - each separate line
EHR --> APP : "HL7 FHIR"
LIS --> APP : "HL7 v2 Batch"
RAND --> APP : "REST"
APP --> EMAIL : "SMTP"
APP --> STAT : "CDISC ODM"

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    USER["Clinical User"]
    
    subgraph OC["OpenClinica EDC Platform"]
        WEBUI["Web UI<br/>JSP/HTML/JS"]
        APP["Application Server<br/>Java/Spring/Tomcat"]
        DB[("Clinical Database<br/>PostgreSQL")]
    end
    
    EHR["EHR System"]
    LIS["Lab System"]
    RAND["Randomization"]
    EMAIL["Email Service"]
    STAT["Statistics"]
    
    USER -->|HTTPS| WEBUI
    WEBUI -->|HTTP/REST| APP
    APP -->|JDBC/SQL| DB
    
    EHR -->|HL7 FHIR| APP
    LIS -->|HL7 v2| APP
    RAND -->|REST| APP
    APP -->|SMTP| EMAIL
    APP -->|CDISC ODM| STAT
```

## Connector Summary

| From | To | Protocol | Description |
|------|-----|----------|-------------|
| User | Web UI | HTTPS | User interaction |
| Web UI | App Server | HTTP/REST | Internal API |
| App Server | Database | JDBC/SQL | Data persistence |
| EHR | App Server | HL7 FHIR | Patient import |
| Lab | App Server | HL7 v2 | Lab results import |
| Randomization | App Server | REST | Treatment assignment |
| App Server | Email | SMTP | Notifications |
| App Server | Statistics | CDISC ODM | Data export |

## Key Changes
- Each external system has independent connection (not chained)
- Connector details moved to table
- Simplified diagram with clear flow


