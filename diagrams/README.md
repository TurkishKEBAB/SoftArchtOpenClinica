# OpenClinica Architectural Diagrams

All diagrams have both **PlantUML** and **Mermaid** versions in each `.md` file.

## Diagram Inventory

| # | File | Type | Description |
|---|------|------|-------------|
| 1 | [01-domain-model.md](01-domain-model.md) | Class | Domain entities |
| 2 | [02-use-case.md](02-use-case.md) | Use Case | 7 actors, simplified |
| 3 | [03-c4-context.md](03-c4-context.md) | C4 Context | Fixed arrow directions |
| 4 | [04-c4-container.md](04-c4-container.md) | C4 Container | Independent connections |
| 5 | [05-c4-component.md](05-c4-component.md) | C4 Component | All dependencies |
| 6 | [06-package-diagram.md](06-package-diagram.md) | Development View | With integration package |
| 7 | [07-sequence-uc001.md](07-sequence-uc001.md) | Sequence | Enrollment only |
| 8 | [08-state-diagram.md](08-state-diagram.md) | State | Query lifecycle |
| 9 | [09-connectors-view.md](09-connectors-view.md) | Connectors | Unique labels C1-C11 |
| 10 | [10-scalability-as-is.md](10-scalability-as-is.md) | Deployment | Current |
| 11 | [11-scalability-to-be.md](11-scalability-to-be.md) | Deployment | Proposed (NGINX, RabbitMQ) |

## How to View

**PlantUML:** VS Code PlantUML extension → `Alt+D`

**Mermaid:** VS Code Markdown Preview Mermaid → `Ctrl+Shift+V`

## Changes Made

1. **Domain Model** - Investigator→Site (not composition), added StudyEventDefinition
2. **Use Case** - Study Subject only to ePRO, added Sysadmin
3. **C4 Context** - Fixed arrow directions (EHR/Lab INTO system)
4. **C4 Container** - Independent external connections
5. **C4 Component** - Added missing Study Management connection
6. **Package Diagram** - Added integration package
7. **Sequence UC-001** - Simplified to enrollment only
8. **State Diagram** - Renamed, distinct transition labels
9. **Connectors View** - Unique labels, Integration→Services
10. **Scalability As-Is** - Clean layout
11. **Scalability To-Be** - Specific technologies (NGINX, RabbitMQ)


