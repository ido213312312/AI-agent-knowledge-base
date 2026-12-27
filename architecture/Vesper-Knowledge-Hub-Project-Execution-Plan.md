# Vesper Knowledge Hub: project execution plan

| | |
|---|---|
| **Status** | Draft for review. No GitHub Issues have been created |
| **Date** | 2026-12-27 |
| **Author** | Anonymous |
| **Based on** | [HLD Draft v0.5](HLD-vesper-knowledge-hub.md) and its nine [ADRs](adr) |
| **Track** | B, Internal Tool (proposed, to confirm) |

**Basis and gaps.** This plan uses what the project context records about Vesper's way of working: GitHub Issues on the team project board, HLD, ADRs, LLD, reviewed pull requests, pilot and rollout. Three inputs weren't available:

- The organizational Issue templates and labels
- Examples of how comparable Vesper projects structure their Issues
- The definitions of gates G0-G2

Before creating Issues, compare this plan with one existing project, such as Larger Runners or Platform Factory, and move the drafts into the real template. The IDs KH-0 to KH-8 are only for this document. GitHub assigns the real numbers.

## 1. Project lifecycle overview

| Phase | Outcome | Gate to continue | State |
|---|---|---|---|
| **HLD and ADRs** | Approved architecture and decisions | HLD approval. The approver isn't defined yet | **Current** |
| **Content check** | Evidence that approved pages improve agent results | Results reviewed (HLD 8) | Planned |
| **Service decision** | Stay with files, reuse the internal service, or build | Decision recorded with its owner (HLD 8) | Planned |
| **LLD** | Detailed design of the service, if one is built | **G3:** LLD pull request approved by two teammates or the team lead | Planned |
| **Implementation** | Working solution in DEV | Reviewed pull requests | Planned |
| **Testing and validation** | Evidence that the solution works | **G4:** acceptance criteria from the LLD test plan | Planned |
| **Pilot and rollout** | Use by the Vesper team | Pilot criteria (HLD 8.2) and security approval | Planned |
| **Operational readiness** | Support, documentation, recovery | Named contact before the pilot. Second maintainer and tested recovery before production (HLD 6.3, 8) | Planned |

The content check and the service decision are additions to the usual lifecycle, and the team still has to agree to them. Both can change or remove the LLD before infrastructure is built.

## 2. Proposed Issue hierarchy

```text
KH-0  Vesper Knowledge Hub (parent)
 |
 |-- HLD phase
 |    |-- KH-1  Evaluate the internal Bedrock knowledge service
 |    |-- KH-2  Confirm information classification and service approval
 |    |-- KH-3  Validate the hosting account and private connectivity
 |    |-- KH-4  Validate identity and MCP access for people and agents
 |    |-- KH-5  Define the knowledge scope and prepare knowledge discovery
 |    `-- KH-6  Finalize the HLD and ADRs and obtain approval
 |
 |-- KH-7  Content check (planned)
 |
 |-- KH-8  Service decision (planned)
 |
 `-- Later phases (planned, not drafted as Issues yet)
      LLD, implementation, validation, pilot and rollout, readiness
```

The open questions became four validation Issues, because several share the same stakeholders and meeting. Q1 is handled in the parent, since it applies to the whole project.

| Open question (HLD 9) | Handled in |
|---|---|
| Q1 HLD approver, service decision maker, topic owners | KH-0 |
| Q2 classification and audience, Q4 service approval | KH-2 |
| Q3 internal Bedrock service | KH-1 |
| Q5 private connectivity, Q6 hosting account | KH-3 |
| Q7 identity for people and agents, Q8 custom MCP server | KH-4 |
| Q9 first agent outside a workstation | Raised in KH-0, decided in KH-8 |

## 3. HLD phase breakdown

