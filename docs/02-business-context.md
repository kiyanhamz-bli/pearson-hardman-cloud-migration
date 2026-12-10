# 02 — Business context and requirements

## Organization

Pearson Hardman is a fictional law firm whose core activities include legal case management, document preparation, client communication, internal collaboration and administrative operations.

## Business priorities

1. Confidentiality of client and case information.
2. Availability of identity, file access and the business application.
3. Integrity and traceability of legal and administrative records.
4. Recoverability after accidental deletion, infrastructure failure or cyber incident.
5. Controlled access based on job responsibilities and need to know.

## Representative personas

| Persona | Typical access need |
|---|---|
| Managing partner | Executive dashboards and broad business oversight |
| Partner / lawyer | Case application and authorized matter documents |
| Associate / lawyer | Assigned matters and collaboration resources |
| IT administrator | Privileged infrastructure administration |
| Support operator | Limited operational access and diagnostics |

These personas are design inputs only. Actual role definitions and permissions must be validated during requirements workshops.

## Initial non-functional requirements

- **Security:** least privilege, strong authentication, privileged access separation, encryption in transit and at rest where supported.
- **Availability:** define service criticality and acceptable downtime before selecting resilience tiers.
- **Recovery:** define RTO/RPO per service with business owners; do not assume one target fits all workloads.
- **Auditability:** centralize relevant platform and workload logs with retention appropriate to the use case.
- **Performance:** establish a baseline before sizing target resources.
- **Cost:** select right-sized services, apply budgets/alerts and shut down nonessential lab resources.
- **Maintainability:** use repeatable deployment, clear ownership and operational runbooks.

## Open questions for discovery

- Number of users, offices and concurrent sessions?
- Data volumes, growth rates and retention requirements?
- Application architecture, dependencies, authentication method and vendor support?
- Database version, size, performance profile and recovery constraints?
- Existing backup coverage, restore test results and off-site copies?
- Internet connectivity, DNS dependencies and any remote-access requirements?
- Business-approved RTO/RPO and maximum tolerable data loss per service?

Answers must be collected or explicitly marked as assumptions before detailed sizing and cost estimates.
