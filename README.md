# Pearson Hardman | Secure Cloud Migration to Microsoft Azure

![Project status](https://img.shields.io/badge/status-in%20progress-blue)
![Platform](https://img.shields.io/badge/cloud-Microsoft%20Azure-0078D4)
![IaC](https://img.shields.io/badge/IaC-Terraform-7B42BC)
![Focus](https://img.shields.io/badge/focus-Cloud%20%26%20Security-0A7F5C)

> **A hands-on enterprise infrastructure assessment, modernization and secure migration project.**

This repository documents the end-to-end transformation of the fictional **Pearson Hardman** law firm's on-premises information system into a governed, secure and maintainable Microsoft Azure environment.

The project is designed as a realistic engineering case study: understand the business first, assess the existing estate, define migration choices, design the target architecture, then implement and validate it incrementally.

## Project objectives

- Assess a representative on-premises environment and document dependencies, risks and constraints.
- Select an appropriate migration approach per workload (rehost, replatform, refactor, replace or retire).
- Design an Azure landing zone with clear subscription, identity, network, governance and security boundaries.
- Automate repeatable infrastructure deployment with Terraform; evaluate CI/CD automation where appropriate.
- Address operational readiness: monitoring, backup, disaster recovery, cost control and documentation.
- Keep architectural decisions, implementation evidence and limitations traceable.

## Fictional business context

Pearson Hardman is a law firm with a head office and business-critical legal and administrative services. Its information system includes identity services, shared documents, a custom business application, a relational database and backup/storage components. The firm handles confidential client information, so security, availability, integrity and access traceability are central design drivers.

All organization names, people, data and workloads in this case study are fictional. No real client data, credentials, secrets or production configuration should be committed.

## Current lab baseline

The first infrastructure building block has been deployed locally using Hyper-V:

| Component | Current lab value |
|---|---|
| Hypervisor | Microsoft Hyper-V on Windows 11 Pro |
| Domain | `cabinet.local` |
| Domain controller | `DC01` |
| Static IP | `10.10.10.10` |
| Roles | Active Directory Domain Services and DNS |
| Validation | Domain/DNS name resolution tested successfully |

This is a **laboratory baseline**, not a production-ready design. The remaining on-premises workloads are part of the target assessment and will be added/documented as the lab evolves.

## Repository map

| Path | Purpose |
|---|---|
| [docs/](docs/) | Project charter, business context, baseline, assessment, migration and target design |
| [architecture/](architecture/) | Architecture diagrams and Architecture Decision Records (ADRs) |
| [infrastructure/terraform/](infrastructure/terraform/) | Azure infrastructure as code |
| [lab/hyper-v/](lab/hyper-v/) | Local lab topology, build notes and validation |
| [project-management/](project-management/) | Roadmap, work breakdown and delivery tracking |

## Delivery approach

1. **Discover** — define scope, business services, stakeholders and assumptions.
2. **Assess** — inventory assets, map dependencies, classify data and identify risks.
3. **Design** — define target architecture, landing zone, security and migration waves.
4. **Build** — implement the lab and Azure foundations incrementally using reusable code.
5. **Migrate** — execute workload-specific migration runbooks and validate outcomes.
6. **Operate** — document monitoring, backup, recovery, cost management and handover.

## Engineering principles

- Security and least privilege by design.
- Infrastructure as Code, version control and peer-reviewable changes.
- Explicit assumptions; no unsupported claims of production deployment.
- Cost-aware labs: avoid leaving billable Azure resources running unnecessarily.
- Repeatable validation and evidence for each meaningful milestone.
- No secrets in Git: use local environment variables, secure secret stores and sanitized examples.

## Getting started

Start with:
1. [Project charter](docs/01-project-charter.md)
2. [Business context](docs/02-business-context.md)
3. [Current infrastructure baseline](docs/03-current-state.md)
4. [Roadmap](project-management/roadmap.md)

## Status and scope

This is an evolving portfolio/lab project. Only components explicitly marked **implemented and validated** should be considered completed. Proposed Azure architecture and future migration steps are design work until deployment evidence is added.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
