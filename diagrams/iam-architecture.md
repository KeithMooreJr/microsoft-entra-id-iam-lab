
# Microsoft Entra ID — IAM Architecture

## Architecture Overview

This diagram illustrates the logical architecture of the Microsoft Entra ID IAM lab, including identity administration, role-based access control, enterprise application assignments, access validation, and audit monitoring.

```mermaid
flowchart TD
    A[IAM Administrator]
    B[Test User - Chris Green]
    C[Microsoft Entra ID]
    D[Directory Role Management]
    E[Application Administrator Role]
    F[Enterprise Application Access Controls]
    G[Finance Portal - IAM Lab]
    H[Microsoft My Apps]
    I[Microsoft Entra Audit Logs]
    J[Security Investigation and Audit Evidence]

    A -->|Manages identities| C
    B -->|User identity| C
    C --> D
    D -->|Assign or remove role| E
    C --> F
    F -->|Grant or revoke assignment| G
    G -->|Application visibility| H
    B -->|Validate visibility| H
    D -.->|Administrative events| I
    F -.->|Access assignment events| I
    I --> J

    classDef identity fill:#475569,color:#fff,stroke:#334155
    classDef platform fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef control fill:#7c3aed,color:#fff,stroke:#6d28d9
    classDef application fill:#0d9488,color:#fff,stroke:#0f766e
    classDef audit fill:#b45309,color:#fff,stroke:#92400e

    class A,B identity
    class C platform
    class D,E,F control
    class G,H application
    class I,J audit
```

## Architecture Components

| Component | Responsibility |
|---|---|
| IAM Administrator | Identity and access administration |
| Test User | Simulated employee identity |
| Microsoft Entra ID | Centralized identity and directory management |
| Directory Roles | Administrative authorization |
| Application Administrator | Application management privileges |
| Enterprise Application Controls | Application access assignment and revocation |
| Finance Portal | Simulated enterprise financial application |
| Microsoft My Apps | User-facing application visibility validation |
| Audit Logs | Identity and access event monitoring |

## Identity Lifecycle Workflow

```mermaid
flowchart TD
    A[Provision Test Identity]
    B[Validate Restricted Permissions]
    C[Assign Administrative Role]
    D[Configure Enterprise Application]
    E[Grant Application Access]
    F[Validate Application Visibility]
    G[Investigate Audit Logs]
    H[Revoke Application Assignment]
    I[Remove Administrative Role]
    J[Validate Final Access State]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J
```

## Security Design Principles

- Role-based access control
- Principle of least privilege
- Controlled administrative authorization
- Application access restrictions
- Identity lifecycle management
- Auditability and accountability
- Access revocation and validation

## Architecture Scope

This architecture represents a controlled, non-production IAM lab. Application validation was performed through Microsoft Entra ID assignments and Microsoft My Apps visibility. End-to-end authentication to a production financial application was outside the scope of this project.
