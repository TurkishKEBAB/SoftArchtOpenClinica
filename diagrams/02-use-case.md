# OpenClinica Use Case Diagram

## PlantUML Version

```plantuml
@startuml OpenClinica Use Case
left to right direction
skinparam packageStyle rectangle

title OpenClinica EDC - Use Case Diagram

actor "Site Investigator" as SI
actor "Study Coordinator" as SC
actor "Study Subject" as SS
actor "Data Manager" as DM
actor "Clinical Monitor" as CM
actor "Sponsor" as SP
actor "System Administrator" as SA

rectangle "OpenClinica EDC System" {
    
    package "Subject Management" {
        usecase "Enroll Subject" as UC1
        usecase "Schedule Events" as UC2
    }
    
    package "Data Capture" {
        usecase "Enter Clinical Data" as UC3
        usecase "Enter ePRO Data" as UC4
        usecase "Sign CRF" as UC5
    }
    
    package "Data Quality" {
        usecase "Create Query" as UC6
        usecase "Respond to Query" as UC7
        usecase "Close Query" as UC8
    }
    
    package "Study Configuration" {
        usecase "Configure Study" as UC9
        usecase "Design CRF" as UC10
    }
    
    package "Monitoring" {
        usecase "Monitor Sites" as UC11
        usecase "Perform SDV" as UC12
        usecase "View Reports" as UC13
    }
    
    package "Administration" {
        usecase "Manage Users" as UC14
        usecase "View Audit Trail" as UC15
    }
}

' Site Investigator
SI --> UC1
SI --> UC3
SI --> UC5
SI --> UC7

' Study Coordinator
SC --> UC2
SC --> UC3

' Study Subject (ePRO only)
SS --> UC4

' Data Manager
DM --> UC9
DM --> UC10
DM --> UC6
DM --> UC8

' Clinical Monitor
CM --> UC11
CM --> UC12

' Sponsor
SP --> UC13

' System Administrator
SA --> UC14
SA --> UC15

' Relationships
UC3 ..> UC6 : <<extend>>

@enduml
```

## Mermaid Version

```mermaid
flowchart LR
    subgraph Actors
        SI[Site Investigator]
        SC[Study Coordinator]
        SS[Study Subject]
        DM[Data Manager]
        CM[Clinical Monitor]
        SP[Sponsor]
        SA[System Administrator]
    end
    
    subgraph System["OpenClinica EDC System"]
        subgraph SM["Subject Management"]
            UC1[Enroll Subject]
            UC2[Schedule Events]
        end
        
        subgraph DC["Data Capture"]
            UC3[Enter Clinical Data]
            UC4[Enter ePRO Data]
            UC5[Sign CRF]
        end
        
        subgraph DQ["Data Quality"]
            UC6[Create Query]
            UC7[Respond to Query]
            UC8[Close Query]
        end
        
        subgraph SC2["Study Configuration"]
            UC9[Configure Study]
            UC10[Design CRF]
        end
        
        subgraph MO["Monitoring"]
            UC11[Monitor Sites]
            UC12[Perform SDV]
            UC13[View Reports]
        end
        
        subgraph AD["Administration"]
            UC14[Manage Users]
            UC15[View Audit Trail]
        end
    end
    
    SI --> UC1
    SI --> UC3
    SI --> UC5
    SI --> UC7
    
    SC --> UC2
    SC --> UC3
    
    SS --> UC4
    
    DM --> UC9
    DM --> UC10
    DM --> UC6
    DM --> UC8
    
    CM --> UC11
    CM --> UC12
    
    SP --> UC13
    
    SA --> UC14
    SA --> UC15
```

## Key Changes
- Study Subject only connected to ePRO (not Data Manager)
- Added System Administrator actor
- Simplified use cases (removed redundant ones)
- Reduced arrow complexity
- Removed meta notes from diagram