| ID | Main activities | Closes | Can start |
|---|---|---|---|
| **KH-1** | Review the service with its owner, apply the reuse test, recommend whether it fits | Q3 | Now |
| **KH-2** | Agree classification, audience and approved services | Q2, Q4 | Now. Q4 depends partly on KH-1 |
| **KH-3** | Review account suitability and private access options | Q5, Q6 | After the first KH-1 finding |
| **KH-4** | Confirm that identity and a custom MCP server are possible, for people and autonomous agents | Q7, Q8 | After the first KH-1 finding |
| **KH-5** | Define the first content and the discovery method | ADR-002 and ADR-009 follow-ups | Now |
| **KH-6** | Update documents, run the review, record approval | HLD approval | When Q1 is answered and security has reviewed the direction. Other results are added as they arrive |

KH-7 needs only Q1, Q2 and KH-5, so it can start before the HLD is approved.

**Why KH-1 comes first.** If the internal service meets our needs, its hosting, network and sign-in may already be settled, and KH-3 and KH-4 would shrink or disappear.

**What must be answered before approval.** The HLD asks for approval of the knowledge model and the target architecture, not of building the service.

- **Needed for approval:** Q1, and security's acceptance of the direction.
- **Needed for the content check:** Q2.
- **Needed for the service decision:** Q3, Q4, Q8 and Q9.
- **A feasible direction is enough until the LLD:** Q5, Q6 and Q7.

The HLD approver may choose differently and approve with questions open. If so, record them as conditions.

## 4. GitHub Issue drafts

Assignees, labels, estimates and dates are left out on purpose.

### KH-0: Vesper Knowledge Hub

**Phase:** Whole project (parent Issue)

**Objective.** Give Vesper's AI agents reliable, traceable knowledge about our architecture, decisions and code, maintained in GitHub and available wherever the agents run.

**Scope of work**
- Track the project phases and their Issues.
- Confirm sponsorship, the HLD approver, who makes the service decision, and the topic owners (Q1).
- Confirm the project track and the correct HLD and Issue templates.
- Confirm where the project documents live in the organization's GitHub.
- Ask which agent outside a workstation may come first, and who would own it (Q9).

**Deliverables**
- Links to the current HLD, ADRs and project status.
- Recorded answer to Q1.

**Acceptance criteria**
- [ ] The HLD approver and the service decision maker are named, and each first topic has an owner or is marked as having none.
- [ ] Track, templates and document location are confirmed.
- [ ] All phase Issues are closed or explicitly dropped.

**Dependencies:** None

**Stakeholders:** Team lead, Vesper engineers

**References:** HLD 1, 2, 8 and 9 (Q1)

---

### KH-1: Evaluate the internal Bedrock knowledge service

**Phase:** HLD

**Objective.** Find out whether the existing internal service could serve our agents, before designing our own. The final choice is made in KH-8, and ADR-004 depends on it.

**Scope of work**
- Meet the service owner and review what the service does today.
- Check it against the reuse test: approved for our data, returns passages with source and labels, returns full pages, isolates Vesper's content, propagates deletions, can be reached by agents outside a workstation, has a support owner.
- Record how it handles sign-in, network access and publishing.
- If a requirement fails, ask whether it can be fixed.

Out of scope: building a prototype or onboarding Vesper content.

**Deliverables**
- Short comparison of the service against the reuse test.
- Recommendation: does it fit, could it be extended, or not.
- Proposed update to ADR-004.

**Acceptance criteria**
- [ ] Every reuse criterion is marked met, not met or unknown, with its source.
- [ ] The recommendation explains the trade-offs.
- [ ] The effect on KH-2, KH-3 and KH-4 is stated.

**Dependencies:** None. Its result affects KH-2, KH-3, KH-4, KH-6 and KH-8

**Stakeholders:** Service owner, Vesper

**References:** HLD 5 and 9 (Q3), ADR-004

---

### KH-2: Confirm information classification and service approval

**Phase:** HLD

**Objective.** Know which knowledge may be published, who may read it and which services may process it.

**Scope of work**
- Present the solution using the overview and trust boundary diagrams.
- Agree the classification of individual pages and of the whole collection.
- Agree whether knowledge from trusted sources, such as Runtime and the protection concept, may reach the pilot audience.
- Confirm whether the selected services are approved for this data in Frankfurt, and where the managed models process it.
- Confirm whether critical rules may be stored on workstations and in agent configurations.
- Ask whether a cloud agent may read one documentation repository directly (Q9).
- Confirm which security teams must review and approve.

