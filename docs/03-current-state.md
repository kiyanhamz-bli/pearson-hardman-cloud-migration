# 03 — Current-state infrastructure baseline

## Known local lab

The first lab component has been configured on a Windows 11 Pro workstation using Hyper-V.

| Item | Observed value | Status |
|---|---|---|
| Hypervisor | Hyper-V | Configured |
| VM | DC01 | Created and installed |
| Operating system | Windows Server (version to be recorded) | Installed |
| Domain | `cabinet.local` | Configured |
| Static address | `10.10.10.10` | Configured |
| Directory role | Active Directory Domain Services | Installed/configured |
| Name resolution | DNS | Installed/configured |
| Validation | Domain/DNS lookup | Reported successful |

The local domain label `cabinet.local` is the current lab naming choice. It is not a recommendation for a new production AD namespace; production naming must be designed separately.

## Representative on-premises estate to assess

The scenario includes the following systems. These are the initial scenario inventory, not yet evidence that every server has been built in the local lab.

| Workload | Function | Key dependencies / questions |
|---|---|---|
| AD DS + DNS | Identity and internal name resolution | Domain join, authentication, DNS zones, replication |
| File server | Shared legal and administrative documents | NTFS/share permissions, data volume, access patterns |
| Custom Linux application | Internal business application | Runtime, web tier, authentication, integrations |
| MySQL database | Structured application data | Version, schema, size, HA, backup and consistency |
| NAS | Shared storage / secondary repository | Protocols, capacity, access and retention |
| Backup server | Backup orchestration and repository | Coverage, immutability, off-site copy, restore tests |

## Discovery checklist

- Record hostname, OS/version, IP/subnet, CPU/RAM/storage and owner.
- Identify business service, data classification and service criticality.
- Map inbound/outbound connections, ports, DNS and authentication dependencies.
- Capture versions, support status, licensing and operational constraints.
- Document backup schedule, retention, restore evidence and dependencies.
- Measure utilization and performance before target sizing.
- Record findings with date, source and confidence level.

## Evidence standard

For each implemented lab component, add sanitized configuration excerpts, screenshots or command outputs under the relevant `lab/` directory. Do not commit credentials, private keys, real client data or unredacted personal information.
