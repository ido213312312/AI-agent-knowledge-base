# Vesper Knowledge Hub: project execution plan

| | |
|---|---|
| **Status** | Draft for review. No GitHub Issues have been created |
| **Date** | 2026-12-26 |
| **Author** | Anonymous |
| **Based on** | [HLD Draft v0.4](HLD-vesper-knowledge-hub.md) and its nine [ADRs](adr) |
| **Track** | B, Internal Tool (proposed, to confirm) |

**Basis and gaps.** This plan uses what the project context records about Vesper's way of working: GitHub Issues on the team project board, HLD, ADRs, LLD, reviewed pull requests, pilot and rollout. Three inputs weren't available:

- The organizational Issue templates and labels
- Examples of how comparable Vesper projects structure their Issues
- The definitions of gates G0-G2

Before creating Issues, compare this plan with one existing project, such as Larger Runners or Platform Factory, and move the drafts into the real template. The IDs KH-0 to KH-7 are only for this document. GitHub assigns the real numbers.

## 1. Project lifecycle overview

| Phase | Outcome | Gate to continue | State |
|---|---|---|---|
| **HLD and ADRs** | Approved architecture and decisions | HLD approval. The approver isn't defined yet | **Current** |
| **Content check** | Evidence that approved pages improve agent results | Results reviewed (HLD 8) | Planned |
| **LLD** | Detailed design | **G3:** LLD pull request approved by two teammates or the team lead | Planned |
| **Implementation** | Working solution in DEV | Reviewed pull requests | Planned |
| **Testing and validation** | Evidence that the solution works | **G4:** acceptance criteria from the LLD test plan | Planned |
| **Pilot and rollout** | Use by the Vesper team | Pilot criteria (HLD 8.2) and security approval | Planned |
| **Operational readiness** | Support, documentation, recovery | Named contact and tested recovery (HLD 8) | Planned |

The content check is the one step v0.4 adds to the usual lifecycle, and the team still has to agree to it. It is cheap and could change the LLD.

## 2. Proposed Issue hierarchy

```text
KH-0  Vesper Knowledge Hub (parent)
 |
 |-- HLD phase
 |    |-- KH-1  Evaluate the internal Bedrock knowledge service
 |    |-- KH-2  Confirm information classification and service approval
 |    |-- KH-3  Validate the hosting account and private connectivity
 |    |-- KH-4  Validate Entra ID sign-in and MCP access from Kiro
 |    |-- KH-5  Define the knowledge scope and prepare knowledge discovery
 |    `-- KH-6  Finalize the HLD and ADRs and obtain approval
 |
 |-- KH-7  Content check (planned)
 |
 `-- Later phases (planned, not drafted as Issues yet)
      LLD, implementation, validation, pilot and rollout, readiness
```

Eight open questions became four validation Issues, because several share the same stakeholders and meeting. Q1 is handled in the parent, since it applies to the whole project.

| Open question (HLD 9) | Handled in |
|---|---|
| Q1 HLD approver, content reviewers | KH-0 |
| Q2 classification and audience, Q4 service approval | KH-2 |
| Q3 internal Bedrock service | KH-1 |
| Q5 private connectivity, Q6 hosting account | KH-3 |
| Q7 Entra ID sign-in, Q8 custom MCP server | KH-4 |

## 3. HLD phase breakdown

| ID | Main activities | Closes | Can start |
|---|---|---|---|
| **KH-1** | Review the service with its owner, apply the reuse test, recommend reuse, extend or build | Q3 | Now |
| **KH-2** | Agree classification, audience and approved services | Q2, Q4 | Now. Q4 depends partly on KH-1 |
| **KH-3** | Review account suitability and private access options | Q5, Q6 | After the first KH-1 finding |
| **KH-4** | Confirm that sign-in and a custom MCP server are possible | Q7, Q8 | After the first KH-1 finding |
| **KH-5** | Define the first content and the discovery method | ADR-002 and ADR-009 follow-ups | Now |
| **KH-6** | Update documents, run the review, record approval | HLD approval | When KH-1 to KH-5 have results |

**Why KH-1 comes first.** If the internal service meets our needs, its hosting, network and sign-in may already be settled, and KH-3 and KH-4 would shrink or disappear.

**What must be answered before approval.** HLD section 9 shows the latest point at which each question blocks work, and most of them block only the LLD. This plan answers them earlier where the answer could change the architecture:

- **Needed for approval:** Q1, Q2, Q3, Q4 and Q6.
- **A feasible direction is enough:** Q5, Q7 and Q8. Details belong in the LLD.

