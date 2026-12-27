# HLD: Vesper Knowledge Hub

| | |
|---|---|
| **Status** | Draft v0.5, for review |
| **Date** | 2026-12-27 |
| **Author** | Anonymous |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **Project issue** | Not created yet |
| **Reviewers and approver** | To be named. See section 9 |
| **Handling** | Internal. Describes trust boundaries, so store it only in an approved location |

**How to read this document.** Statements about the current environment are *reported* by the author and have not been audited. Everything about the Hub is *proposed*. Items marked **[verify]** need confirmation. Bracketed numbers point to public sources in section 10. *The Hub* always means the Knowledge Hub. The AWS network hub is called the *network Hub*.

**What this document asks for.** Approval of how Vesper manages knowledge for AI agents, and of the target architecture that serves it. Building the service is a separate decision, described in section 8.

## 1. Problem and context

### 1.1 The problem

AI agents working on Vesper produce designs that are technically reasonable but don't fit our environment. While the IaC testing framework was being designed, the agent had to be told repeatedly about the account model, the trust rules, how releases reach production, and our three main repositories: Catalog (reusable infrastructure modules), Workshop (development-side deployments) and Runtime (protected production-side deployments). Each new session started from zero again.

Giving agents access to GitHub doesn't solve this. An agent can read every file and still not know which repositories matter, how they relate, or why a restriction exists.

### 1.2 Why it exists here

- **Much of the knowledge was never written down.** The Dev/Prod concept, the reason a ruleset exists and the boundaries between teams are passed on in conversation.
- **What is written mixes different things.** An HLD may describe a plan, a live system or an abandoned idea, and nothing on the page says which.
- **Our rules span several repositories and teams.** No single repository explains the trust model.
- **`vesper-docs` is new.** It covers a few projects and has no agreed standard or maintenance process yet.

So there are two problems: **trustworthy knowledge is scarce, and agents have no reliable way to reach it.** Better pages solve the first. A shared service solves only the second.

### 1.3 Who uses it

| Consumer | Need | Priority |
|---|---|---|
| Kiro IDE, Kiro CLI and Kiro Crew, run by Vesper engineers | Context for designing, building and reviewing | First |
| Cloud-hosted and autonomous agents | The same knowledge, possibly with no workstation, local clone, GitHub access or signed-in user | Intended. The first one isn't named yet (Q9) |
| Vesper engineers | Read and maintain the same pages in GitHub | Same content, no extra interface |
| Other platform teams and customers | Similar needs, different permissions | Later |

**The Hub isn't tied to any of these clients.** Joining takes three things: an approved identity, one endpoint and a short orientation text. No consumer needs a local copy of the pages.

## 2. Goals and non-goals

### 2.1 Goals

1. Agents get relevant Vesper context, including how our code is organized, wherever they run and without an engineer pasting it in.
2. Every passage or page names its source and revision.
3. Agents can tell a mandatory rule from a past decision, a habit or a plan.
4. Knowledge is kept current as part of normal engineering work.
5. Only callers approved for the Hub's audience can read it. Access to the Hub and access to a repository are separate decisions.
6. Vesper operates as little search infrastructure as possible.

### 2.2 Non-goals

- **Live state.** The Hub doesn't inspect AWS resources, deployments or current GitHub settings. Agents use GitHub and AWS tools for that.
- **Source code access.** The Hub explains code and points to it. It doesn't hand out repository files.
- **Agent governance.** The Hub doesn't decide what an agent may change. The agent's own permissions do.
- **Architecture advice.** The Hub describes what exists and why. Challenging it is the agent's and engineer's job.
- **Indexing everything.** Being in GitHub doesn't make a file approved knowledge.
- **Customer support content** in the first version.

## 3. Solution and ownership

### 3.1 Overview

Approved knowledge lives in GitHub as ordinary Markdown pages. A scheduled workflow publishes a copy to AWS, where a managed service indexes it. Agents search that copy and read its pages through one authorized endpoint.

![System overview](diagrams/1-System-overview.png)

