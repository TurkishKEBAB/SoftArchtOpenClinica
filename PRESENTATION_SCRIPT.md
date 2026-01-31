# OpenClinica Architecture Presentation Script

---

## Introduction

Good morning everyone. Today I will present the architectural views of OpenClinica, which is an Electronic Data Capture system used in clinical trials. We'll explore Chapter 3, covering all architectural diagrams, and the first page of Chapter 5, which discusses scalability.

Let's begin.

---

## Slide 1: C4 Context Diagram

Let me start with the big picture. This is our C4 Context Diagram, showing OpenClinica and its ecosystem.

As you can see, OpenClinica serves seven different user roles. We have Site Investigators who enter clinical data and sign case report forms. Study Coordinators schedule patient visits. Study Subjects themselves can enter patient-reported outcome data through the ePRO interface. Data Managers design the CRFs and manage data queries. Clinical Monitors perform source data verification. Sponsors view reports. And finally, System Administrators manage users and system configuration.

Now, looking at the external systems, OpenClinica integrates with five different types of external systems. It receives patient data from EHR systems using HL7 FHIR protocol. It imports lab results from Laboratory Information Systems using HL7 version 2. It connects to Randomization systems via REST API to get treatment assignments. It sends notifications through Email services using SMTP. And it exports data to Statistical analysis tools using the CDISC ODM standard format.

The key point here is that OpenClinica acts as a central hub in the clinical trial ecosystem, connecting human users with various healthcare IT systems.

---

## Slide 2: C4 Container Diagram

Now let's zoom in. This Container Diagram shows the internal structure of OpenClinica.

The system follows a classic three-tier architecture. At the presentation tier, we have the Web UI built with JSP, HTML, and JavaScript. This layer is stateless, which is important for scalability. In the middle tier, we have the Application Server running on Java, Spring Framework, and Tomcat. This is where all business logic resides. At the data tier, we have PostgreSQL as our Clinical Database for persistent storage.

Let me explain the data flow. Clinical users access the Web UI through HTTPS. The Web UI communicates with the Application Server through HTTP REST APIs. The Application Server persists data to the database using JDBC and SQL.

For external integrations, notice that each external system has an independent connection to our Application Server. EHR systems send patient data through HL7 FHIR. Lab systems send results via HL7 v2 batch files. The Randomization system communicates through REST. Our system sends email notifications via SMTP and exports data to statistics tools in CDISC ODM format.

The important architectural decision here is the stateless web tier, which enables horizontal scaling when needed.

---

## Slide 3: C4 Component Diagram

Let's drill down further into the Application Server to see its internal components.

The Application Server contains seven major Spring-based components. First, we have Authentication using Spring Security, which provides centralized security and access control. Second, Study Management service handles CRF design and study configuration. Third, Data Entry service manages all data capture operations. Fourth, Query Management handles discrepancy notes and data queries. Fifth, the Audit Trail service logs all critical operations for regulatory compliance. Sixth, the Reporting service generates various reports. And finally, Integration service manages all external system communications.

Looking at the dependencies, notice how Data Entry depends on both Study Management and Audit Trail. This makes sense because data entry needs study configuration and every data entry operation must be logged for audit purposes. Similarly, Query Management also depends on Audit Trail because query creation and resolution must be tracked. The Reporting service depends on Study Management to understand study structure. And all Integration operations go through the business services layer to maintain proper separation of concerns.

All components have direct database access through the DAO pattern, and all external integrations are managed by the Integration component.

---

## Slide 4: Package Diagram

Moving to the development view, this Package Diagram shows how the code is organized.

OpenClinica is structured into three main modules. The web module contains the presentation layer packages: control for servlet controllers, controller for REST controllers, and view for presentation helpers.

The core module is the heart of the system. It contains service for business services, logic for business rules, dao for data access objects, and bean and domain packages for domain entities and objects. This is where all the business logic lives.

The ws module handles web services and external integrations. It includes ws for SOAP web services and integration for HL7 and CDISC adapters.

The dependency flow is clean and follows layered architecture principles. Both web and ws modules depend on the core module's service layer. Services depend on logic and dao. And dao depends on beans and domain objects. This separation ensures that business logic is centralized in the core module and can be reused by both the web interface and web services.

---

## Slide 5: Sequence Diagram - Subject Enrollment