The HLD approver may choose differently and approve with questions open. If so, record them as conditions.

## 4. GitHub Issue drafts

Assignees, labels, estimates and dates are left out on purpose.

### KH-0: Vesper Knowledge Hub

**Phase:** Whole project (parent Issue)

**Objective.** Give Vesper's AI agents reliable, traceable knowledge about our architecture, decisions and code, maintained in GitHub and available through one service.

**Scope of work**
- Track the project phases and their Issues.
- Confirm sponsorship, the HLD approver and the content reviewers (Q1).
- Confirm the project track and the correct HLD and Issue templates.
- Confirm where the project documents live in the organization's GitHub.

**Deliverables**
- Links to the current HLD, ADRs and project status.
- Recorded answer to Q1.

**Acceptance criteria**
- [ ] The HLD approver and at least one content reviewer besides the author are named.
- [ ] Track, templates and document location are confirmed.
- [ ] All phase Issues are closed or explicitly dropped.

**Dependencies:** None

**Stakeholders:** Team lead, Vesper engineers

**References:** HLD 1, 2, 8 and 9 (Q1)

---

### KH-1: Evaluate the internal Bedrock knowledge service

**Phase:** HLD

**Objective.** Decide whether to reuse, extend or not use the existing internal service before designing our own. ADR-004 depends on this result.

**Scope of work**
- Meet the service owner and review what the service does today.
- Check it against the reuse test: approved for our data, returns passages with source and revision, isolates Vesper's content, propagates deletions, has a support owner.
- Record how it handles sign-in, network access and publishing.
- If a requirement fails, ask whether it can be fixed.

Out of scope: building a prototype or onboarding Vesper content.

**Deliverables**
- Short comparison of the service against the reuse test.
- Recommendation: reuse, extend or build.
- Proposed update to ADR-004.

**Acceptance criteria**
- [ ] Every reuse criterion is marked met, not met or unknown, with its source.
- [ ] The recommendation explains the trade-offs.
- [ ] The effect on KH-2, KH-3 and KH-4 is stated.

**Dependencies:** None. Its result affects KH-2, KH-3, KH-4 and KH-6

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
- Confirm whether the selected services are approved for this data in Frankfurt.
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
- Review the account's purpose, classification and existing deployment roles.
- Present the logical communication diagram and the private access requirement.
- Identify feasible ways for Kiro and Crew Bots to reach the Gateway privately.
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

### KH-4: Validate Entra ID sign-in and MCP access from Kiro

**Phase:** HLD

**Objective.** Confirm that engineers can use the Hub from Kiro and Crew Bots with their existing organizational identity.

**Scope of work**
- Confirm with the Entra ID administrators that the Hub can be registered and limited to an approved group.
- Confirm whether a custom MCP server is allowed in our Kiro setup, and how it is approved.
- Check that both Kiro and Crew Bots support the required sign-in.
- If a hands-on test is needed, agree its scope and approval first.

Out of scope: token settings, application configuration and identity for cloud-hosted agents.

**Deliverables**
- Written answers to Q7 and Q8.
- List of required approvals and known limitations.
- Proposed updates to ADR-006 and ADR-008, if needed.

**Acceptance criteria**
- [ ] The use of Entra ID is confirmed as possible, or an alternative is proposed.
- [ ] The MCP server is allowed, refused or linked to a named approval process.
- [ ] Any difference between Kiro and Crew Bots is documented.

**Dependencies:** First findings from KH-1

**Stakeholders:** Entra ID administrators, Kiro administrators, security architect

**References:** HLD 3.5, 4.1 and 9 (Q7, Q8), ADR-006, ADR-008

---

### KH-5: Define the knowledge scope and prepare knowledge discovery

**Phase:** HLD

**Objective.** Agree what the Hub covers first, and prepare the later mapping of repositories, documents and missing knowledge.

**Scope of work**
- Review the proposed page types with Vesper engineers.
- Confirm the first content: protection requirement, Dev/Prod, Trusted/Untrusted, Workshop and Runtime, rulesets, Toolchain, and one or two code pages.
- Name a knowledgeable person and an approving owner for each topic.
- Define what the mapping will record for each source: owner, location, quality, sensitivity and gaps.
- Confirm that `vesper-docs` is the right home.
- Collect real questions and tasks to use in the content check.

Out of scope: performing the full mapping, writing the pages and choosing a code indexing method.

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

