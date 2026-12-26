# HLD: Vesper Knowledge Hub

| | |
|---|---|
| **Status** | Draft v0.4, for review |
| **Date** | 2026-12-26 |
| **Author** | Anonymous |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **Project issue** | Not created yet |
| **Reviewers and approver** | To be named. See section 9 |
| **Handling** | Internal. Describes trust boundaries, so store it only in an approved location |

**How to read this document.** Statements about the current environment are *reported* by the author and have not been audited. Everything about the Hub is *proposed*. Items marked **[verify]** need confirmation inside the organization. Numbers such as [3] point to public sources in section 10. *The Hub* always means the Knowledge Hub. The AWS network hub is called the *network Hub*.

## 1. Problem and context

### 1.1 The problem

AI agents working on Vesper produce designs that are technically reasonable but don't fit our environment. While the IaC testing framework was being designed, the agent had to be told repeatedly about the account model, Catalog, Workshop and Runtime, the trust rules, and how releases reach production. Each new session started from zero again.

Giving agents access to GitHub doesn't solve this. An agent can read every file and still not know which repositories matter, how they relate, or why a restriction exists.

### 1.2 Why it exists here

- **Much of the knowledge was never written down.** The Dev/Prod concept, the reason a ruleset exists and the boundaries between teams are passed on in conversation.
- **What is written mixes different things.** An HLD may describe a plan, a live system or an abandoned idea, and nothing on the page says which.
- **Our rules span several repositories and teams.** No single repository explains the trust model.
- **`vesper-docs` is new.** It covers a few projects and has no agreed standard or maintenance process yet.

So there are two problems: **trustworthy knowledge is scarce, and agents have no reliable way to reach it.** A search service alone solves only the second.

### 1.3 Who uses it

| Consumer | Need | Priority |
|---|---|---|
| Kiro and Kiro Crew Bots, run by Vesper engineers | Context for designing, building and reviewing | First |
| Vesper engineers | Read and maintain the same pages in GitHub | Same content, no extra interface |
| Cloud-hosted agents, other platform teams, customers | Similar needs, different permissions | Later, if the pilot proves value |

## 2. Goals and non-goals

### 2.1 Goals

1. Agents get relevant Vesper context, including how our code is organized, without an engineer pasting it into each session.
2. Every answer can be traced to a source page and revision.
3. Agents can tell a mandatory rule from a past decision, a habit or a plan.
4. Knowledge is kept current as part of normal engineering work.
5. The Hub never gives a user access they don't already have.
6. Vesper operates as little search infrastructure as possible.

### 2.2 Non-goals

- **Live state.** The Hub doesn't inspect AWS resources, deployments or current GitHub settings. Agents use GitHub and AWS tools for that.
- **Agent governance.** The Hub doesn't decide what an agent may change. The agent's own permissions do.
- **Architecture advice.** The Hub describes what exists and why. Challenging it is the agent's and engineer's job.
- **Impact analysis.** The Hub lists known dependencies and never claims the list is complete.
- **Indexing everything.** Being in GitHub doesn't make a file approved knowledge.
- **Customer support content** in the first version.

## 3. Solution and ownership

### 3.1 Overview

Approved knowledge lives in GitHub as ordinary Markdown pages. A scheduled workflow publishes a copy to AWS, where a managed service indexes it. Agents query that index through one authenticated endpoint and receive passages with their source and status.

![System overview](diagrams/1-System-overview.png)

The Hub is a Vesper product built on existing organizational infrastructure. The proposed location is the Platform Deployment Account, a Spoke in our Hub-and-Spoke network, in the AWS Production Organization, Frankfurt (`eu-central-1`). It starts as a DEV environment.

The central property is that **the index is disposable**. If it is wrong, leaked or lost, we fix the source and rebuild. Nothing is authored in AWS.

### 3.2 Components and owners

