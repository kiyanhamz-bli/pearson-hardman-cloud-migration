# 04 — Infrastructure assessment and risk register

## Assessment method

Assess each workload across business criticality, technical condition, security posture, dependencies, data sensitivity, recoverability, performance and migration complexity.

Use evidence-based ratings. If evidence is unavailable, mark the item **unknown** rather than assigning an arbitrary score.

## Initial risk hypotheses

These are prompts for validation, not confirmed findings.

| ID | Potential risk | Impact | Evidence required | Candidate treatment |
|---|---|---|---|---|
| R-01 | Single identity/DNS dependency | Authentication and name-resolution outage | AD topology, backup and recovery tests | Resilience and recovery design |
| R-02 | Excessive file-share permissions | Unauthorized access to confidential matters | Share/NTFS ACL review | RBAC and access recertification |
| R-03 | Unverified database recovery | Data loss or prolonged outage | Backup logs and restore tests | Consistent backups and restore drills |
| R-04 | Application/database coupling | Migration downtime or incompatibility | Dependency and version assessment | Compatibility testing and migration wave |
| R-05 | Incomplete logging | Delayed detection and investigation | Log-source and retention inventory | Centralized monitoring |
| R-06 | Uncontrolled cloud spend | Budget overrun | Resource inventory and pricing assumptions | Budgets, alerts, tagging and cleanup |

## Workload assessment template

For every workload, record:
- Business owner and supported business process.
- Data classification and regulatory/contractual constraints.
- Current platform, version, support lifecycle and utilization.
- Dependencies, interfaces, protocols and authentication.
- Availability, RTO, RPO and maintenance window.
- Backup, retention, restore evidence and security controls.
- Migration complexity, blockers and target disposition.

## Risk treatment

Each risk should have an owner, likelihood, impact, treatment, due date and residual-risk decision. The risk register should be updated as evidence is collected and design decisions are made.
