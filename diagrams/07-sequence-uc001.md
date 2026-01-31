# UC-001: Subject Enrollment Sequence Diagram

## PlantUML Version

```plantuml
@startuml UC001 Subject Enrollment
autonumber

actor "Site Investigator" as SI
participant "Web UI" as UI
participant "Study Service" as SS
participant "Database" as DB
participant "Audit Service" as AU

title UC-001: Subject Enrollment

SI -> UI : Open enrollment form
UI -> SS : Get study configuration
SS -> DB : Read study data
DB --> SS : Study config
SS --> UI : Display form

SI -> UI : Enter subject data
UI -> SS : Validate and save
SS -> DB : INSERT study_subject
DB --> SS : Subject ID

opt Randomization required
    SS -> DB : Get treatment assignment
    DB --> SS : Assignment
end

SS -> AU : Log enrollment
AU -> DB : INSERT audit_log
SS --> UI : Success
UI --> SI : Show confirmation

@enduml
```

## Mermaid Version

```mermaid
sequenceDiagram
    autonumber
    
    actor SI as Site Investigator
    participant UI as Web UI
    participant SS as Study Service
    participant DB as Database
    participant AU as Audit Service
    
    SI->>UI: Open enrollment form
    UI->>SS: Get study configuration
    SS->>DB: Read study data
    DB-->>SS: Study config
    SS-->>UI: Display form
    
    SI->>UI: Enter subject data
    UI->>SS: Validate and save
    SS->>DB: INSERT study_subject
    DB-->>SS: Subject ID
    
    opt Randomization required
        SS->>DB: Get treatment assignment
        DB-->>SS: Assignment
    end
    
    SS->>AU: Log enrollment
    AU->>DB: INSERT audit_log
    SS-->>UI: Success
    UI-->>SI: Show confirmation
```

## Key Changes
- Simplified to enrollment only (separate from data capture)
- Reduced participants for clarity
- Randomization shown as optional
- Clear message flow