The Hub is a Vesper product built on existing organizational infrastructure. The proposed location is the Platform Deployment Account, a Spoke in our Hub-and-Spoke network, in the AWS Production Organization, Frankfurt (`eu-central-1`). The first deployment is a DEV environment.

The central property is that **the index is disposable**. If it is wrong or lost, we fix the source and rebuild. Nothing is authored in AWS. A leak is different: rebuilding doesn't undo it, so it is handled as an incident (section 6.3).

### 3.2 Components and owners

| Component | Responsibility | Owner | State |
|---|---|---|---|
| `vesper-docs` | Holds approved pages, ADRs and design history | Vesper | Exists; standard is new |
| Knowledge gate | Automated checks and owner approval on each change | Vesper | Proposed |
| Orientation text | Tells every agent what the Hub covers, when to use it and the few critical rules | Vesper | Proposed |
| Publisher workflow | Copies approved pages to AWS and removes withdrawn ones | Vesper | Proposed |
| S3 publish bucket | Holds the published copy | Vesper configures, AWS runs | Proposed |
| Bedrock Managed Knowledge Base | Parses, indexes and searches | AWS runs, Vesper configures | Proposed |
| AgentCore Gateway | Single MCP endpoint for search and page reading; checks the caller | AWS runs, Vesper configures | Proposed |
| Account, Spoke network, connectivity | Foundation the Hub runs on | Thunder | Exists; private access to the Hub is to be defined |
| Microsoft Entra ID | Identifies callers and issues tokens | Existing organizational service | Exists; reuse is proposed |
| SCPs, RCPs, security scans | Organization guardrails | Raptor | Exists |

### 3.3 What the knowledge looks like

**The unit of knowledge** is a statement together with its conditions and exceptions, which stays correct when read alone. A *page* groups statements that share the same authority, state, scope and owner. The page is what we approve, publish and withdraw.

Pages are written for people first, with a small header for agents and automation. A few page types, such as requirement, concept, capability, repository profile, decision and code page, serve as writing templates ([ADR-003](adr/ADR-003-typed-labeled-pages.md)).

Two header fields matter most, because they answer different questions:

- **Authority:** how binding is this? Requirement, approved architecture, decision, convention, or description.
- **Implementation state:** is it real yet? Planned, rolling out, live, or retired, with a link to evidence.

So an approved design that isn't built yet is *approved architecture* and *planned*. The header also names the page's origin, scope and last-verified date. A commit shows *which* text was approved, not that it is still true.

**What the Hub holds, and what it only points to.** The test is: *can an agent read this reliably from the system that owns it?* If so, link to it. If not, write it down.

| Knowledge | In the Hub | Stays at the source |
|---|---|---|
| Organizational: rules, teams, terms | Short pages | Policy text owned by another team |
| Architectural: HLDs, ADRs, rationale | Accepted decisions and short capability pages | Full HLDs, rejected and historical designs |
| Project: purpose, scope, relationships | Capability pages and repository profiles | Tasks, plans, project status |
| Code | Purpose, limits, conventions, important dependencies, the release described | Source, inputs and outputs, examples, version pins |
| Live state | Where to look | Everything |

**Code and versions.** Main, the latest release, the release approved for new work and the deployed release can all differ. A code page names the release it describes. The one approved for new work is stated in one place by the module's owner **[verify]**. Pins and deployments are always read live. If code and a page disagree, the code shows what happens and a requirement shows what must be true, so the agent reports both.

### 3.4 How knowledge is published

![Knowledge publishing flow](diagrams/2-Knowledge-publishing.png)

**Existing documents are not migrated or rewritten.** One question decides what happens to each: *do the same authority, state, scope and audience apply to every section?*

| Source | What we do |
|---|---|
| Short document with one status, such as a guide, or an ADR that clearly marks its rejected options | Add the header and publish it whole |
| Large or mixed document, such as a 70-page HLD | Leave it where it is. Move only its lasting content to short pages and ADRs, when a real question needs it |
| Knowledge held by an engineer | Interview, draft, then confirmation by someone with authority over the statement |
| Rule owned by another team, or a source outside GitHub | A short page that names the owner and the version checked. The owner's source wins any conflict |
| Code | A code page or repository profile. The code stays in its repository |