| Component | Responsibility | Owner | State |
|---|---|---|---|
| `vesper-docs` | Holds approved pages, ADRs and design history | Vesper | Exists; standard is new |
| Knowledge gate | Automated checks and owner approval on each change | Vesper | Proposed |
| Dependency extraction | Lists known links between modules, Terragrunt units and workflows | Vesper | Proposed |
| Publisher workflow | Copies eligible content to AWS and removes deleted content | Vesper | Proposed |
| S3 publish bucket | Holds the published copy | Vesper configures, AWS runs | Proposed |
| Bedrock Managed Knowledge Base | Parses, indexes and searches | AWS runs, Vesper configures | Proposed |
| AgentCore Gateway | MCP endpoint, token validation | AWS runs, Vesper configures | Proposed |
| Steering file | Tells Kiro the Hub exists and when to use it | Vesper | Proposed |
| Account, Spoke network, connectivity | Foundation the Hub runs on | Thunder | Exists; private access to the Hub is to be defined |
| Microsoft Entra ID | Signs in engineers and issues tokens | Existing organizational service | Exists; reuse is proposed |
| SCPs, RCPs, security scans | Organization guardrails | Raptor | Exists |

### 3.3 What the knowledge looks like

Pages are written for people first. A small header carries the metadata that agents and automation need.

| Page type | Answers | Example |
|---|---|---|
| Requirement | What must be true? | A mandatory protection rule |
| Concept | What does this mean, and why? | Dev/Prod, Trusted/Untrusted |
| Capability | What can we offer, within what limits? | Toolchain, larger runners |
| Repository profile | What is this repository for, and how is its code organized? | Runtime |
| Control | What does this restriction protect? | A GitHub ruleset |
| Decision | Why did we choose this? | An ADR |
| Team boundary | Who owns what? | Vesper and Thunder |
| Guide | How do I do this? | Kiro administration |
| Code page | What does this do, and how do we use it? | A Terraform module, function or GitHub Actions workflow |

Pages link to each other, and those links carry much of the understanding: a *requirement* shapes a *concept*, which a *capability* implements, which lives in a *repository* and is protected by a *control*.

Code knowledge follows the same model. Pages explain repository structure, Terraform and Terragrunt modules, functions, workflows and our development conventions, and link to real examples. The code itself stays in GitHub. Which repositories, documents and gaps to cover is mapped later in the project.

HLDs and LLDs keep their current role and length. When a design ships, its lasting content moves to a short capability page and ADRs, and the design becomes history.

Two header fields matter most, because they answer different questions:

- **Authority:** how binding is this? Requirement, approved architecture, decision, convention, or description.
- **Implementation state:** is it real yet? Planned, rolling out, live, or retired, with a link to evidence.

An accepted HLD can describe something that doesn't exist. A version pin merged in Runtime shows what was approved, not that it was deployed.

### 3.4 How knowledge is published

![Knowledge publishing flow](diagrams/2-Knowledge-publishing.png)

1. An engineering change, new ADR or interview produces knowledge.
2. An agent may draft the page from a shared template.
3. Automated checks cover the header, owner, links and secrets.
4. A person with authority over the statement approves it. AI never approves.
5. Separately, known dependencies are extracted from source code.
6. About once an hour, the publisher compares the approved content with the last published commit.
7. It writes changed pages to S3 and removes deleted ones.
8. The knowledge base syncs only what changed.
9. A check asks known questions, confirms removals and measures how far the index lags behind GitHub.
10. Failures, stale pages and gaps become GitHub issues.

Two kinds of content therefore reach agents. **Approved** pages had human review. **Extracted** dependency lists passed automated checks and are labeled as such.

### 3.5 How agents retrieve it

![Agent retrieval flow](diagrams/3-Agent-retrieval.png)

A short steering file is the only Hub content loaded into every session. The agent searches the Hub when a task needs Vesper context, then checks live details with its existing tools. When the Hub has no answer, the agent should say so, and the gap becomes an issue.

*Example.* An agent designing a Toolchain feature learns from the Hub why Workshop and Runtime are separate and that promotion needs privileged human approval. It then reads the current workflow in GitHub. The Hub supplies the meaning, GitHub the current code.

