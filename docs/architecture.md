# Architecture

## Purpose

MJE | AI Marketing Manager is an n8n workflow designed to support a repeatable LinkedIn content process for MJE Data Consulting. It combines research, drafting, human review, and gated publication.

## High-level flow

1. **Trigger and context** — The workflow starts from its configured trigger and loads the business context used to guide content decisions.
2. **Portfolio research** — GitHub data is used to review relevant public repositories and README material. The workflow is configured to focus on a limited set of recent, relevant public repositories.
3. **External research** — Tavily provides supporting web research where needed. Market claims should be grounded in sources rather than invented.
4. **Content generation** — OpenAI generates a proposed post using MJE's positioning, voice, and content rules.
5. **Proposal preparation** — The proposal is assembled with its metadata and version information.
6. **Human approval** — Gmail sends the proposal for review and waits for a decision.
7. **Decision handling** — Approval, rejection, and change requests are mapped to workflow states. Revision handling is bounded.
8. **Publication gate** — The workflow checks the approval state, proposal identity/version, and the publishing enablement setting before attempting LinkedIn publication.
9. **History and state** — n8n Data Tables retain content calendar and approval-history records.

## Integrations

| Component | Responsibility |
|---|---|
| n8n | Workflow orchestration, branching, state handling |
| GitHub | Read public portfolio evidence |
| Tavily | Web research |
| OpenAI | Draft and revise content |
| Gmail | Human approval interaction |
| LinkedIn | Publish approved content |
| n8n Data Tables | Content calendar and approval history |

## Control design

- Human approval is part of the publication path.
- Proposal versions and hashes are checked to reduce the risk of approving one version and publishing another.
- A dedicated `linkedin_publish_enabled` setting acts as an additional publication gate.
- Revision requests are limited rather than allowed to loop indefinitely.
- The workflow's publishing behavior should be monitored through n8n execution history.

## Scope and limitations

This documentation describes the observed workflow design and tested behavior. It is not a guarantee that every branch, integration failure, rate limit, or recovery scenario has been validated. Confirm the current workflow configuration in n8n before operational changes.
