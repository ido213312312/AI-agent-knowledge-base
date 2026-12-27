# 04 | Engineering practice, current initiatives and pain points

## Team engineering workflow

Vesper tracks work using a GitHub project/board. The reported tracks are External Toolchain, Internal Tool and Platform Factory. Working design artifacts include:
- HLD: problem, scope/goals/non-goals, architecture, alternatives, interfaces, risks, security, rollout and open questions.
- ADR: decision context, options, rationale, consequences, ownership and status (proposed, accepted, rejected, superseded).
- LLD: actual components and repository locations, interface/data contracts, environments, IAM/network requirements, failure recovery, test plan, rollout/rollback, cost, ownership and outstanding decisions.

Reported engineering gates: G3 is an LLD PR review by two teammates or team lead in the described template; G4 is referenced for acceptance criteria. Exact G0–G2 definitions and official gate applicability are unknown. The engineering process is review-oriented: issue/driver, design and decision records, approved implementation PR, validation, rollout and feedback. The Hub must support evidence and decision traceability; it need not copy every team process verbatim.

## Current / reported work areas

### Platform Factory
Repeatable team/project/repository/runner-group and access setup. A recent announcement described a per-platform-team Platform Factory repository that allows those teams to write GitHub Actions through the capabilities Vesper exposes. The intended benefit is self-service for approved platform teams, not unconstrained CI/CD authority. Exact repository inventory, onboarding inputs, authorization and generated outputs are not verified.

A recent migration generated customer-facing communication because consumers could experience Actions failures until pulling updated code from main. This illustrates why the customer-facing contract, version compatibility, clear troubleshooting and actionable documentation matter.

### IaC validation / Toolchain testing
The initiator designed and reports building a multi-layer automated validation framework for Vesper's Toolchain. The detailed prior HLD is a useful example of rich knowledge that an AI engineer should be able to find, but the current rollout/coverage and all implemented parts are unverified.

Prior agreed design (not necessarily fully deployed):
- Catalog candidate commit is validated; do not substitute an older release.
- GitHub Actions is the orchestrator of the PR validation and final verdict.
- Static/IaC/native tests, baseline plus rule-based test selection, then AWS integration checks and limited Golden Path E2E tests.
- Dedicated test organization mirrors logical Toolchain, Dev, Staging and Prod accounts. It is isolated from real production.
- Workshop/Test uses a controlled candidate revision override; Runtime stays pinned to approved releases.
- Hybrid test lifecycle: persistent shared foundation with ephemeral candidate resources; controlled locking, cleanup and evidence retention.
- Central API tests versus identity/network-sensitive tests executed with actual candidate environment runner roles.
- AWS execution requested through an approved API or existing approved path. AWS failure must propagate to GitHub's PR result.
- Release Please / versioned release integration; human Runtime promotion remains separate.
- Advanced Test Impact Analysis, broader upgrade/idempotency/destroy coverage were considered future phases.

Knowledge Hub relevance: users and agents need to understand relationships between PRs, designs, rules, release versions, tests and evidence, and distinguish a design from an implemented/validated behavior. Avoid ingesting raw test artifacts or sensitive logs automatically.

### AI developer enablement
Reported Kiro rollout and support across internal developers (setup, access, training and assistance). The initiator is exploring Kiro Crew Bots and agent workflows for Vesper, and has a private working context in a personal workspace. The precise live state of Crew, MCP, model endpoints and integration policy remains to be confirmed.

A distinct AI workload infrastructure domain enables model-training customers in AWS with Dev/Prod separation. No confirmed mapping to specific ML services or Knowledge Hub.

### Toolchain evolution and adjacent integrations
Ongoing upgrades to reusable Terraform/Terragrunt modules, release/version-pinning, developer experience and self-service. Version inventory/automated upgrade PRs were discussed as opportunities, not confirmed shipped capability. Argo CD/EKS/GitOps integration with Storm was exploratory; ownership and technical approach unresolved.

## Reported friction and direction

The initiator identified:
- Team knowledge and architectural rationale are dispersed; learning the environment takes effort.
- Security review and permissions restrictions often shape delivery.
- Task fragmentation and unclear longer-term roadmap; desire for initiative-based planning in GitHub.
- Customers should not need deep knowledge of AWS or the internals of GitHub Actions to use standard platform services.
- More self-service, automation maturity and approved AI/agent capabilities could create substantial value.

These are personal observations/aspirations, not audited metrics or a formally approved 2027 strategy.

Potential direction: move toward an internal platform product with standardized, discoverable capabilities, better onboarding, dependable delivery contracts, reusable guardrails and measurable developer outcomes. The Knowledge Hub is one initiative within that direction.