### 3.6 Key decisions and reasoning

Each decision has an ADR with the full options. This section explains how they fit together.

**The Hub stores knowledge, not live state ([ADR-001](adr/ADR-001-knowledge-not-live-state.md)).** A copied setting is out of date as soon as someone changes it, and agents would trust it anyway. The test for what belongs in the Hub: *does this change because someone decided it, or because a system ran?* Decisions go in the Hub. The cost is that agents must use two sources, and must be told which to use when.

**GitHub is the source, the index is a copy ([ADR-002](adr/ADR-002-github-source-of-truth.md)).** Review, history and ownership already exist in GitHub. Editing knowledge in AWS would create a second truth. The cost is a delay between merging and being searchable.

**Pages carry authority and state ([ADR-003](adr/ADR-003-typed-labeled-pages.md)).** Without labels, an agent treats every sentence as equally binding. That causes unsafe designs when it misses a rule, and rigid ones when it treats a habit as a rule. Labels depend on honest maintenance, which is the main weakness.

**Managed search rather than our own ([ADR-004](adr/ADR-004-managed-retrieval.md)).** We have no experience running vector search, and it isn't our product. Both services are available in Frankfurt [10][12]. The cost is less control over ranking. This choice is conditional: an existing internal Bedrock service must be reviewed first.

**Passages, not generated answers ([ADR-005](adr/ADR-005-return-evidence.md)).** The agent already has a model. A second one would add cost, another place to invent facts and another component for security to assess.

**One audience and verified callers ([ADR-006](adr/ADR-006-single-audience-identity.md)).** An index doesn't inherit repository permissions. Starting with content that every pilot user may already read avoids rebuilding those permissions, where a mistake is hard to notice. Callers sign in with Microsoft Entra ID, which engineers already use for Kiro.

**Hourly publishing plus full comparison ([ADR-007](adr/ADR-007-scheduled-publishing.md)).** Our knowledge changes over days, not seconds. A schedule recovers from a failed run by itself, while a missed event can go unnoticed.

**MCP as the interface ([ADR-008](adr/ADR-008-mcp-interface.md)).** It works with Kiro and isn't tied to one agent product.

**Code knowledge in scope, indexing method deferred ([ADR-009](adr/ADR-009-code-knowledge-scope.md)).** Misreading Terragrunt dependencies is among our most damaging errors, so agents need code knowledge as well as concepts. The repositories haven't been mapped yet, so choosing a code indexing technology now would be a guess. The cost is that this part of the design stays open until the mapping is done.

## 4. Interfaces and trust boundaries

### 4.1 Interfaces

| Interface | From → to | Contract |
|---|---|---|
| Knowledge change | Engineer or agent → `vesper-docs` | Pull request with a valid header and owner approval |
| Publish | GitHub Actions → S3 | Eligible content only, with source commit |
| Sync | S3 → knowledge base | Additions, changes and deletions |
| Query | Agent → Gateway | MCP over HTTPS with an Entra ID token |
| Result | Gateway → agent | Passage, page, commit, type, authority, state, last verified |

![Network architecture](diagrams/5-Network-architecture.png)

The diagram shows who communicates with whom, not the network route. AgentCore Gateway is the single entry point. The Gateway, knowledge base and S3 are AWS-managed services in our account and run outside the VPC. The existing Hub-and-Spoke network is shown as context.

**Private connectivity is a requirement.** AWS offers private endpoints for the Gateway [14], so it is feasible. How Kiro and Crew Bots would reach such an endpoint is still open (Q5).

**Design risk in the result contract.** Search returns fragments, and a fragment can lose the header of its page. Status metadata must reach the agent with *every* passage. If the service doesn't return it reliably, the publisher will repeat a one-line status in each section. **[verify in validation]**

### 4.2 Trust boundaries

![Trust boundaries and control points](diagrams/4-Trust-boundaries.png)

The numbered controls are the ones we ask security to review:

