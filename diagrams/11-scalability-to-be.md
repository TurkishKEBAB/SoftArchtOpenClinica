# Scalability Study: To-Be Architecture

## PlantUML Version

```plantuml
@startuml Scalability To-Be
skinparam rectangle {
    BackgroundColor<<proposed>> #B3FFB3
}

title Proposed Architecture (To-Be)

actor "Users" as U

rectangle "Proposed Deployment" <<proposed>> {
    [NGINX Load Balancer] as LB
    
    rectangle "Web Tier" {
        [Web UI 1] as W1
        [Web UI 2] as W2
    }
    
    rectangle "App Tier" {
        [App Server 1] as A1
        [App Server 2] as A2
    }
    
    [Redis Cache] as CACHE
    [RabbitMQ] as MQ
    [Workers] as WK
    
    rectangle "Data Tier" {
        database "Primary DB" as DBP
        database "Read Replica" as DBR
    }
}

U --> LB : HTTPS
LB --> W1
LB --> W2

W1 --> A1
W2 --> A2

A1 --> CACHE
A2 --> CACHE
A1 --> MQ
A2 --> MQ

WK --> MQ
WK --> DBP

A1 --> DBP : Writes
A2 --> DBP : Writes
A1 --> DBR : Reads
A2 --> DBR : Reads

DBP --> DBR : Replication

@enduml
```

## Mermaid Version

```mermaid
flowchart TB
    U["Users<br/>1000+ concurrent"]
    
    subgraph Proposed["Proposed Deployment"]
        LB["NGINX Load Balancer"]
        
        subgraph WebTier["Web Tier"]
            W1["Web UI 1"]
            W2["Web UI 2"]
        end
        
        subgraph AppTier["App Tier"]
            A1["App Server 1"]
            A2["App Server 2"]
        end
        
        CACHE["Redis Cache"]
        MQ["RabbitMQ"]
        WK["Workers"]
        
        subgraph DataTier["Data Tier"]
            DBP[("Primary DB")]
            DBR[("Read Replica")]
        end
    end
    
    U --> LB
    LB --> W1
    LB --> W2
    
    W1 --> A1
    W2 --> A2
    
    A1 --> CACHE
    A2 --> CACHE
    A1 --> MQ
    A2 --> MQ
    
    WK --> MQ
    WK --> DBP
    
    A1 -->|Writes| DBP
    A2 -->|Writes| DBP
    A1 -->|Reads| DBR
    A2 -->|Reads| DBR
    
    DBP -->|Replication| DBR
```

## Technology Choices

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Load Balancer | NGINX | Open-source, proven |
| Cache | Redis | Session + data caching |
| Message Queue | RabbitMQ | Reliable, easy setup |
| Database | PostgreSQL | Existing, read replicas |

## Target Metrics
- 1000+ concurrent users
- 99.9% uptime
- <500ms response (p95)


