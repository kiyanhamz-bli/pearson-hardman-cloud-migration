# 01 — Project charter

## Purpose

Design and progressively implement a secure, governed and cost-aware migration of a fictional law firm's on-premises information system to Microsoft Azure. The work demonstrates a complete engineering lifecycle rather than an isolated cloud deployment.

## Business outcomes

- Improve the resilience and recoverability of business-critical services.
- Establish consistent identity, network and access governance.
- Reduce operational fragility and make infrastructure changes repeatable.
- Protect confidential legal and client information.
- Create a documented, supportable cloud operating model.

## Scope

**In scope**
- Current-state discovery and infrastructure assessment.
- Workload and dependency mapping.
- Migration strategy and sequencing.
- Azure tenant/subscription/resource organization and landing-zone design.
- Network, identity, RBAC, security monitoring and governance foundations.
- Terraform-based provisioning and safe deployment practices.
- Backup, disaster recovery, operational validation and cost awareness.

**Out of scope unless explicitly added**
- Real production migration or handling of actual client information.
- Legal/compliance certification or a claim of regulatory compliance.
- Unbounded enterprise-scale implementation beyond the available lab budget.
- Deployment of paid services without an explicit cost review.

## Stakeholders and fictional roles

| Role | Responsibility |
|---|---|
| Managing partner (Jessica Pearson) | Business sponsor and decision authority |
| Partners (Harvey Specter, Louis Litt) | Business requirements and service priorities |
| Associate (Mike Ross) | Representative end-user persona |
| Project engineer | Discovery, architecture, implementation and documentation |

The names are fictional role-play references inspired by a television series; they do not represent real stakeholders.

## Success criteria

- Existing environment and assumptions are documented.
- Every in-scope workload has a proposed disposition and rationale.
- Target architecture includes identity, network, governance, security and operations.
- Terraform code is structured, reviewable and validated before apply.
- Lab outcomes include reproducible steps and evidence.
- Recovery objectives and backup assumptions are explicit.
- Costs and cleanup steps are documented for Azure lab resources.

## Delivery controls

Each work item should have a clear outcome, acceptance criteria, validation evidence and documentation link. Architecture-impacting choices should be recorded as ADRs in `architecture/decisions/`.
