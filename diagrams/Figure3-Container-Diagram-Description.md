# Figure 3: C4 Container Diagram for OpenClinica

## Diagram Description

The C4 Container Diagram shows the four primary containers and their interactions within the OpenClinica EDC Platform:

### Main Containers (within System Boundary):

1. **Web User Interface**
   - Technology: HTML/JavaScript/CSS
   - Responsibility: User interaction layer providing forms, dashboards, and query screens
   - Characteristic: Stateless presentation layer

2. **Application Server**
   - Technology: Java, Spring Framework, Hibernate ORM
   - Responsibility: Orchestrates business logic, validation, compliance enforcement, and audit workflows
   - Role: Central processing and integration point

3. **Clinical Data Repository**
   - Technology: PostgreSQL/Oracle
   - Responsibility: Persistent storage for study data, CRF data, and immutable audit logs
   - Characteristic: Transactional integrity with audit trail support

### External Systems (outside System Boundary):

4. **External Integrations**
   - EHR Systems (FHIR/HL7 integration)
   - Laboratory Information Systems (batch/HL7)
   - Randomization Services (treatment assignment)
   - Email/SMS Notification Providers
   - Statistical Analysis Tools (ODM/CSV export)

## Interaction Patterns

The Web UI communicates with the Application Server via HTTPS/REST APIs. The Application Server manages all business logic and connects to the Clinical Data Repository through secure database connections (SQL/ORM). 

External systems integrate through multiple mechanisms:
- **REST APIs** for EHR and randomization services
- **Batch file exchange** for laboratory data import/export
- **Event-based notifications** via SMTP/API
- **Data exports** in standardized formats (ODM/CSV) for statistical tools

## Architectural Significance

This structure ensures that:
- All data modifications pass through centralized validation
- Audit controls are enforced at the application layer
- External integrations are isolated from direct database access
- Compliance requirements are met through controlled data flows

---

**Diagram File**: `02-C4-Container.puml`

**How to View**: 
- Use PlantUML extension in VS Code (Alt+D)
- Or visit: https://www.plantuml.com/plantuml/uml/
- To export as PNG/SVG: Use PlantUML export functionality
