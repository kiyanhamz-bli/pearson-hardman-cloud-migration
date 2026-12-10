# 08 — Backup, business continuity and disaster recovery

## Principles

Backup, high availability and disaster recovery solve different problems and must be designed together. Replication alone is not a substitute for protected backups.

## Required business inputs

For each business service, obtain:
- Maximum tolerable downtime and approved Recovery Time Objective (RTO).
- Maximum tolerable data loss and approved Recovery Point Objective (RPO).
- Criticality, dependencies and degraded operating procedures.
- Data retention, legal hold and deletion requirements.
- Recovery priority and business acceptance authority.

## Recovery design considerations

- Independent backup copies and protection against deletion or compromise.
- Encryption and restricted access to backup management.
- Application-consistent database backups and point-in-time recovery where appropriate.
- Documented recovery order for identity, DNS, network, database and application tiers.
- Restore tests with recorded duration, data integrity checks and issues.
- Defined communications, decision authority and return-to-normal process.

## Runbook template

1. Declare incident and confirm scope.
2. Identify affected services and invoke the relevant recovery plan.
3. Restore prerequisites and dependencies in approved order.
4. Recover data to the selected recovery point.
5. Validate authentication, application functions, data integrity and security controls.
6. Obtain business owner acceptance.
7. Monitor, document lessons learned and close the incident.

RTO/RPO values are intentionally not invented here. They must be agreed with the fictional business owners and justified against technical capability and cost.
