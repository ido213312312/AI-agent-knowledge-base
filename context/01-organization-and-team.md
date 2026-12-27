# 01 | Organization and team

## Status and provenance

This is an internal project-context snapshot assembled from user-described Vesper operations, the December 16 Vesper DevEx master knowledge document, later conversations about Platform Factory/AI tooling, and the December 23 Knowledge Hub discovery. There has been no live inspection of the organization, repository, AWS environment, identity system or project board. Current facts below are reported, not independently audited. The user is the project initiator, a Cloud Platform Engineer in Vesper; do not infer that the user is the team lead or owns every organizational platform.

The organization operates in a high-security enterprise setting. Its identity, account identifiers, network addresses, secrets and actual policy contents are deliberately not included. Use this context only in a workspace and AI service approved for the information it contains. Confirm the current policy before sharing or indexing actual internal material.

## Vesper's charter

Vesper is a Developer Experience (DevEx) / Cloud Platform Engineering team. Its purpose is to enable internal engineering teams to consume reusable cloud capabilities and deliver software safely, consistently and with minimal friction.

Vesper's product is the platform and the developer experience surrounding it, not its customers' applications. It builds and maintains reusable infrastructure, engineering automation, delivery interfaces and standardized workflows, with appropriate security controls. Customers should be able to focus on application delivery and domain logic rather than independently engineering the AWS toolchain.

Primary platforms: AWS is the principal cloud provider; GitHub Enterprise is the core engineering collaboration, source control, governance and workflow platform. Terraform and Terragrunt manage infrastructure. Kiro is an important AI developer tool.

### Team portfolio

Three work tracks have been described:

| Track | Role |
|---|---|
| A - External Toolchain | Customer-facing, standardized AWS CI/CD capabilities and their associated contracts. "External" means outside Vesper within the organization, not public or internet-facing. |
| B - Internal Tool | Vesper/platform engineering automation, GitHub governance, release engineering, internal testing and developer enablement. |
| C - Platform Factory | Repeatable provisioning, onboarding, repository and access structure automation, and platform-team enablement. |

Vesper also supplies infrastructure/DevOps capabilities for an AWS model-training environment used by data science customers, with Dev/Prod separation. Vesper does not own model design, scientific workloads or all MLOps services. The exact track mapping and AI service stack are unconfirmed.

## Ownership boundaries

| Actor | Reported role / relationship |
|---|---|
| Vesper | Developer-facing delivery platform, related IaC, GitHub administration/automation, onboarding, internal tooling and approved AI developer enablement. |
| Thunder / Cloud Foundation / LZA | Cloud foundation dependencies such as account/network baseline, foundational roles, VPC/subnets and approved organization controls. Vesper consumes this foundation; it does not manage every underlying AWS capability. Confirm official ownership per capability. |
| Storm | Customer application/workload infrastructure, particularly EKS in recent discussions. Often helps customers provision services/applications. CI/CD and workload responsibilities are distinct; exact future GitOps ownership is unresolved. |
| Security / protection | Defines or approves relevant data handling, identity, network and environment guardrails. Necessary partner, not an obstacle to bypass. |
| Internal engineering customers | Own application/domain logic and source repositories, consume Vesper's platform contracts and provide application-specific execution instructions. |
| Data science teams | Consume the training and DevOps capabilities, own their models and scientific workflows. |
| Privileged Runtime/production users | Control protected promotion and relevant production approvals. Exact approved role mapping is not established in this context. |
| Existing enterprise knowledge service owner | A colleague reportedly developed an API-facing indexing solution using Amazon Bedrock Knowledge Bases. The service details, availability, access model, scope, SLA and ownership must be confirmed. |

The organizational chart, size, team membership, AWS account inventory, customer count and official RACI are unknown. Do not invent them.

## Product mindset

Vesper seeks to make the approved path the easiest path: safe self-service, repeatable automation, simple customer-facing abstractions, versioned interfaces and usable feedback. It aims to reduce manual handoffs and duplicated engineering while keeping mandatory review and security controls intact.

AI developer enablement is a natural extension of this purpose. The Knowledge Hub initiative is intended first for Vesper; extension to additional teams is an opportunity, not a committed organization-wide rollout.

## Initiator context

The initiator works hands-on in Cloud Platform Engineering / DevEx and has experience in infrastructure automation, GitHub governance, CI/CD, AWS and security-conscious system design. The initiator is learning knowledge engineering and wants reasoning, alternatives and explanations rather than a fixed technology prescription. Do not assume prior expertise in RAG, vector indexing or knowledge infrastructure; explain architectural trade-offs with practical platform examples.
