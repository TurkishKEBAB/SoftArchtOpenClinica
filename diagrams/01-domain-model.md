# OpenClinica Domain Model

## PlantUML Version

```plantuml
@startuml OpenClinica Domain Model
!theme plain
skinparam linetype ortho
skinparam classAttributeIconSize 0

title OpenClinica Domain Model

package "Clinical Trial Domain" {

    class Study <<Entity>> {
        +studyId: Long
        +name: String
        +identifier: String
        +status: Status
        +oid: String
    }
    
    class Site <<Entity>> {
        +siteId: Long
        +name: String
        +facilityName: String
        +parentStudyId: Long
    }
    
    class Subject <<Entity>> {
        +subjectId: Long
        +uniqueIdentifier: String
        +dateOfBirth: Date
        +gender: char
    }
    
    class StudySubject <<Entity>> {
        +studySubjectId: Long
        +label: String
        +subjectId: int
        +studyId: int
        +enrollmentDate: Date
    }
    
    class Investigator <<Entity>> {
        +investigatorId: Long
        +name: String
        +email: String
        +role: UserRole
    }
    
    class StudyEventDefinition <<Entity>> {
        +studyEventDefId: Long
        +name: String
        +type: String
        +repeating: boolean
    }
    
    class StudyEvent <<Entity>> {
        +studyEventId: Long
        +studySubjectId: int
        +definitionId: int
        +dateStarted: Date
        +status: SubjectEventStatus
    }
    
    class CRF <<Entity>> {
        +crfId: Long
        +name: String
        +status: Status
    }
    
    class CRFVersion <<Entity>> {
        +crfVersionId: Long
        +name: String
        +crfId: int
    }
    
    class EventCRF <<Entity>> {
        +eventCRFId: Long
        +studyEventId: int
        +crfVersionId: int
        +status: Status
    }
    
    class ItemData <<Entity>> {
        +itemDataId: Long
        +eventCRFId: int
        +value: String
    }
    
    class DiscrepancyNote <<Entity>> {
        +discrepancyNoteId: Long
        +entityType: String
        +entityId: int
        +resolutionStatus: Status
    }
    
    class AuditLog <<Entity>> {
        +auditId: Long
        +auditDate: Date
        +entityName: String
        +oldValue: String
        +newValue: String
    }
}

' Core relationships
Study "1" *-- "0..*" Site : contains
Study "1" *-- "1..*" StudyEventDefinition : defines
Site "1" -- "1..*" Investigator : assignedTo
Site "1" *-- "0..*" StudySubject : enrolls

Subject "1" -- "0..*" StudySubject : participatesAs
StudySubject "1" *-- "0..*" StudyEvent : has
StudyEventDefinition "1" -- "0..*" StudyEvent : instanceOf

StudyEvent "1" *-- "0..*" EventCRF : contains
CRF "1" *-- "1..*" CRFVersion : versions
EventCRF "1" --> "1" CRFVersion : uses
EventCRF "1" *-- "1..*" ItemData : captures

ItemData "0..*" -- "0..*" DiscrepancyNote : queries
AuditLog "*" -- "*" : "audits all entities"

@enduml
```

## Mermaid Version

```mermaid
classDiagram
    direction TB
    
    class Study {
        +Long studyId
        +String name
        +String identifier
        +Status status
    }
    
    class Site {
        +Long siteId
        +String name
        +Long parentStudyId
    }
    
    class Subject {
        +Long subjectId
        +String uniqueIdentifier
        +Date dateOfBirth
    }
    
    class StudySubject {
        +Long studySubjectId
        +String label
        +Date enrollmentDate
    }
    
    class Investigator {
        +Long investigatorId
        +String name
        +UserRole role
    }
    
    class StudyEventDefinition {
        +Long studyEventDefId
        +String name
        +boolean repeating
    }
    
    class StudyEvent {
        +Long studyEventId
        +Date dateStarted
        +SubjectEventStatus status
    }
    
    class CRF {
        +Long crfId
        +String name
    }
    
    class CRFVersion {
        +Long crfVersionId
        +String name
    }
    
    class EventCRF {
        +Long eventCRFId
        +Status status
    }
    
    class ItemData {
        +Long itemDataId
        +String value
    }
    
    class DiscrepancyNote {
        +Long discrepancyNoteId
        +String entityType
        +Status resolutionStatus
    }

    Study "1" *-- "0..*" Site : contains
    Study "1" *-- "1..*" StudyEventDefinition : defines
    Site "1" -- "1..*" Investigator : assignedTo
    Site "1" *-- "0..*" StudySubject : enrolls
    Subject "1" -- "0..*" StudySubject : participatesAs
    StudySubject "1" *-- "0..*" StudyEvent : has
    StudyEventDefinition "1" -- "0..*" StudyEvent : instanceOf
    StudyEvent "1" *-- "0..*" EventCRF : contains
    CRF "1" *-- "1..*" CRFVersion : versions
    EventCRF "1" --> "1" CRFVersion : uses
    EventCRF "1" *-- "1..*" ItemData : captures
    ItemData "0..*" -- "0..*" DiscrepancyNote : queries
```

## Key Changes
- Investigator now associated with Site (not Study composition)
- Added StudyEventDefinition (protocol defines events, StudyEvent is instance)
- Subject → StudySubject is "participatesAs" (not composition)
- AuditLog shown as general auditing (not individual connections)
- Simplified attributes