Size isn't the problem. Labels belong to a whole file [1], so rejected options and future plans would carry the same authority as approved decisions. When content moves, a requirement keeps its exceptions and, where possible, its original wording, because AI summaries tend to drop qualifiers [2].

**Critical rules come first.** Protection requirements, trust boundaries and promotion rules are written before the pilot. After that, real agent mistakes set the order.

The steps:

1. Anyone reports missing knowledge in one sentence, or an engineering change produces it.
2. An agent may draft the page and propose its labels.
3. Automated checks cover the header, owner, links and secrets.
4. A person with authority over the statement approves it, answering three questions: is it true, how binding is it, and is it real yet? AI never approves.
5. About once an hour, the publisher copies changes and removals to S3 and starts a sync.
6. A check confirms that new pages can be found and removed pages can't. Failures, overdue pages and gaps become GitHub issues.

**Replacing and re-checking.** A new page and the withdrawal of the one it replaces are approved together, and the old document gets a "superseded by" note, because agents with GitHub access can still find it. A change in a page's source opens a review issue. Pages without such a source have a review date. An overdue page stays available and labeled, because a silently missing rule is more dangerous.

**Four forms of the same knowledge:**

| Form | Where | Role |
|---|---|---|
| Original | Its own repository or system | Owns the full information |
| Approved page | `vesper-docs`, or a documentation path in an approved repository | What Vesper stands behind |
| Published copy and index | S3 and the knowledge base | Derived; can be rebuilt |
| Returned context | The agent's session | A passage or a full page, with its labels |

### 3.5 How agents retrieve it

![Agent retrieval flow](diagrams/3-Agent-retrieval.png)

**An agent can't search for a rule it doesn't know exists.** So every agent starts with the orientation text: the few critical rules, a compact map of topics, and when to use the Hub or live tools. It is an approved page like any other. The Gateway can deliver it as short MCP instructions [3], but clients may ignore them, so each environment also loads it in its own way: a steering file in Kiro, or a cloud agent's own configuration. It guides agents and enforces nothing.

The agent then works in four steps:

1. **Search** the Hub, more than once if the task spans topics.
2. **Read the full page** for any requirement or decision it will act on, because a passage can miss an exception. The Hub returns the page itself, so GitHub access isn't needed.
3. **Check live details** with its own GitHub and AWS tools. An agent without that access says what it couldn't check.
4. **Answer** with sources, keeping rules, conventions and assumptions apart. If no approved page covers the question, it says so in its answer, and the person or owner behind the agent reports the gap.

*Example.* An agent designs a CI/CD capability. The orientation text says that promotion to production is restricted. It finds and reads the full promotion requirement, finds the right module page, then reads the module in GitHub at the release approved for new work. The Hub supplies the meaning, GitHub the current code.

### 3.6 Key decisions and reasoning

The ADRs hold the full options.

| Decision | Main reason | Main cost |
|---|---|---|
| Store knowledge, not live state ([ADR-001](adr/ADR-001-knowledge-not-live-state.md)) | A copied setting goes stale, and agents would trust it anyway | Agents use two sources |
| GitHub holds the approved pages, the index is a copy ([ADR-002](adr/ADR-002-github-source-of-truth.md)) | Review, history and ownership already exist there | A delay between merge and search |
| Pages carry authority and state ([ADR-003](adr/ADR-003-typed-labeled-pages.md)) | Without labels, agents miss rules or treat habits as rules | Labels need honest maintenance |
| Managed search, conditional ([ADR-004](adr/ADR-004-managed-retrieval.md)) | Running vector search isn't our product | Less control over ranking |
| Return passages and full pages, not generated answers ([ADR-005](adr/ADR-005-return-evidence.md)) | The agent already has a model, and a second one can invent facts | The agent must judge the evidence |
| One audience, explicitly approved callers ([ADR-006](adr/ADR-006-single-audience-identity.md)) | An index doesn't inherit repository permissions | More restricted content stays out |
| Hourly publishing plus full comparison ([ADR-007](adr/ADR-007-scheduled-publishing.md)) | A schedule recovers from a failed run by itself | Up to an hour of delay |
| MCP and a client-neutral orientation text ([ADR-008](adr/ADR-008-mcp-interface.md)) | Works across clients and isn't tied to one product | Clients differ in sign-in and in what they load |
| Code knowledge without a code index ([ADR-009](adr/ADR-009-code-knowledge-scope.md)) | GitHub and Terragrunt already answer exact questions | Some cross-repository questions need several steps |