Now let's see the system in action. This sequence diagram shows UC-001, the Subject Enrollment use case.

The flow begins when a Site Investigator opens the enrollment form. The Web UI requests the study configuration from the Study Service, which retrieves it from the database. The form is then displayed to the user.

Next, the investigator enters the subject data. The Web UI sends this to the Study Service for validation and saving. The service performs an INSERT into the study_subject table and receives a new subject ID from the database.

If the study requires randomization, the system retrieves the treatment assignment from the database at this point. This is optional and depends on the study type.

Before returning success to the user, the Study Service logs the enrollment action through the Audit Service. The Audit Service inserts a record into the audit log table. Only then does the system show the confirmation message to the investigator.

The critical point here is that every enrollment is audited. This is a regulatory requirement in clinical trials. All actions must be traceable.

---

## Slide 6: State Diagram - Query Resolution

This state diagram illustrates the lifecycle of a Discrepancy Note, which is how data quality issues are managed.

A query starts in the NEW state when created by a Data Manager. It then transitions to OPEN when assigned to a Site Investigator. The site is now responsible for responding.

When the site submits a response, the query moves to ANSWERED state. Now the Data Manager reviews the response. If the Data Manager accepts the response, the query is CLOSED. However, if the response is not satisfactory, the query goes back to OPEN, and the site must provide a better answer. This creates an iterative loop for quality assurance.

There's also an escalation path. If the Data Manager cannot resolve the query with the site, it can be ESCALATED to the Sponsor. Once the sponsor resolves it, the query is CLOSED.

This workflow ensures data quality through a structured resolution process. The fact that queries can go back from ANSWERED to OPEN shows that the system enforces rigorous data quality standards.

---

## Slide 7: Connectors View

This Connectors View provides a complete inventory of all system connections.

We have identified eleven distinct connectors. Let me walk through them. C1 connects browsers to the Web UI using HTTPS. C2 links the Web UI to Controllers using HTTP REST. C3 and C4 are internal method calls within the application tier. C5 connects the DAO layer to the database via JDBC. C6 is another internal connection from Integration Adapters to Business Services.

The external connectors are C7 through C11. C7 brings patient data from EHR systems via HL7 FHIR. C8 imports lab results using HL7 v2. C9 receives randomization assignments through REST. C10 sends emails via SMTP. And C11 exports data to statistics tools as files.

Notice how all external integrations are routed through the Integration Adapters component. This provides a centralized gateway for external communications and makes it easier to add new integrations or modify existing ones.

The architecture clearly separates internal connectors, which use method calls within the same JVM, from external connectors, which use network protocols.

---

## Slide 8: Current Architecture - As-Is

Now let's discuss scalability. This is from Chapter 5, showing our current architecture.

The current deployment is quite simple. Users connect to the Web UI via HTTPS, which communicates with a single Application Server instance over HTTP, which then connects to a single Database instance via JDBC.

This architecture has several limitations. First, the Application Server is a single instance, creating a single point of failure. If it goes down, the entire system is unavailable. Second, the application uses stateful sessions, which prevents horizontal scaling. We cannot simply add more application servers because session state is stored in memory on the server. Third, the database is a single instance with no read replicas, creating a read bottleneck. And fourth, there is no failover mechanism for high availability.

Currently, the system supports approximately one hundred concurrent users with 98.5 percent uptime. While this may be acceptable for small to medium-sized studies, it's not sufficient for enterprise-scale deployments. 98.5 percent uptime means roughly 5.5 days of downtime per year, which is not acceptable for mission-critical systems that typically require 99.9 percent or higher availability.

The stateful sessions are the main blocker for horizontal scaling. The database bottleneck also limits performance as the number of users grows.

---

## Conclusion

To summarize, we've explored OpenClinica's architecture through multiple views. The Context Diagram showed us the ecosystem and stakeholders. The Container and Component Diagrams revealed the three-tier architecture and internal components. The Package Diagram illustrated the code organization. The Sequence and State Diagrams demonstrated the system behavior. The Connectors View provided the complete integration picture. And finally, the As-Is architecture highlighted current limitations and the need for improvement.

OpenClinica is a well-structured system following established architectural patterns, but there is room for enhancement in scalability and high availability.

Thank you for your attention. I'm happy to answer any questions.

---

**Presentation Duration:** Approximately 15 minutes
**Total Slides:** 8 diagrams + intro/conclusion
