# 02 | Existing engineering platform

Reported working model, not a deployed inventory or an authoritative security diagram.

## AWS Toolchain

Vesper exposes a standardized AWS-native delivery mechanism to internal customers. The logical pattern contains a central Toolchain account and environment-specific Dev, Staging and Prod accounts. This is an account-role pattern, not the total count of accounts in the organization.

| Component | Role in the reported system |
|---|---|
| GitHub Enterprise | Source repositories, branch/ref/version, approved changes and customer-provided commands. |
| CodeConnections | GitHub source integration where supported. |
| S3 / EventBridge | Alternative source/event path in regions or scenarios where the normal source path is unavailable. |
| CodePipeline | Central pipeline orchestration in the Toolchain account. |
| CodeBuild | Build execution and environment-specific plan/deploy executors. |
| CodeArtifact | Package/dependency capability. |
| S3 | Controlled intermediate builds/plans and artifacts; access is scoped. |
| IAM / STS | Explicit execution identities, approval-controlled cross-account access and roles. |
| CloudWatch and CodePipeline status | Execution logs and stage status under separate access controls. |
| Terraform / Terragrunt | Versioned IaC and environment configuration. |

### Customer/platform contract

Customers own their application code and build/deployment commands in predefined buildspec files in their repositories. Vesper owns the standard pipeline architecture, environment execution resources, configured file/path conventions and security contract. CodeBuild executes commands using an environment-specific role and, where applicable, its approved VPC context. Customers are not expected to understand all underlying GitHub Actions, AWS service wiring or IAM complexity to use the platform successfully.

Typical logical flow:

```text
Customer repository / approved source
  -> central CodePipeline
  -> central build / approved artifact handling
  -> environment-specific execution
  -> protected promotion / deployment when applicable
```

A buildspec does not confer authority beyond the executor's effective permissions. Exact buildspec names, pipeline YAML, module layout, event configuration, regions and artifact paths are not available here.

## Repositories and release model

| Repository | Reported role |
|---|---|
| Catalog | Reusable Toolchain infrastructure and versioned module capabilities. Releases/tags act as consumption contracts. In testing design, candidate code, test rules and test definitions reside here. |
| Workshop | Development/candidate-side deployment configurations and workflows. Consumes Catalog versions using Terraform/Terragrunt. Supports plan/apply/destroy; described environment hierarchies include test and production organization configurations. Verify actual paths. |
| Runtime | Controlled trusted production-side deployment configuration and release consumption. Protected main branch and privileged human approval for promotion. |

The described version-pinning convention selects an approved Catalog release via environment configuration (e.g., `catalog_version`), rather than consuming arbitrary latest commits. Verify the exact tag format, paths and deployment configuration in the live repo.

Separate Catalog release/versioning from Workshop-to-Runtime promotion. Release Please has been discussed/used for release PRs and tags, and synchronization workflows move changes toward Runtime. Their existence does not imply that a developer-side workflow can bypass Runtime's protected review. Exact workflow mechanics and names must be verified.

### GitHub Enterprise

Reported team responsibilities include enterprise/organization administration, access and license lifecycle, SSO, teams, organization rulesets, branch protection, GitHub Advanced Security, Actions governance, runner groups and integration of larger GitHub Actions runners, and release automation. Exact privilege split and configured features are not supplied.

Different execution contexts:
- GitHub Actions runners execute approved GitHub workflows.
- AWS CodeBuild projects execute AWS build/plan/deployment/test steps.
- CodeBuild-hosted GitHub Actions runners were not permitted for the discussed test framework. Do not assume an exception for Knowledge Hub.

AWS-to-GitHub managed integration paths, GitHub Apps and IP allowlist constraints may affect API/source access independently of the GitHub Actions runner's network access. Validate through approved organizational channels.

## Knowledge-relevant sources

Potential existing sources include team-owned Catalog, Workshop, Runtime and other approved internal tool/Factory repositories, GitHub issues/project board, architecture and decision files, technical documentation, runbooks, onboarding instructions and relevant approved tooling metadata.

There is no verified complete repository inventory. Customer source code is not automatically Vesper's knowledge corpus. Ownership, relevance and authorization must be verified before using any repo or content class.

## Cloud foundation

Vesper relies on the foundation supplied by adjacent teams: approved AWS accounts/regions, VPCs/subnets, service/network reachability, role baseline, encryption/KMS and state dependencies where relevant. Do not assume existing network routes, VPC endpoints, permissions, AWS service availability or the ability to provision new ones. AWS being the principal cloud provider is a preference/context constraint, not approval to use every AWS service.