## 4. Interfaces and trust boundaries

### 4.1 Interfaces

| Interface | From → to | Contract |
|---|---|---|
| Knowledge change | Engineer or agent → `vesper-docs` | Pull request with a valid header and owner approval |
| Publish | GitHub Actions → S3 | Approved pages only, with source commit |
| Sync | S3 → knowledge base | Additions, changes and deletions |
| Query | Agent → Gateway | MCP over HTTPS with an Entra ID token |
| Result | Gateway → agent | Passages, or the full current page. Each must carry page, commit, authority, state, scope, and last verified or overdue |

![Network architecture](diagrams/5-Network-architecture.png)

The diagram shows who communicates with whom, not the network route. AgentCore Gateway is the single entry point. The AWS-managed services sit in our account but run outside the VPC. The existing Hub-and-Spoke network is shown as context.

**Private connectivity is a requirement.** AWS offers private endpoints for the Gateway [4], so it is feasible. How each type of agent would reach such an endpoint is still open (Q5). The Gateway must also refuse requests that arrive any other way **[verify]**.

**Two design risks in the result contract**, both to test before the LLD:

- **Labels.** Search results have a metadata field [5], but we haven't confirmed that our labels come back with every passage. If they don't, the publisher repeats a one-line status in each section.
- **Full pages.** The Gateway's built-in connector offers search but no page reading [5]. Bedrock can return a document, but only as a temporary link outside the Gateway [6]. The page must come through the Gateway itself, and the LLD chooses how.

### 4.2 Trust boundaries

![Trust boundaries and control points](diagrams/4-Trust-boundaries.png)

The numbered controls are the ones we ask security to review:

1. **Approval gate:** checks, secret scan and approval by an owner with authority.
2. **Publish filter:** only approved pages from allowlisted locations. Drafts and history stay out.
3. **Publishing identity:** short-lived credentials limited to one bucket and its sync. The check after publishing reads through the Gateway, like any consumer.
4. **Single read path:** consumers search and read pages only through the Gateway. The orientation text is the one deliberate exception, because each environment holds a copy, so security approves its content separately (Q2). Apart from consumers, only the service's own roles and named administrators can read the index or bucket.
5. **Caller authorization:** a valid organizational sign-in isn't enough. The caller, a person or an agent, must be explicitly assigned to the Hub's audience.
6. **Agent limits:** if bad content reaches an agent, its own permissions limit the damage. The Hub doesn't control these.

**Two kinds of callers.** An engineer's agent uses the engineer's identity. An autonomous agent needs its own identity, never shared and never borrowed from a person, with a named owner who can withdraw access.

**Publishing is a disclosure decision.** Some readers won't have access to the source repository, so the source's owner approves a page for the Hub's audience, not only for accuracy.

Two questions need security's decision (Q2):

1. **May knowledge from trusted sources be published to this audience?** Pages will describe Runtime and the protection concept, while readers work in less trusted environments.
2. **What classification applies to the collection?** One place explaining the whole protection model may be more sensitive than any page in it.

## 5. Alternatives