1. **Approval gate:** checks, secret scan and approval by an owner with authority.
2. **Publish filter:** only eligible repositories, paths and status. Drafts and history stay out.
3. **Account boundary:** short-lived credentials limited to one bucket.
4. **Single read path:** only the Gateway may query the index.
5. **Caller check:** private access and a valid Entra ID token issued for the Hub.
6. **Agent limits:** the agent's own permissions contain whatever still gets through.

Two questions need their decision:

1. **May knowledge from trusted sources be published to this audience?** Pages will describe Runtime and the protection concept, while readers work on development workstations. Some trusted-to-untrusted flows are reportedly permitted, but that isn't general approval.
2. **What classification applies to the collection?** One place explaining the whole protection model may be more sensitive than any page in it.

## 5. Alternatives

| Alternative | Strengths | Why it isn't preferred |
|---|---|---|
| **Direct GitHub access only** | Nothing to build; permissions stay intact | This is today's situation. It doesn't supply the unwritten "why" |
| **Pages synced to each workstation** | Very simple | No central access control or audit; doesn't serve cloud agents. **Used as the baseline** |
| **Existing internal Bedrock service** | Least new work; shared operation | Not rejected. Capabilities are unknown, so it is reviewed before anything is built |
| **Customer-managed Bedrock knowledge base** | More control over storage and parsing | We would run the vector store and pipeline [1] |
| **AWS Context** | Managed knowledge graph with MCP access | Generally available only since December 2026, in three regions; code support is announced for 2027 [2] |
| **Amazon Kendra or Q Business** | Mature enterprise search | Closed to new customers since July 2026 [3] |
| **Commercial enterprise search** | Broad connectors | Company-wide scope and price; relevant only if already licensed |
| **Self-managed search** | Full control | Highest operational load, in an area where we lack experience |

If curated pages on a workstation perform almost as well as the service, the service still has one independent reason to exist: shared, controlled access for agents that don't run on an engineer's machine. That should be stated openly at the pilot decision, not discovered afterwards.

## 6. Security, cost and operations

### 6.1 Threats and controls

| # | Threat | Main controls | What remains |
|---|---|---|---|
| T1 | Instructions hidden in content steer an agent | Approved content only; returned as labeled data; agent permissions limit the damage | A convincing approved page can still mislead |
| T2 | False knowledge is added | Protected branch, content owner approval, full history | Careless approval |
| T3 | A user reads content they shouldn't | Single audience; token check; only the Gateway may query the index | Wrong classification at the source |
| T4 | The collection reveals more than its parts | Classify the whole; review as scope grows | Inherent to the product |
| T5 | Secrets are published | Scan in the pull request and again before publishing | Unrecognized formats |
| T6 | Leakage through index, logs or backups | Same classification as the source; encryption; limited logging | Privileged insiders |
| T7 | Stolen or reused token | Private access; short-lived tokens issued for the Hub; revocation | Compromised workstation |
| T8 | Bulk extraction | Rate and result limits; volume alerts | Slow extraction |
| T9 | The publishing identity is misused | Read-only on GitHub, write to one bucket, no production access | Compromised workflow |
| T10 | Vulnerable dependencies | Few, pinned, scanned dependencies | Unknown vulnerabilities |

Three points explain the priorities:

- **Filtering can't stop prompt injection.** In published tests, all eight defenses studied were bypassed more than half the time [4]. We rely on controlling who can write and on limiting what agents can do.
- **Write access is the critical asset.** Researchers reached a 90% attack success rate with five planted texts per question in a very large database [5].
- **The knowledge base doesn't authenticate users.** Its document permissions trust whatever identity they are given [6]. Identity must come from a verified token, never from the agent.

Entra ID, rulesets, secret scanning and SCPs/RCPs are reused.

### 6.2 Cost

| Item | Public price | Example month |
|---|---|---|
| Index storage | $5 per GB [7] | 0.5 GB: $2.50 |
| Standard retrieval | $1 per 1,000 calls [7] | 50,000 calls: $50.00 |
| Gateway calls | $0.005 per 1,000 [8] | 50,000 calls: $0.25 |
| **Total** | | **about $53** |

