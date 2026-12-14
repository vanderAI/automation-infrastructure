# Automation Infrastructure

Self-hosted workflows depend on execution, persistent state and platform management. This architecture case study shows why each needs separate verification and what the boundaries imply when diagnosing a failure.

## Service boundaries

The reconstructed architecture separates n8n workflow execution from PostgreSQL and Redis state. Langfuse provides an observability role, and Coolify sits at the management boundary. The diagram leaves precise wiring and ownership of individual databases open.

```mermaid
flowchart LR
  I[Workflow inputs] --> W[n8n workflow runtime]
  W --> P[PostgreSQL state services]
  W --> R[Redis state services]
  W -.-> O[Langfuse observability]
  C[Coolify control plane] -. management boundary .-> H[Docker host environment]
  H -. runtime boundary .-> W
```

| Engineering decision | Practical implication |
| --- | --- |
| Track deployed artifacts and historical source independently. | A historical Git commit documents intent. A deployment record establishes what was observed at capture time. |
| Account for runtime and persistent state separately. | Recreating containers and verifying database or Redis state require distinct evidence. |
| Treat management and observability as separate roles. | Access to a workflow interface establishes neither control-plane recovery nor trace ingestion. |

## Evidence and scope

The December 2026 deployment capture identified these service roles in a Docker environment. The original deployed Compose definition was unavailable at capture. Separately preserved Compose-related source represents a historical design. Recorded checks covered source integrity and archive format. Current service status and recovery outcomes remain unverified.

This edition contains original prose and a reconstructed diagram with a [rights notice](LICENSE). Mohammad Mazloom directed the project. AI assistance contributed to implementation and preparation of the case study.
