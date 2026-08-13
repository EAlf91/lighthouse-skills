---
name: aws-iac-security-findings
description: >-
  Use when triaging or fixing AWS IaC security scanner findings (Wiz, CodeQL
  IaC analysis, Checkov, tfsec, etc.) in Terraform/CloudFormation — especially
  IAM policies flagged for "allows all actions/resources", missing conditions,
  privilege escalation, or similar hygiene findings (S3 ACLs, missing
  workflow permissions, DynamoDB/GuardDuty flags). Provides a decision
  tree and battle-tested condition/statement patterns instead of guessing.
---

# AWS IaC Security Findings — Common Fixes

Distilled from a real remediation pass (Wiz + GitHub code scanning) on an AWS
Organizations management-account Terraform repo. Use this as a checklist
*before* reaching for "just dismiss it" or "just remove the permission".

## Decision tree for "IAM/KMS policy allows all actions/resources"

1. **Can the action target a specific resource ARN?**
   Check the AWS Service Authorization Reference for the action's
   "Resource types" column. If it lists a concrete resource type
   (not just "*"), scope `Resource` to a real ARN or ARN pattern instead of
   using a condition. This is always the strongest fix — prefer it first.

2. **If a real Resource ARN isn't feasible** (e.g. many yet-to-exist role
   names, dynamic naming, cross-cutting management role), **add a
   `Condition` scoping the account instead of leaving `Resource: "*"`
   unconditioned:**
   - For IAM/S3/DynamoDB/most services: `aws:ResourceAccount` (StringEquals)
     — scopes the *resource's* account.
   - For KMS specifically: `kms:CallerAccount` — scopes the *caller's*
     account (KMS key policies are the resource itself, so
     `aws:ResourceAccount` doesn't make sense there; use `kms:CallerAccount`).
   - For "who is allowed to call this identity policy" (rare — normally
     handled by the trust policy instead): `aws:PrincipalAccount` /
     `aws:PrincipalOrgID` / `aws:PrincipalArn`.

   This is the single most valuable trick in this whole doc: **scanners
   flag unconditioned wildcards; a same-account condition satisfies them
   without limiting real functionality**, since almost all these roles only
   ever need to touch resources in their own account anyway.

3. **⚠️ CAVEAT — before you ship a condition, check if every action in the
   statement actually populates that condition key:**
   Some actions have **no resource-level permission support at all**
   (Service Auth Reference lists "Resource types: none", `Resource` must be
   `"*"`) — e.g. `iam:ListRoles`, `iam:CreateServiceLinkedRole`,
   `kms:ListAliases`, `s3:ListAllMyBuckets`, `organizations:List*/Describe*`,
   `ec2:DescribeAccountAttributes`. For these, AWS never populates
   `aws:ResourceAccount`/`kms:CallerAccount` in the request context.

   With a **strict** condition operator (`StringEquals`), a missing context
   key evaluates to **false** → the whole statement doesn't match → the
   call is **implicitly denied**. This silently breaks the pipeline/role for
   just those actions, while the terraform apply/plan appears to succeed.

   **Fix: use the `...IfExists` variant of the condition operator**
   (e.g. `StringEqualsIfExists` instead of `StringEquals`). Per AWS docs
   ([Condition operators — `...IfExists`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html#Conditions_IfExists)):
   > "If the key is not present, evaluate the condition element as true."

   This keeps one statement, still enforces the account scoping for every
   action that supports it, and simply doesn't apply the restriction to the
   handful of actions that can't have it — instead of needing a second,
   fully unconditioned statement (which works but is less elegant/auditable,
   and easy to forget to scope later if the action set changes).

   AWS's own worked example for `...IfExists` is exactly this failure mode:
   a single statement covering `ec2:RunInstances` plus its dependent
   describe-actions, where only some of the involved resources have the
   `ec2:InstanceType` context key.

4. **When truly nothing works** (action has no resource ARN *and* no
   meaningful condition key — e.g. `organizations:Describe*` from a
   cross-account org-management role): leave `Resource: "*"` unconditioned
   and document it explicitly as accepted risk in a findings-tracking doc,
   rather than silently ignoring the finding. Don't waste time trying to
   force a condition onto an action that structurally can't support one —
   verify via the Service Authorization Reference first, not by guessing.

## Privilege escalation findings (`iam:PutRolePolicy`, `AttachRolePolicy`,
`CreatePolicyVersion`, etc. with `Resource: "*"`)

Account-scoping a `Resource: "*"` statement (see above) does **not** stop a
role from widening *its own* permissions — the role's own ARN is in the same
account, so the condition still matches. If a role legitimately needs these
actions to manage *other* IAM resources across an account, add a **separate
explicit `Deny` statement**, scoped to the role's own ARN (and its own
managed-policy ARNs for `CreatePolicyVersion`/`DeletePolicy`), blocking:
`iam:PutRolePolicy`, `AttachRolePolicy`, `DetachRolePolicy`,
`DeleteRolePolicy`, `UpdateAssumeRolePolicy`, `CreatePolicyVersion`,
`DeletePolicyVersion`, `DeletePolicy`.

Explicit `Deny` always wins over `Allow` in IAM policy evaluation, so the
role keeps full ability to administer *other* roles/policies but can never
self-escalate. Hardcode the role/policy ARNs in the deny statement (don't
reference the Terraform resource that the same policy document is attached
to) to avoid a dependency cycle.

## Other quick, low-risk fixes seen repeatedly

- **S3 bucket uses ACLs** (`aws_s3_bucket_acl` present): if
  `aws_s3_bucket_ownership_controls` with `object_ownership =
  "BucketOwnerEnforced"` is already set (or gets added), ACLs are disabled
  account-wide for that bucket anyway — the `aws_s3_bucket_acl` resource is
  vestigial and safe to delete. Check for any `depends_on` references to it
  first.
- **GitHub Actions workflow missing `permissions:` block**: add a top-level
  `permissions: contents: read` (or the minimum the workflow actually needs)
  — almost always a pure no-risk fix.
- **DynamoDB `deletion_protection_enabled` / stream not enabled**: only a
  real improvement for tables holding meaningful state. For a pure
  Terraform-state-lock table (single `LockID` item, no consumers), this is
  reasonably dismissed as false positive/not-applicable rather than fixed —
  confirm with the team before flipping it, since deletion protection does
  add friction if the table ever needs to be deliberately recreated.
- **`AdministratorAccess` attached directly**: often an intentional
  break-glass/PAM construct (SSO permission set, temp elevated-access role).
  Don't remove reflexively — check if it's trust-scoped (e.g.
  `aws:PrincipalArn` `StringLike` restricted to specific admin/break-glass
  roles) and treat as accepted risk if so, but flag overly broad wildcard
  trust conditions (e.g. `*admin*`) for tightening.
- **IAM user has inline policies / not in a group**: correct fix requires
  converting to `aws_iam_policy` + `aws_iam_group` +
  `aws_iam_user_group_membership`, which changes Terraform resource
  addresses (state migration). Don't bundle into an unrelated security
  pass — track as its own follow-up.

## Workflow tips

- Always check the **Service Authorization Reference**
  (`docs.aws.amazon.com/service-authorization/latest/reference/...`) for an
  action's supported resource types and condition keys before assuming a
  condition will work — don't guess from memory alone for anything
  safety-critical.
- After adding conditions to raw JSON policy documents (CloudFormation /
  `jsonencode` / heredoc), run `terraform fmt -check` and push to CI to get
  a real `terraform plan` validation — local `terraform validate` often
  fails on version mismatches in these repos, so CI is the actual gate.
- When multiple GitHub PR branches may already address the same findings
  (e.g. a previous person's WIP branch), check open PRs first
  (`gh pr list --search "<ticket>"`) before re-doing the work from scratch.
- Track findings status (Fixed / Dismissed+reason / Accepted risk / Pending)
  in a checked-in markdown doc next to the code — makes it trivial to answer
  "what's left" later and gives reviewers the reasoning, not just the diff.
