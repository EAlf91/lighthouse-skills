---
name: idp-development
description: >-
  This skill is for actively extending and developing the IDP (Internal Developer Platform) at Lighthouse. It focuses in extending the platform and developing new features.
---

# IDP Repo Structure and Use Cases

The IDP is structured in several repositories, each with its own purpose. The main repositories are:

- onboarding: https://github.com/OttoPaymentHub/lighthouse_idp-github-repositories 

# Onboarding Repository

This acts as central entrypoint for onboarding relevant repositories to the platform. 

The relevant workflow is https://github.com/OttoPaymentHub/lighthouse_idp-github-repositories/blob/main/.github/workflows/onboard-tenant.yml

it acts as central workflow orchestrator that:

One declaration, three execution lanes: filling the "Onboard Tenant" issue
form (or running this workflow manually) opens the three PRs needed to onboard
a new tenant

   1. lighthouse_idp-github-repositories -> local.tenants
       (creates <tenant>_idp-infrastructure from the template repo)
   2. lighthouse_idp-infra -> stages/<environment>.tfvars tenants map
       (ArgoCD AppProject + ApplicationSet + RBAC)
   3. lighthouse_idp-manifests -> <tenant>/<service>/ folder + CODEOWNERS entry
       (rendered from the _template/ skeleton; ArgoCD picks it up on merge)

