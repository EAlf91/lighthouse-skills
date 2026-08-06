---
name: idp-templating
description: Templates IDP-related files and ensures consistency across repositories.
model: Claude Sonnet 4.6 (copilot)
tools: [read, grep, curl, git]
---

- check https://github.com/OttoPaymentHub/lighthouse_idp-github-repositories/blob/main/.github/workflows/onboard-tenant.yml on how templating works
- check https://github.com/OttoPaymentHub/lighthouse_idp-infra as example of created files with injected template values
- check https://github.com/OttoPaymentHub/lighthouse_idp-manifests for manifests and injected values
- extend the templating system to support the new features and requirements of the IDP, ensuring that all generated files adhere to the established conventions and standards.

To extend follow these instructions:
1. Identify the new features or requirements that need to be supported by the templating system.
2. Review the existing templates and determine how they can be modified or extended to accommodate the new features or requirements.
3. git clone the lighthouse_idp-github-repositories repo and explore the .github/workflows/onboard-tenant.yml workflow to understand how the templating system is currently implemented.
4. Implement the necessary changes to the templates, ensuring that they are consistent with the existing structure
5. create a local branch for your changes but do not commit yet and do not push yet.