Out of scope: detailed policies and permissions, which belong in the LLD.

**Deliverables**
- Written answers to Q2 and Q4.
- List of content that must not be published.
- List of required security reviews.

**Acceptance criteria**
- [ ] The classification of pages and of the collection is recorded, with who decided it.
- [ ] The pilot audience is approved, or the required change is recorded.
- [ ] Service approval is granted, refused or linked to a named process.

**Dependencies:** The service approval part depends on KH-1

**Stakeholders:** Security architect, Raptor, Falcon (exact roles to confirm)

**References:** HLD 4.2, 6.1 and 9 (Q2, Q4), ADR-002, ADR-006

---

### KH-3: Validate the hosting account and private connectivity

**Phase:** HLD

**Objective.** Confirm that the Platform Deployment Account is suitable and that private access to the Hub is feasible.

**Scope of work**
- Review the account's purpose, classification, existing deployment roles and administrators.
- Present the logical communication diagram and the private access requirement.
- Identify feasible ways for each type of agent, on a workstation or in the cloud, to reach the Gateway privately.
- Decide whether publishing from GitHub to S3 also needs a private route.

Out of scope: routing, DNS, endpoint placement and other network design.

**Deliverables**
- Decision on the hosting account, or an agreed alternative.
- Feasible connectivity direction, with constraints from Thunder.
- Written answers to Q5 and Q6.

**Acceptance criteria**
- [ ] The account is confirmed or replaced, with the reason recorded.
- [ ] At least one private access option is confirmed as feasible, or the blocker is documented.
- [ ] The security architect has no unresolved objection to the direction.

**Dependencies:** First findings from KH-1

**Stakeholders:** Thunder, security architect

**References:** HLD 3.1, 4.1, 6.4 and 9 (Q5, Q6), ADR-004, ADR-007

---

### KH-4: Validate identity and MCP access for people and agents

**Phase:** HLD

**Objective.** Confirm that engineers can use the Hub with their existing identity, and that an autonomous agent can have its own.

**Scope of work**
- Confirm with the Entra ID administrators that the Hub can be registered and limited to an approved group.
- Confirm whether a custom MCP server is allowed in each Kiro client, and how it is approved.
- Check which sign-in methods Kiro IDE, CLI and Crew support. They differ.
- Confirm whether an autonomous agent can get its own Entra ID identity, assigned to the Hub, with a named owner.
- If a hands-on test is needed, agree its scope and approval first.

Out of scope: token settings, application configuration and detailed sign-in flows.

**Deliverables**
- Written answers to Q7 and Q8.
- List of required approvals and known limitations.
- Proposed updates to ADR-006 and ADR-008, if needed.

**Acceptance criteria**
- [ ] The use of Entra ID is confirmed as possible, or an alternative is proposed.
- [ ] The MCP server is allowed, refused or linked to a named approval process.
- [ ] Differences between the Kiro clients are documented.
- [ ] A way to identify autonomous agents is confirmed as possible, or the gap is recorded.

**Dependencies:** First findings from KH-1

**Stakeholders:** Entra ID administrators, Kiro administrators, security architect

**References:** HLD 3.5, 4.1 and 9 (Q7, Q8), ADR-006, ADR-008

---

### KH-5: Define the knowledge scope and prepare knowledge discovery

**Phase:** HLD

**Objective.** Agree what the Hub covers first, and prepare the later mapping of repositories, documents and missing knowledge.

**Scope of work**
- Review the unit of knowledge, the publishing test and the page types with Vesper engineers (HLD 3.3, 3.4).
- Confirm the first content: protection requirement, Dev/Prod, Trusted/Untrusted, Workshop and Runtime, rulesets, Toolchain, and one or two code pages.
- Name a knowledgeable person and an approving owner for each topic.
- Draft the orientation text: critical rules, topic map, when to use the Hub.
- Define what the mapping will record for each source: owner, location, quality, sensitivity and gaps.
- Confirm that `vesper-docs` is the right home.
- Confirm where the module release approved for new work is stated today.
- Collect real questions and tasks for the content check ([validation plan](Validation-Plan.md)).

