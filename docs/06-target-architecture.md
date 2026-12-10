# 06 — Target architecture principles

## Design goals

- Separate management, identity, connectivity and workload concerns.
- Use least privilege and role separation for human and workload identities.
- Prefer private connectivity and minimize public exposure.
- Centralize policy, activity logging, security signals and cost visibility.
- Make the architecture modular and deployable through Terraform.
- Match resilience and service tiers to measured business requirements.

## Conceptual Azure structure

The detailed topology will be produced after discovery. The initial design will evaluate:

- Microsoft Entra ID tenant and governance boundaries.
- Management groups and subscription strategy appropriate to the lab scale.
- Resource groups organized by lifecycle and responsibility.
- Hub-and-spoke or a simpler network topology justified by actual connectivity needs.
- Virtual networks, subnets, route controls, NSGs and private endpoints where appropriate.
- Azure RBAC, managed identities and privileged access controls.
- Centralized logging, monitoring, security posture and alerting.
- Backup, recovery and cost management.

## Illustrative logical layers

| Layer | Responsibility |
|---|---|
| Governance | Management groups, policy, naming, tags and budgets |
| Identity | Entra ID, RBAC, privileged access and workload identities |
| Connectivity | VNet, subnets, routing, DNS and controlled ingress/egress |
| Workloads | Application, database, file and integration services |
| Security operations | Logs, monitoring, alerts and security posture |
| Resilience | Backup, restore, replication and disaster recovery |

## Architecture diagrams

Store editable source files and exported diagrams in `architecture/diagrams/`. Every diagram should include a title, date, scope, legend and clear distinction between existing and proposed components.

## Architecture decisions

Use Architecture Decision Records in `architecture/decisions/`. Each ADR should capture context, options, decision, consequences, security impact and cost/operational trade-offs.
