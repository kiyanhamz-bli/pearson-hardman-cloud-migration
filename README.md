# Pearson Hardman — On-premises to Azure Migration Lab

A practical, step-by-step infrastructure project based on a fictional law firm. The goal is to build a small on-premises information system, understand how it works, then prepare and demonstrate its migration to Microsoft Azure.

> This is a learning lab. The company, users and data are fictional. The repository records what is actually configured; planned work is clearly identified.

## 1. Lab environment

| Component | Configuration |
|---|---|
| Host | Windows 11 Pro |
| Hypervisor | Hyper-V |
| Domain | `cabinet.local` |
| Domain Controller | `DC01` |
| DC01 IP address | `10.10.10.10` |
| Roles installed | Active Directory Domain Services, DNS |
| Validation | Domain and DNS name resolution tested successfully |

## 2. What has been done

- [x] Created the Windows Server virtual machine in Hyper-V.
- [x] Configured the static IP address of DC01: `10.10.10.10`.
- [x] Installed Active Directory Domain Services.
- [x] Installed and configured DNS.
- [x] Created the `cabinet.local` domain.
- [x] Tested name resolution with `nslookup`.

Detailed steps and the next user/group configuration are in **[the Hyper-V lab notes](lab/hyper-v/README.md)**.

## 3. Fictional users and groups

The lab uses characters from *Suits* as fictional employees:

| User | Role | Planned AD group |
|---|---|---|
| Jessica Pearson | Director | `GG_Direction` |
| Harvey Specter | Lawyer | `GG_Avocats` |
| Louis Litt | Lawyer | `GG_Avocats` |
| Mike Ross | Lawyer | `GG_Avocats` |

**Status:** naming and group design defined; AD account/group creation will be marked complete once performed and tested.

## 4. Next steps

1. Create organizational units, users and security groups in Active Directory.
2. Add a file server and configure shared folders with group-based permissions.
3. Add a Linux application server and a MySQL database.
4. Document the network and dependencies.
5. Assess the infrastructure and choose a migration strategy for each workload.
6. Build the Azure landing zone with Terraform and demonstrate the migration.

## 5. Repository structure

- `lab/hyper-v/` — practical lab steps, commands and configuration.
- `README.md` — project overview and current progress.
- `.gitignore` — excludes local files and sensitive material.
- `LICENSE` — project license.

## Working principle

Keep it simple: one practical step at a time, with the commands, configuration, screenshots or test results that prove what was done. No credentials, secrets or real personal data in this repository.