The volumes are assumptions. S3, KMS, logging and private connectivity are extra, and Frankfurt prices may differ. The larger cost will be engineers' time to write and review pages.

### 6.3 Operations

| Concern | Approach |
|---|---|
| Freshness | Measure the gap between the latest approved commit and the indexed one |
| Failed publish | The last good index keeps serving; an issue is raised |
| Wrong or leaked page | Remove at the source and publish immediately; rotate any exposed secret |
| Emergency stop | Disable access at the Gateway. Kiro refreshes its approved server list only every 24 hours [9] |
| Recovery | Rebuild from GitHub |
| Support | Vesper. A named contact is required before the pilot |

### 6.4 Region

The proposed region is Frankfurt (`eu-central-1`), which supports both Managed Knowledge Base [10] and AgentCore Gateway [12]. Security still needs to approve these services for our data.

## 7. Risks

| Risk | Effect | Response |
|---|---|---|
| Experts don't have time to review | The Hub becomes one engineer's notes | Confirm reviewers before writing pages; start with 10–15 |
| Pages go stale | Agents repeat outdated facts with confidence | Update pages in the same change; drift issues; visible last-verified date |
| Security rejects the audience or hosting location | Redesign | Ask before the LLD |
| Labels are wrong | A plan is presented as reality | Evidence link required for "live"; tested before release |
| Too much context | Higher token cost and weaker results. One study measured 20–23% higher cost from generated context files [11] | Small steering file; measure tokens |
| Dependency on one person | Defeats the purpose | Second maintainer before the pilot |
| Managed service limits | Poor results we can't tune | Content stays in GitHub, so the engine can be replaced |

## 8. Rollout

The rollout follows our normal lifecycle. The one addition is a content check before the LLD, because it is cheap and could change the design.

| Stage | Work | Continue when |
|---|---|---|
| **HLD review** | This document and its ADRs | Reviewers approve; security accepts the direction |
| **Content check** | 10–15 linked pages, tested as plain files with no new infrastructure | Reviewers confirm accuracy, and agents make fewer wrong assumptions |
| **LLD** | Detailed design; G3 review | Two teammates or the team lead approve |
| **Implementation and validation** | Build in a non-production environment; G4 acceptance criteria | Access, deletion, injection and quality tests pass |
| **Pilot** | One user, then the Vesper team | Section 8.2 |
| **Production** | Wider content and support | Security approval, named owner, tested recovery |

**First content.** Protection requirement → Dev/Prod → Trusted/Untrusted → Workshop and Runtime → rulesets → Toolchain. This chain covers the errors that would do most damage.

### 8.1 How we will know it works

| Layer | Question | Method |
|---|---|---|
| Knowledge | Is it true? | Reviewers audit pages against the source |
| Retrieval | Was the right evidence found? | Questions with known sources, including ones with no answer |
| Task | Did the work improve? | Same task with and without the Hub, at least three runs each |

The first task repeats the IaC testing framework design, where the wrong assumptions are already known. A second task is chosen by someone else. The "without" run must use a clean workspace, and someone other than the author scores the results.

### 8.2 Pilot success and abort criteria

These are proposals. Quality targets are set after the content check gives a baseline.

**Success:** fewer corrections per task than the baseline, no security findings, and pages maintained by at least two people.

**Stop immediately if:**

- Restricted content reaches a user who shouldn't have it.
- A removed page can still be retrieved after the agreed time.
- An injected instruction causes an unauthorized action.

**Pause and review if:**

- Planned work is presented as live in any high-impact area.
- The index falls behind without an alert.
- Results are no better than plain files *and* no cloud-hosted agent needs the service.

## 9. Open questions and approvals