| Alternative | Strengths | Why it isn't preferred |
|---|---|---|
| **A. Maintained pages in GitHub, with the orientation text** | Same content; whole pages; nothing to operate | Doesn't reach agents without repository access. **First step and baseline** |
| **A2. Read-only GitHub App on the documentation repository, for a cloud agent** | Works without the service | Exposes the repository's full history, and each agent holds a credential. Acceptable for one or two agents if security agrees |
| **B. Native client indexing**, such as Kiro's knowledge features [7] | Local search with no server | Differs per client, copies content to each machine, doesn't serve other agents |
| **C. Existing internal Bedrock service** | Least new work; shared operation | Not rejected. Reviewed before anything is built |
| **D. Direct access to a central knowledge base** | No Gateway to run | Every consumer needs AWS credentials and its own integration. Fits only if all consumers run in AWS |
| **E. The Hub: managed knowledge base behind a Gateway** | One authorized path for every client, with central withdrawal | **Target.** Highest effort: publisher, identity, connectivity, support |

Self-managed search, commercial search and AWS's new knowledge graph service [8] were also considered. They add more operation, scope or platform limits than the problem justifies.

**Why a shared service at all.** It is justified by reach and control, not by better answers. Agents that can read the pages as files may do just as well. The service adds what files can't: the same approved knowledge for agents outside a workstation or without GitHub access, and one place to authorize callers and withdraw content. Files are enough while every consumer can read the repository.

**Recommendation.** Keep E as the target and reach it in steps: start with A, review C, and build E only after the service decision in section 8. The pages are the same in every option, so no content work is wasted.

## 6. Security, cost and operations

### 6.1 Threats and controls

| # | Threat | Main controls | What remains |
|---|---|---|---|
| T1 | Instructions hidden in content steer an agent | Approved pages only; returned as labeled data; agent permissions limit the damage | A convincing approved page can still mislead |
| T2 | False knowledge is added | Protected branch, content owner approval, full history | Careless approval |
| T3 | Someone reads content they shouldn't | Single audience; explicit assignment; one read path | Wrong classification at the source |
| T4 | The collection reveals more than its parts | Classify the whole; review as scope grows | Inherent to the product |
| T5 | Secrets are published | Scan in the pull request and again before publishing | Unrecognized formats |
| T6 | Leakage through index, logs or backups | Classification approved for the collection; encryption; limited logging | Privileged insiders |
| T7 | Stolen or reused token | Private access; short-lived tokens issued for the Hub | Use until the token expires |
| T8 | Bulk extraction | Rate and result limits; volume alerts | An approved caller can eventually read everything |
| T9 | The publishing identity is misused | Read-only on GitHub; writes one bucket; no production access | Compromised workflow |

Three points explain the priorities:

- **Filtering alone isn't a reliable control against prompt injection.** In published tests, all eight defenses studied were bypassed more than half the time [9]. We rely on limiting what agents can do.
- **Write access is the critical asset.** In another study, a few planted texts usually misled a search-based system [10].
- **The knowledge base doesn't authenticate users.** Its document permissions trust whatever identity they are given [11]. Identity must come from a verified token, never from the agent.

Entra ID, rulesets, secret scanning and SCPs/RCPs are reused.

### 6.2 Cost

Public prices are $5 per GB of indexed data and $1 per 1,000 searches [12], plus $0.005 per 1,000 Gateway calls [13]. Even 0.5 GB and 50,000 searches a month, far more than a pilot needs, cost about $53.

Usage charges therefore won't decide anything. The costs that matter are private connectivity, logging, operating the service and, above all, engineers' time to write and review pages. The content check measures that time.

### 6.3 Operations

| Concern | Approach |
|---|---|
| Freshness of the copy | Measure the gap between the latest approved commit and the indexed one |
| Validity of the content | Source changes and review dates trigger a re-check; overdue pages are labeled |
| Failed publish | The last good copy keeps serving; an issue is raised |
| **Content that must be withdrawn now** | Contain first: block the Gateway for all consumers, remove the page, have an administrator confirm by query that it is gone, then restore service. Rotate exposed secrets immediately. Then clean up S3 versions, logs and Git history as the incident requires |
| Copies already in agent sessions | Can't be recalled. Treat the content as disclosed and use audit records to find who received it **[verify]** |
| Recovery | Rebuild from GitHub |
| Support | Vesper. A named contact is required before the pilot |

