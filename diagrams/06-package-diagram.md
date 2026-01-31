# OpenClinica Package Diagram (Development View)

## PlantUML Version

```plantuml
@startuml OpenClinica Package Diagram
skinparam package {
    BackgroundColor<<web>> #B3D9FF
    BackgroundColor<<core>> #B3FFB3
    BackgroundColor<<ws>> #FFFFB3
}

title OpenClinica Package Diagram (Development View)

package "web module" <<web>> {
    package "org.akaza.openclinica.control" as control {
    }
    package "org.akaza.openclinica.controller" as controller {
    }
    package "org.akaza.openclinica.view" as view {
    }
}

package "core module" <<core>> {
    package "org.akaza.openclinica.service" as service {
    }
    package "org.akaza.openclinica.logic" as logic {
    }
    package "org.akaza.openclinica.dao" as dao {
    }
    package "org.akaza.openclinica.bean" as bean {
    }
    package "org.akaza.openclinica.domain" as domain {
    }
}

package "ws module" <<ws>> {
    package "org.akaza.openclinica.ws" as ws {
    }
    package "org.akaza.openclinica.integration" as integration {
    }
}

' Layer dependencies
control --> service
controller --> service
view ..> bean : uses

service --> dao
service --> logic
logic --> dao

dao --> bean
dao --> domain

ws --> service
integration --> service

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    subgraph WEB["web module"]
        control["control<br/>Servlet Controllers"]
        controller["controller<br/>REST Controllers"]
        view["view<br/>View Helpers"]
    end
    
    subgraph CORE["core module"]
        service["service<br/>Business Services"]
        logic["logic<br/>Business Rules"]
        dao["dao<br/>Data Access"]
        bean["bean<br/>Domain Entities"]
        domain["domain<br/>Domain Objects"]
    end
    
    subgraph WS["ws module"]
        ws["ws<br/>Web Services"]
        integration["integration<br/>HL7/CDISC Adapters"]
    end
    
    control --> service
    controller --> service
    view -.-> bean
    
    service --> dao
    service --> logic
    logic --> dao
    
    dao --> bean
    dao --> domain
    
    ws --> service
    integration --> service
```

## Package Details

| Module | Package | Purpose |
|--------|---------|---------|
| web | control | Servlet controllers |
| web | controller | REST controllers |
| web | view | View helpers |
| core | service | Business logic |
| core | logic | Rules, expressions |
| core | dao | Data access |
| core | bean | Domain entities |
| core | domain | Domain objects |
| ws | ws | SOAP/REST APIs |
| ws | integration | HL7/CDISC adapters |

## Key Changes
- Added integration package (HL7, CDISC adapters)
- Removed file counts from diagram (moved to text)
- Fixed view package dependency (uses bean, not DAO)
- Cleaner layout