| # | Question | Who | Blocks |
|---|---|---|---|
| Q1 | Who approves the HLD, and who will review and maintain the content? | Team lead | HLD review |
| Q2 | What classification applies to the pages and the collection, and may knowledge from trusted sources reach this audience? | Security architect | Content check |
| Q3 | Does the existing internal Bedrock service meet our needs? | Service owner | LLD |
| Q4 | Are Bedrock and AgentCore approved for this data in Frankfurt? | Security architect | LLD |
| Q5 | How will Kiro and Crew Bots reach the Gateway privately, and does publishing from GitHub to S3 also need a private route? | Thunder, security architect | LLD |
| Q6 | Is the Platform Deployment Account suitable, given any deployment roles it already holds? | Thunder, security architect | LLD |
| Q7 | Can Kiro and Crew Bots sign in to the Hub with Entra ID? AWS supports it for the Gateway [13], but the full sign-in needs a test | Entra ID administrators | LLD |
| Q8 | Is a custom MCP server allowed in Kiro? | Kiro administrators, security architect | LLD |

**Reuse test for Q3.** The service is approved for this data, returns passages with source and revision, isolates Vesper's content, propagates deletions, and has a support owner.

**Template gaps.** This document follows the HLD fields recorded in the project notes: problem, goals, solution and ownership, interfaces and trust boundaries, alternatives, security/cost/operations, risks, rollout, and open questions. The original template file wasn't available, so compare them before review. Gates G0–G2 have no recorded definition, and no HLD approver is defined.

## 10. Decisions and sources

| ADR | Decision | Status |
|---|---|---|
| [001](adr/ADR-001-knowledge-not-live-state.md) | Store knowledge, not live state | Proposed |
| [002](adr/ADR-002-github-source-of-truth.md) | GitHub is the source of truth | Proposed |
| [003](adr/ADR-003-typed-labeled-pages.md) | Typed pages with authority and state | Proposed |
| [004](adr/ADR-004-managed-retrieval.md) | Managed retrieval on AWS | Proposed, conditional |
| [005](adr/ADR-005-return-evidence.md) | Return passages, not answers | Proposed |
| [006](adr/ADR-006-single-audience-identity.md) | Single audience with verified identity | Proposed |
| [007](adr/ADR-007-scheduled-publishing.md) | Scheduled publishing | Proposed |
| [008](adr/ADR-008-mcp-interface.md) | MCP interface | Proposed |
| [009](adr/ADR-009-code-knowledge-scope.md) | Include code knowledge, defer the indexing method | Proposed, revised |

Public sources, checked 2026-12-26. Prices come from third-party summaries of the AWS pricing page and must be confirmed there.

1. [AWS: Bedrock Knowledge Bases, managed and customer-managed](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
2. [AWS Context: availability, regions and limits](https://dev.to/damogallagher/aws-context-is-ga-shared-business-knowledge-for-your-agents-setup-and-cost-2h5b) and [planned code support](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation)
3. [Summary of AWS service changes, June 2026](https://dev.classmethod.jp/en/articles/aws-service-lifecycle-summary-20260630/)
4. [Adaptive attacks on indirect prompt injection defenses](https://arxiv.org/html/2503.00061v2)
5. [PoisonedRAG](https://arxiv.org/html/2402.07867)
6. [AWS: fine-grained access control for Managed Knowledge Base tools](https://aws.amazon.com/blogs/machine-learning/fine-grained-access-control-for-amazon-bedrock-managed-knowledge-base-tools/)
7. [Bedrock Knowledge Bases pricing summary](https://techjacksolutions.com/cloud-tools/aws/amazon-bedrock-knowledge-bases-pricing/)
8. [AgentCore Gateway pricing summary](https://tecyfy.com/blog/agentcore-gateway)
9. [Kiro: MCP registry governance](https://kiro.dev/changelog/ide/0-11/)
10. [AWS: Managed Knowledge Base regions](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-regions.html)
11. [Evaluating AGENTS.md](https://arxiv.org/html/2602.11988). Python repositories only
12. [AWS: AgentCore endpoints by region](https://docs.aws.amazon.com/general/latest/gr/bedrock_agentcore.html)
13. [AWS: Microsoft Entra ID with AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-idp-microsoft.html)
14. [AWS: AgentCore private endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html)