A completed sync doesn't prove removal. A documented safeguard can skip deletions when too many pages are removed at once [14], which is why removal is confirmed by query.

### 6.4 Region

The proposed region is Frankfurt (`eu-central-1`), which supports both Managed Knowledge Base [15] and AgentCore Gateway [16]. Security still needs to approve these services for our data.

## 7. Risks

| Risk | Effect | Response |
|---|---|---|
| Experts don't have time to review | The Hub becomes one engineer's notes | Reviewers answer three questions, not a form; measure minutes per page; stop adding pages when overdue ones build up |
| A topic has no owner | Unreliable content | That topic isn't published, or only as a pointer. Other topics continue |
| Only one maintainer | Dependency on one person | A limited pilot may run. Production needs a second |
| Pages go stale | Agents repeat outdated facts with confidence | Review triggers, visible last-verified date, replacement in one change |
| Agents don't consult the Hub | The knowledge has no effect | Orientation text in every environment; measured in the evaluation |
| No consumer needs the service | Infrastructure without a purpose | Service decision before the LLD |
| Too much context | Higher token cost. One study measured 20–23% from generated context files [17] | Keep the orientation text short; measure tokens |
| Managed service limits | Poor results we can't tune | Content stays in GitHub, so the engine can be replaced |

## 8. Rollout

The rollout follows our normal lifecycle. Two steps are proposed additions before the LLD, because both can change the design before infrastructure is built. The content check needs only Q1 and Q2, so it can start before the review ends.

| Stage | Work | Continue when |
|---|---|---|
| **HLD review** | This document and its ADRs | Reviewers approve; security accepts the direction |
| **Content check** | 10–15 linked pages, tested as plain files with no new infrastructure | Pages are accurate, and agents make fewer wrong assumptions |
| **Service decision** | Review the internal service; name the first consumer; small approved test of the risks in section 4.1 | One of the outcomes below is recorded |
| **LLD** | Detailed design of the service | Two teammates or the team lead approve (gate G3) |
| **Implementation and validation** | Build in a non-production environment | Access, withdrawal, injection and quality tests pass (gate G4, acceptance criteria) |
| **Pilot** | One user, then the Vesper team, then the first agent outside a workstation | Section 8.2 |
| **Production** | Wider content and support | Security approval, named owner, second maintainer, tested recovery |

**The service decision has four outcomes:**

- **Stay with files,** if every consumer can read the repository.
- **Reuse the internal service,** if it passes the reuse test in section 9.
- **Build the Hub,** if a named consumer or a security need can't be met by files, and reuse fails.
- **Build as a strategic investment** without a named consumer. This is legitimate, but it is recorded as such, with an owner, operating cost and review date.

If the topic map and page reading find everything the search does, search itself can be deferred.

**First content.** Protection requirement → Dev/Prod → Trusted/Untrusted → Workshop and Runtime → rulesets → Toolchain. We expect this chain to cover the most damaging errors.

### 8.1 How we will know it works

| Question | Method |
|---|---|
| Is the knowledge true? | Reviewers audit pages against the source |
| Did the agent ask when it should? | Count tasks that needed the Hub and those where the agent used it |
| Was the right page found? | Questions with known sources, including ones with no answer |
| Did the work improve? | Wrong assumptions in the first draft, with and without the pages |

About 20 questions come from real past mistakes, some of them kept from the page authors, and someone other than the author scores the results. Access and withdrawal are tested separately, as pass or fail. See the [validation plan](Validation-Plan.md).

### 8.2 Pilot success and abort criteria

These are proposals. Quality targets are set after the content check gives a baseline.

**Success:** fewer corrections per task than the baseline, results no worse than plain files, the same pages reaching every client, no security findings, and, by the end, pages maintained by at least two people.

**Stop immediately if:**

- Restricted content reaches a caller who shouldn't have it.
- A withdrawn page can still be retrieved after the agreed time.
- An injected instruction causes an unauthorized action.

**Pause and review if:**