**References:** HLD 3.3, 8 and 8.1, ADR-002, ADR-003, ADR-009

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
- [ ] Q1, Q2, Q3, Q4 and Q6 are answered.
- [ ] Q5, Q7 and Q8 have a feasible direction, or the approver accepts them as open.
- [ ] Every ADR is Accepted, Rejected or explicitly left Proposed with a reason.
- [ ] Approval is recorded in GitHub by the named approver.

**Dependencies:** KH-0 (approver named), KH-1, KH-2, KH-3, KH-4, KH-5

**Stakeholders:** HLD approver (to be named), Vesper reviewers, Thunder, security architect

**References:** Full HLD, all ADRs

---

### KH-7: Check that the first knowledge pages improve agent results (planned)

**Phase:** Content check, before the LLD

**Objective.** Test whether approved pages help agents before building a service around them.

**Scope of work**
- Write and approve the first 10-15 pages.
- Run the agreed tasks with and without the pages, as plain files and with no new infrastructure.
- Have someone other than the author score the results.

**Deliverables**
- Approved first pages.
- Baseline and results.
- Recommendation: continue to the LLD, improve the content or change the design.

**Acceptance criteria**
- [ ] Reviewers confirm the pages are accurate.
- [ ] Each task has at least three runs with and three without the pages.
- [ ] The result shows whether agents made fewer wrong assumptions.

**Dependencies:** KH-2 (classification), KH-5, KH-6

**Stakeholders:** Vesper engineers, content owners

**References:** HLD 8, 8.1 and 8.2

Refine this draft after KH-5 and KH-6, then create the Issue.

## 5. Dependencies and approval gates

```mermaid
flowchart LR
  K0[KH-0 Approver named] --> K6
  K1[KH-1 Internal service] --> K3[KH-3 Hosting and network]
  K1 --> K4[KH-4 Sign-in and MCP]
  K1 -.-> K2[KH-2 Classification]
  K2 -.-> K5[KH-5 Knowledge scope]
  K1 --> K6[KH-6 HLD approval]
  K2 --> K6
  K3 --> K6
  K4 --> K6
  K5 --> K6
  K6 --> K7[KH-7 Content check]
  K7 --> L[LLD]
```

Solid arrows are dependencies. Dotted arrows mean the result affects part of the work, but the Issue can start without it.

| Gate | What is known | What is missing |
|---|---|---|
| G0-G2 | Referenced in the team process | Definitions |
| HLD approval | Required before the LLD | Named approver and process |
| Security review | Final presentation goes to the security architect | Which teams must approve, and when |
| G3 | LLD pull request approved by two teammates or the team lead | Nothing |
| G4 | Acceptance criteria in the LLD test plan | Criteria are written with the LLD |
| Pilot | Proposed success and stop criteria in HLD 8.2 | Agreement and quality targets |

**Decision points that could change the plan**

| If | Then |
|---|---|
| KH-1 recommends reuse | Revise ADR-004, shrink or drop KH-3 and KH-4, and simplify the implementation |
| KH-2 rejects the audience | Change the first content or the audience before KH-7 |
| KH-2 rejects the services, or KH-3 finds no private access | Reopen ADR-004 before HLD approval |
| KH-7 shows no improvement | Fix the content first. Don't start the LLD |

## 6. High-level plan for later phases

These are planning notes, not Issues. Each phase is broken down only when the previous one is approved.

| Phase | Expected areas of work | Break down after |
|---|---|---|
| **Knowledge discovery** | Map repositories, documents, missing knowledge and eligible content | KH-2 and KH-5 |
| **LLD** | Components and interfaces, access and network design, publishing, page header, code knowledge method, test plan (G4), cost, operations | KH-6 and KH-7 |
| **LLD review** | Pull request review and security review (G3) | LLD draft |
| **Implementation** | Content checks in GitHub, publishing, retrieval service, sign-in, Kiro integration | G3 |
| **Testing and validation** | Access, deletion, injection, retrieval quality and recovery tests | G3, using the G4 criteria |
| **Pilot and rollout** | One user, then the Vesper team, measured against HLD 8.2 | G4 met |
| **Documentation and readiness** | User guide, content maintenance guide, support contact, recovery steps | Pilot planning |

If KH-1 recommends reuse, most of the retrieval service work is replaced by onboarding to the existing service.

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
| **KH-7** | After KH-5 and KH-6 |
| **Later phases** | After the gate shown in section 6 |

**Before creating anything**

1. Compare the structure with one existing Vesper project.
2. Move the drafts into the official Issue template.
3. Confirm the repository and project board.
4. Get the proposed structure approved.