Out of scope: performing the full mapping, writing the pages and any code indexing.

**Deliverables**
- Agreed first content list with owners.
- Mapping approach and record format.
- Initial set of evaluation questions and two test tasks.

**Acceptance criteria**
- [ ] Each first topic has an owner, or is marked as having none.
- [ ] At least one engineer other than the author has reviewed the page types and content list.
- [ ] The second test task is chosen by someone other than the author.
- [ ] The mapping can start without further design work.

**Dependencies:** None to start. Content marked as restricted in KH-2 is removed

**Stakeholders:** Vesper engineers, team lead

**References:** HLD 3.3, 3.4, 8 and 8.1, ADR-002, ADR-003, ADR-008, ADR-009

---

### KH-6: Finalize the HLD and ADRs and obtain approval

**Phase:** HLD review and approval

**Objective.** Turn the validation results into a final HLD and get it approved.

**Scope of work**
- Update the HLD, diagrams and affected ADRs with the results of KH-1 to KH-5.
- Check the documents against the official Vesper templates.
- Run a technical review with Vesper engineers.
- Present the architecture to the security architect.
- Resolve comments and record the approval.
- Set the status of each ADR.

**Deliverables**
- Approved HLD, or approval with recorded conditions.
- ADRs with a final status, date and deciders.
- Updated changelog and project status.

**Acceptance criteria**
- [ ] Q1 is answered, and security accepts the direction.
- [ ] Every other question is answered or accepted as open, with the stage it blocks.
- [ ] Every ADR is Accepted, Rejected or explicitly left Proposed with a reason.
- [ ] Approval is recorded in GitHub by the named approver.

**Dependencies:** KH-0 (approver named), KH-2 (security accepts the direction). Results of KH-1, KH-3, KH-4 and KH-5 are included when available

**Stakeholders:** HLD approver (to be named), Vesper reviewers, Thunder, security architect

**References:** Full HLD, all ADRs

---

### KH-7: Check that the first knowledge pages improve agent results (planned)

**Phase:** Content check, before the LLD

**Objective.** Test whether approved pages help agents before building a service around them.

**Scope of work**
- Write and approve the first 10-15 pages.
- Run the agreed questions and tasks with and without the pages, as plain files and with no new infrastructure.
- Have someone other than the author score the results.

**Deliverables**
- Approved first pages.
- Baseline and results.
- Reviewer minutes per page.
- Recommendation: improve the content, continue with files, or prepare the service decision.

**Acceptance criteria**
- [ ] Reviewers confirm the pages are accurate.
- [ ] The questions and tasks were run as described in the validation plan.
- [ ] The result shows whether agents made fewer wrong assumptions.

**Dependencies:** KH-0 (topic owners), KH-2 (classification), KH-5

**Stakeholders:** Vesper engineers, content owners

**References:** HLD 8, 8.1 and 8.2

Refine this draft after KH-5, then create the Issue.

---

### KH-8: Decide how agents will reach the knowledge (planned)

**Phase:** Service decision, before the LLD

**Objective.** Decide whether to stay with files, reuse the internal service or build the Hub.

**Scope of work**
- Bring together the results of KH-1, KH-2, KH-4 and KH-7.
- Name the first consumer that files can't serve, or confirm that there is none.
- Run a small approved test of the two risks in HLD 4.1 (labels on every passage, full page through the Gateway) and of removal. Use the internal service if it fits.

**Deliverables**
- Recorded decision with its reason, owner, operating cost and review date.
- Updated ADR-004.

**Acceptance criteria**
- [ ] One of the four outcomes in HLD 8 is recorded.
- [ ] If the decision is strategic, it says so and doesn't rely on test results.

**Dependencies:** KH-1, KH-2, KH-4, KH-6, KH-7

**Stakeholders:** HLD approver, team lead, security architect

