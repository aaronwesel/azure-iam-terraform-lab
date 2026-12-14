# Azure IAM + Terraform Lab

Hands-on Azure identity and infrastructure lab: Entra ID groups, RBAC, conditional
access, and Terraform-provisioned resources. Built to practice and document the
architecture and security work I do in production.

> Replace the placeholders in each section with your own diagrams, screenshots,
> commands, and results.

## Goals

- Model least-privilege access with Entra ID groups and Role-Based Access Control.
- Enforce MFA and sign-in conditions with Conditional Access.
- Provision and tear down the environment with Terraform, not portal clicks.
- Prove the controls work with before/after test results.

## Architecture

```mermaid
flowchart TB
  ADMIN[Admin user] --> CA[Conditional Access policy]
  CA --> MFA[MFA required]
  MFA --> RG[Resource group]
  RG --> RBAC[RBAC: scoped role assignment]
```

## Lab steps

1. **Create the tenant/group structure** — Entra ID security groups per function
   (`lab-admins`, `lab-readers`, `lab-ops`); note how nested groups are handled.
2. **RBAC assignments** — assign Reader / Contributor / User Access Administrator
   at resource-group scope; test denied actions with a second identity.
3. **Conditional Access** — require MFA for admins, block legacy auth, restrict
   sign-in by location/device; test with What If and real sign-ins.
4. **Break-glass account** — cloud-only admin excluded from CA and documented.
5. **Terraform** — define resource group, network, and role assignments in `.tf`;
   run `terraform fmt`, `validate`, `plan`, `apply`, then `destroy`.
6. **Audit** — export sign-in and activity logs, identify a failed policy as an
   example of monitoring.

## Evidence

Add after running the lab:

- `docs/terraform-plan.png` — plan output
- `docs/rbac-denied.png` — access denied test
- `docs/ca-policy.png` — Conditional Access policy export
- `docs/diagram.png` — architecture diagram

## Cleanup

`terraform destroy` and confirm all role assignments and resources are removed.
Document cost controls (budget alert, auto-shutdown) if applicable.

## Lessons learned

- Write down what failed before writing the write-up.
- Terraform state contains sensitive values — never commit it.
