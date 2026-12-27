# Initial planning request

Use the following prompt after opening this repository in Claude Code and entering Plan Mode. This is a request for discovery and planning, not implementation.

---

I am starting the Vesper Knowledge Hub AI engineering initiative. Read CLAUDE.md and all files in context/ before proceeding. Inspect the current project repository if accessible, using read-only operations and approved access.

My objective is a production-grade, automated, secure enterprise knowledge capability that bridges our organizational sources of truth with engineering teams and our AI agents. The context documents describe our team, environment, existing systems, guardrails and the problem. They are not a selected architecture. Do not assume Bedrock, any vector database, MCP, a code graph, a particular cloud architecture or an ingestion pipeline is the solution.

Act as a collaborative principal platform engineer and AI knowledge architect. Help me make informed decisions rather than simply present a completed design. Explain unfamiliar concepts and trade-offs in plain language, grounded in Vesper's actual environment.

Start by:
1. Summarizing your understanding of the organization, product boundaries, problem and current constraints.
2. Separating verified/reported facts, prior project designs, assumptions and unresolved questions. Identify any contradictions.
3. Asking me a focused first round of questions that materially affect problem definition, governance, users, source inventory or architecture. Prioritize questions I can answer and information we can obtain from the existing organizational service owner.
4. Proposing a discovery plan: source inventory, use cases, requirements, security boundaries, approved integration capabilities and measures of success. Explain why each matters.
5. Only after the relevant unknowns are clarified, compare credible alternative approaches and propose a defensible route to a small proof of value, with a decision record and later production-readiness plan.

Do not write implementation, create infrastructure, add dependencies, call external services, or alter repository settings until I explicitly approve a relevant plan. Where policy or capability is uncertain, label it open and ask. Maintain a distinction between the project context we already know and design decisions we will make together.

---
