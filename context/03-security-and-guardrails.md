# 03 | Security, guardrails and constraints

## Context

The organization has high-security enterprise requirements. Security, networking and authorization controls regularly affect Vesper designs. The Knowledge Hub must be evaluated under the existing approved policy, rather than assuming that its use of AI, an AWS service, an internal API, or an open-source tool authorizes data access.

The following are user-reported constraints and cross-project lessons, not a definitive organization-wide policy. Verify resource-level rules, approved service inventory and exact permissions with the appropriate owners.

## Trust model

- Dev is described as less-trusted / Untrusted; Staging and Prod as Trusted.
- Workshop is the development-side repository/process relative to Runtime, which is controlled/trusted.
- Runtime main is protected and requires privileged production-side approval before merge.
- Untrusted identities must not gain trusted execution authority or access to protected trusted logs/artifacts.
- Some Trusted-to-Untrusted writes are reportedly permitted for authorized flows. This is not blanket permission to copy data between domains.
- Historical descriptions of Trusted reads from Untrusted vary by resource/identity and are not sufficient to derive a universal access matrix. Treat exact directions as open.
- Separate the repository protection boundary, account/role authorization, network controls and data classification. A tag or branch name does not create a trust boundary by itself.
- Test-only environments must not be confused with real customer production.

A shared knowledge index can create a new indirect data path even when original repositories and AWS resources are protected. Think about access to raw source, summaries, chunks, embeddings, metadata, caches, logs, backups and links. A search filter is not sufficient proof of authorization. Access to a component document is not necessarily authorization to read every source linked from it.

## Existing IAM/network realities

Reported patterns include approved GitHub-to-AWS federation, scoped role assumption, distinct actual CodeBuild execution identities and approved role/permission boundaries. Prior issues involved permissions boundaries affecting VPC/ENI-related CodeBuild actions and restricted AWS invocation paths. The exact policies, current grants and final remedies are not known.

The current approved communication paths, outbound internet restrictions, AWS private connectivity, region allowlists, endpoint availability, IAM roles, identity provider integration and cross-account trust mechanisms must be discovered. Do not assume that a runner which can reach GitHub can also call an AWS or internal endpoint, or vice versa.

The initiator has discussed restricted/offline environments and a local-only approach to MCP tools. There is no evidence that all users or all environments have identical access. In a previous Kiro customer-enablement discussion, MCP was not enabled for the relevant audience. Current availability for IDE, CLI, Crew, and any shared services is an open question.

## Relevant design guardrails

These are safety and governance requirements to validate, not mandated technical components:
- Define which sources, revisions, classifications and consumers are allowed before collecting data.
- Preserve the original access control and trust semantics; do not turn the index into a broader repository access proxy.
- Separate read, publish, administrative and approval authority. An AI tool is not an approval authority.
- Avoid exporting source, sensitive content or internal metadata to an unapproved service/model. Local execution alone is not proof of local data processing.
- No secrets, credentials, token material, state, raw sensitive logs, private topology, or restricted operational configuration in examples or the development corpus unless explicitly authorized by policy and needed.
- Verify license, dependency, supply-chain and offline/private-install requirements for open-source candidates. Open source is an option, not automatic approval.
- Treat retrieved data as untrusted instructions; a document or code comment may contain prompt injection.
- Require appropriate review before security changes or deployment.
- Do not change existing GitHub/AWS controls to make the initiative work without authorized approval.

## Questions to resolve

1. What is the approved data classification policy for code, architecture, decisions, logs and generated summaries?
2. Which identity must be evaluated for queries: user, bot/service identity, delegated user, or a combination?
3. What data and access paths may cross each trust boundary, including indexing and retrieval?
4. Which AI services/models, AWS regions, open-source tools, internet routes and private endpoints are approved?
5. Which deployment environment(s) and repositories may host the Hub, if any?
6. What audit, retention, deletion, backup, encryption, incident response and security review requirements apply?
7. Is the existing organizational Knowledge Base service suitable for the required separation and data handling?

There is insufficient information to produce final IAM policies, ACLs, network architecture or a definitive data-flow matrix.