**References:** HLD 5, 8 and 9 (Q3, Q8, Q9), ADR-004

## 5. Dependencies and approval gates

```mermaid
flowchart LR
  K0[KH-0 Approver and owners] --> K6
  K1[KH-1 Internal service] --> K3[KH-3 Hosting and network]
  K1 --> K4[KH-4 Identity and MCP]
  K1 -.-> K2[KH-2 Classification]
  K2 -.-> K5[KH-5 Knowledge scope]
  K2 --> K6[KH-6 HLD approval]
  K1 -.-> K6
  K3 -.-> K6
  K4 -.-> K6
  K5 -.-> K6
  K0 --> K7
  K1 --> K8
  K2 --> K8
  K4 --> K8
  K2 --> K7[KH-7 Content check]
  K5 --> K7
  K6 --> K8[KH-8 Service decision]
  K7 --> K8
  K8 --> L[LLD]
```

Solid arrows are dependencies. Dotted arrows mean the result affects part of the work, but the Issue can start without it.

| Gate | What is known | What is missing |
|---|---|---|
| G0-G2 | Referenced in the team process | Definitions |
| HLD approval | Covers the knowledge model and target architecture | Named approver and process |
| Security review | Final presentation goes to the security architect | Which teams must approve, and when |
| G3 | LLD pull request approved by two teammates or the team lead | Nothing |
| G4 | Acceptance criteria in the LLD test plan | Criteria are written with the LLD |
| Service decision | Four outcomes in HLD 8 (proposed step) | Agreement on the step, and who decides |
| Pilot | Proposed success and stop criteria in HLD 8.2 | Agreement and quality targets |

**Decision points that could change the plan**

| If | Then |
|---|---|
| KH-1 finds that the internal service fits | Shrink or drop KH-3 and KH-4, and plan onboarding instead of an LLD |
| KH-2 rejects the audience | Change the first content or the audience before KH-7 |
| KH-2 rejects the services, or KH-3 finds no private access | Reopen ADR-004 before HLD approval |
| KH-7 shows no improvement | Fix the content first |
| KH-7 succeeds and every consumer can read files | Stay with files. No service is built |

## 6. High-level plan for later phases

These are planning notes, not Issues. Each phase is broken down only when the previous one is approved.

| Phase | Expected areas of work | Break down after |
|---|---|---|
| **Knowledge discovery** | Map repositories, documents, missing knowledge and eligible content | KH-2 and KH-5 |
| **LLD** | Components and interfaces, access and network design, publishing, page header, page reading, identity for agents, test plan (G4), cost, operations | KH-8 |
| **LLD review** | Pull request review and security review (G3) | LLD draft |
| **Implementation** | Content checks in GitHub, publishing, retrieval service, identity, client integration | G3 |
| **Testing and validation** | Access, deletion, injection, retrieval quality and recovery tests | G3, using the G4 criteria |
| **Pilot and rollout** | One user, then the Vesper team, then the first agent outside a workstation, measured against HLD 8.2 | G4 met |
| **Documentation and readiness** | User guide, content maintenance guide, support contact, recovery steps | Pilot planning |

If KH-8 chooses reuse, most of the retrieval service work is replaced by onboarding to the existing service.

## 7. Recommended Issues to create now

| Create now | Why |
|---|---|
| **KH-0** | Gives the project one place on the board and gets the approver named |
| **KH-1** | Its result can remove or change other work |
| **KH-2** | Security answers usually depend on other people's time |
| **KH-5** | Doesn't depend on any technology choice |

| Create later | When |
|---|---|
| **KH-3, KH-4** | After the first KH-1 findings |
| **KH-6** | When the first validation results arrive |
| **KH-7** | After KH-5, once Q1 and Q2 are answered |
| **KH-8** | When KH-7 has results |
| **Later phases** | After the gate shown in section 6 |

**Before creating anything**

1. Compare the structure with one existing Vesper project.
2. Move the drafts into the official Issue template.
3. Confirm the repository and project board.
4. Get the proposed structure approved.
