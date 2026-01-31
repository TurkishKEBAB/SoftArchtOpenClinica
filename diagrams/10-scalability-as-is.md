# Scalability Study: As-Is Architecture

## PlantUML Version

```plantuml
@startuml Scalability As-Is
skinparam rectangle {
    BackgroundColor<<current>> #FFB3B3
}

title Current Architecture (As-Is)

actor "Users" as U

rectangle "Current Deployment" <<current>> {
    [Web UI] as WUI
    [App Server] as APP
    database "Database" as DB
}

U --> WUI : HTTPS
WUI --> APP : HTTP
APP --> DB : JDBC

note right of APP
  Single instance
  Stateful sessions
  Single point of failure
end note

note right of DB
  Single instance
  No read replicas
end note

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    U["Users<br/>~100 concurrent"]
    
    subgraph Current["Current Deployment"]
        WUI["Web UI"]
        APP["App Server<br/>Single instance"]
        DB[("Database<br/>Single instance")]
    end
    
    U -->|HTTPS| WUI
    WUI -->|HTTP| APP
    APP -->|JDBC| DB
```

## Current Limitations

| Component | Issue | Impact |
|-----------|-------|--------|
| App Server | Single instance | Single point of failure |
| App Server | Stateful sessions | Cannot scale horizontally |
| Database | Single instance | No read scaling |
| Database | No replicas | No failover |

## Capacity
- ~100 concurrent users
- 98.5% uptime


