# 07 — Security and governance baseline

## Security objectives

Protect confidential information, reduce attack surface, limit privilege, detect suspicious activity and ensure recovery capabilities are testable.

## Control domains

- **Identity and access:** MFA, least privilege, separate admin identities, managed identities where suitable, periodic access review.
- **Network:** minimize public endpoints, segment workloads, restrict management access, document flows and DNS.
- **Data:** classify information, encrypt in transit/at rest where supported, control keys and access, define retention and deletion.
- **Compute:** secure configuration, patching, vulnerability management, endpoint protection and hardened images.
- **Secrets:** never store secrets in source control; use a secure secret-management service for deployed workloads.
- **Logging:** collect relevant identity, platform, network and workload logs; define alert ownership and retention.
- **Governance:** naming, tagging, policy, ownership, budgets and controlled exceptions.
- **Supply chain / IaC:** pin provider versions, review Terraform plans, scan code and protect CI/CD credentials.

## Minimum implementation evidence

For each control, record the configuration, validation method, result, date and known limitation. A policy assignment or a green dashboard alone does not prove that the underlying workload is secure.

## Security disclaimer

This project is an educational engineering case study. It does not constitute a formal security audit, legal opinion, certification or guarantee of regulatory compliance.
