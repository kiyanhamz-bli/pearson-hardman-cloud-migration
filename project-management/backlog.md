# Initial project backlog

Use GitHub Issues as the execution source of truth. This file is a high-level index and should be updated as the backlog evolves.

## Foundation
- [ ] Review repository metadata, topics and security settings.
- [ ] Add architecture diagram conventions and ADR template.
- [ ] Record Hyper-V virtual switch and VM sizing details.
- [ ] Add sanitized DC01 build and validation procedure.

## On-premises lab
- [ ] Design and deploy file server; validate share and NTFS permissions.
- [ ] Deploy Linux application server and document runtime.
- [ ] Deploy MySQL and document application/database connectivity.
- [ ] Represent NAS and backup workflows in the lab.
- [ ] Produce a complete network and dependency diagram.

## Assessment and migration
- [ ] Create workload inventory with owners, versions and utilization.
- [ ] Classify data and define service criticality.
- [ ] Build evidence-based risk register.
- [ ] Compare migration options for each workload.
- [ ] Define migration waves, test plan and rollback approach.

## Azure
- [ ] Define landing-zone scope and subscription model.
- [ ] Design identity, RBAC and privileged access.
- [ ] Design network topology, DNS and private access.
- [ ] Implement Terraform foundation and validation workflow.
- [ ] Add cost budgets, tags and resource cleanup guidance.
- [ ] Implement logging, backup and recovery foundations.

## Delivery and operations
- [ ] Define service-level RTO/RPO with business assumptions.
- [ ] Create workload migration runbooks.
- [ ] Test restore and document measured recovery.
- [ ] Publish as-built diagrams and final technical report.
