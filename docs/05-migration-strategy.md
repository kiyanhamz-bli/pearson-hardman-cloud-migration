# 05 — Workload migration strategy

## Decision framework

Choose a migration disposition per workload after discovery. Do not default to rehost simply because it is easiest to demonstrate.

| Strategy | Meaning | Typical decision driver |
|---|---|---|
| Rehost | Move with minimal application change | Speed, compatibility, limited refactoring budget |
| Replatform | Move to a managed or improved platform with limited redesign | Reduce operational burden without major application rewrite |
| Refactor / re-architect | Modify application architecture | Scalability, resilience, modernization or technical constraints |
| Repurchase / replace | Adopt a suitable SaaS or packaged alternative | Better business fit or lower lifecycle cost |
| Retain | Keep workload where it is for now | Dependency, compliance, latency, cost or timing constraint |
| Retire | Decommission unused capability | Redundancy or no remaining business need |

## Initial hypotheses (not approved decisions)

| Workload | Options to investigate | Evidence needed |
|---|---|---|
| AD DS / DNS | Retain hybrid identity initially; assess managed identity integration | Identity requirements, app dependencies, resilience |
| File services | Rehost temporarily or move to managed file/storage services | SMB needs, ACL semantics, data size, latency |
| Linux application | Rehost as a transition, then assess replatform/refactor | Runtime, architecture, deployment and support |
| MySQL | Rehost or assess Azure Database for MySQL | Compatibility, extensions, performance, HA and backup |
| NAS | Retain, replace or move data to Azure storage | Protocols, capacity, access patterns and retention |
| Backup | Redesign around cloud-native and/or independent backup controls | RPO/RTO, immutability, recovery and cost |

No workload disposition is final until assessment findings and business constraints are documented.

## Migration wave principles

1. Establish governance, identity, network and security foundations.
2. Validate connectivity and operational monitoring with a low-risk workload.
3. Migrate data and application components in dependency-aware waves.
4. Validate application behavior, access controls, performance and recovery.
5. Retain rollback options until business acceptance.
6. Decommission legacy components only after sign-off and retention checks.

## Per-workload runbook

Each runbook must define prerequisites, source/target, data synchronization, downtime, execution steps, validation, rollback, communications, owners and acceptance criteria.
