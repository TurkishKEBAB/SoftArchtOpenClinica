# OpenClinica C4 System Context Diagram

## PlantUML Version

```plantuml
@startuml OpenClinica C4 Context
skinparam rectangle {
    BackgroundColor<<person>> #08427B
    FontColor<<person>> white
    BackgroundColor<<system>> #1168BD
    FontColor<<system>> white
    BackgroundColor<<external>> #999999
    FontColor<<external>> white
}

title C4 System Context - OpenClinica EDC

' Human Actors
rectangle "Site Investigator\n[Person]\n\nEnters clinical data,\nsigns CRFs" <<person>> as SI
rectangle "Study Coordinator\n[Person]\n\nSchedules visits" <<person>> as SC
rectangle "Study Subject\n[Person]\n\nEnters ePRO data" <<person>> as SS
rectangle "Data Manager\n[Person]\n\nDesigns CRFs,\nmanages queries" <<person>> as DM
rectangle "Clinical Monitor\n[Person]\n\nPerforms SDV" <<person>> as CM
rectangle "Sponsor\n[Person]\n\nViews reports" <<person>> as SP
rectangle "System Admin\n[Person]\n\nManages users" <<person>> as SA

' Main System
rectangle "OpenClinica EDC\n[Software System]\n\nClinical data capture\nand management" <<system>> as OC

' External Systems
rectangle "EHR System\n[External]" <<external>> as EHR
rectangle "Lab System\n[External]" <<external>> as LIS
rectangle "Randomization\n[External]" <<external>> as RAND
rectangle "Email Service\n[External]" <<external>> as EMAIL
rectangle "Statistics Tools\n[External]" <<external>> as STAT

' User relationships (all TO system)
SI --> OC : "Enters data [HTTPS]"
SC --> OC : "Schedules [HTTPS]"
SS --> OC : "ePRO [HTTPS]"
DM --> OC : "Configures [HTTPS]"
CM --> OC : "Monitors [HTTPS]"
SP --> OC : "Reports [HTTPS]"
SA --> OC : "Admin [HTTPS]"

' External systems - FIXED ARROW DIRECTIONS
' Data flows INTO OpenClinica from EHR and Lab
EHR --> OC : "Patient data [HL7 FHIR]"
LIS --> OC : "Lab results [HL7 v2]"
RAND --> OC : "Assignment [REST]"

' Data flows OUT from OpenClinica
OC --> EMAIL : "Notifications [SMTP]"
OC --> STAT : "Export [CDISC ODM]"

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    subgraph Users["Human Actors"]
        SI["Site Investigator"]
        SC["Study Coordinator"]
        SS["Study Subject"]
        DM["Data Manager"]
        CM["Clinical Monitor"]
        SP["Sponsor"]
        SA["System Admin"]
    end
    
    OC["OpenClinica EDC Platform"]
    
    subgraph External["External Systems"]
        EHR["EHR System"]
        LIS["Lab System"]
        RAND["Randomization"]
        EMAIL["Email Service"]
        STAT["Statistics Tools"]
    end
    
    SI -->|HTTPS| OC
    SC -->|HTTPS| OC
    SS -->|HTTPS| OC
    DM -->|HTTPS| OC
    CM -->|HTTPS| OC
    SP -->|HTTPS| OC
    SA -->|HTTPS| OC
    
    EHR -->|HL7 FHIR| OC
    LIS -->|HL7 v2| OC
    RAND -->|REST| OC
    
    OC -->|SMTP| EMAIL
    OC -->|CDISC ODM| STAT
```

## Key Changes
- Fixed arrow directions: EHR and Lab data flows INTO OpenClinica
- Added System Administrator actor
- Each external system connects independently (not chained)
- Removed meta notes from diagram