- Planned work is presented as live in any high-impact area.
- The index falls behind without an alert.
- Results are clearly worse than plain files.

## 9. Open questions and approvals

| # | Question | Who | Blocks |
|---|---|---|---|
| Q1 | Who approves the HLD, who makes the service decision, and who will own and review each topic? | Team lead | HLD review |
| Q2 | What classification applies to the pages and the collection, and may knowledge from trusted sources reach this audience, including copies on workstations? | Security architect | Content check |
| Q3 | Does the existing internal Bedrock service meet our needs? | Service owner | Service decision |
| Q4 | Are Bedrock and AgentCore approved for this data in Frankfurt, and where do the managed models process it? | Security architect | Service decision |
| Q5 | How will each type of agent reach the Gateway privately, and does publishing from GitHub to S3 also need a private route? | Thunder, security architect | LLD |
| Q6 | Is the Platform Deployment Account suitable, given any deployment roles and administrators it already has? | Thunder, security architect | LLD |
| Q7 | Can engineers sign in with Entra ID from every Kiro client, and can an autonomous agent get its own Entra ID identity? Kiro documents Entra ID for its IDE and CLI [18], and the Gateway supports it [19], but the full path needs a test | Entra ID administrators | LLD |
| Q8 | Is a custom MCP server allowed in each Kiro client? | Kiro administrators, security architect | Service decision |
| Q9 | Which agent outside a workstation comes first, who owns it, and may it read a GitHub repository? If there is none, do we build as a strategic investment? | Team lead, security architect | Service decision |

**Reuse test for Q3.** The service is approved for this data, returns passages with source and labels, returns full pages, isolates Vesper's content, propagates deletions, can be reached by agents outside a workstation, and has a support owner.

**Template gaps.** This document follows the HLD fields recorded in the project notes. The original template file wasn't available, so compare them before review. Gates G0–G2 have no recorded definition, and no HLD approver is defined.

## 10. Decisions and sources

All nine ADRs are **Proposed**, and all were revised for v0.5. Section 3.6 lists them. The research and reasoning behind this version are in the [architecture review summary](Architecture-Review-Summary.md). Public sources were checked on 2026-12-26 and 2026-12-27.

1. [AWS: S3 data source and metadata files](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-ds-s3.html)
2. [Generalization bias in LLM summaries](https://arxiv.org/abs/2504.00025v1). Scientific texts
3. [AWS: Gateway MCP configuration](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_MCPGatewayConfiguration.html)
4. [AWS: AgentCore private endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html)
5. [AWS: Gateway connector for managed knowledge bases](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-managed-kb.html)
6. [AWS: GetDocumentContent](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_GetDocumentContent.html)
7. [Kiro Crew: knowledge](https://kiro.dev/docs/crew/features/knowledge)
8. [AWS Context: availability, regions and limits](https://dev.to/damogallagher/aws-context-is-ga-shared-business-knowledge-for-your-agents-setup-and-cost-2h5b)
9. [Adaptive attacks on indirect prompt injection defenses](https://arxiv.org/html/2503.00061v2). Two small models
10. [PoisonedRAG](https://arxiv.org/html/2402.07867). Tested on very large databases, assuming the attacker can add text
11. [AWS: fine-grained access control for Managed Knowledge Base tools](https://aws.amazon.com/blogs/machine-learning/fine-grained-access-control-for-amazon-bedrock-managed-knowledge-base-tools/)
12. [AWS: Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
13. [AWS: AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/)
14. [AWS: data source settings, deletion protection](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-connect-ds.html)
15. [AWS: Managed Knowledge Base regions](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-regions.html)
16. [AWS: AgentCore endpoints by region](https://docs.aws.amazon.com/general/latest/gr/bedrock_agentcore.html)
17. [Evaluating AGENTS.md](https://arxiv.org/html/2602.11988). Python repositories, always-loaded files
18. [Kiro: MCP configuration](https://kiro.dev/docs/mcp/configuration/)
19. [AWS: Microsoft Entra ID with AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-idp-microsoft.html)
