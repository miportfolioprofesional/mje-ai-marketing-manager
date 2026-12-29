# MJE | AI Marketing Manager

An n8n-based workflow that supports the content operations of MJE Data Consulting: research, LinkedIn content drafting, human review, and controlled publishing.

## What it does

- Collects public portfolio and market context to inform content proposals.
- Uses AI to draft LinkedIn posts aligned with MJE's positioning.
- Sends proposals to a human reviewer by email.
- Applies approval, rejection, and revision decisions before publishing.
- Uses version checks and a publishing gate to reduce accidental or stale publication.
- Records workflow state and approval history in n8n Data Tables.

## Workflow overview

The workflow orchestrates n8n, OpenAI, Tavily, GitHub, Gmail, LinkedIn, and n8n Data Tables. Human approval is required before a post can pass the publishing gate.

## Documentation

- [Architecture](docs/architecture.md)
- [Workflow guide](docs/workflow-guide.md)
- [Testing and validation](docs/testing-and-validation.md)
- [Security](docs/security.md)
- [Roadmap](docs/roadmap.md)
- [Screenshots](docs/images/README.md)

## Screenshots

Add the following sanitized screenshots to `docs/images/`:

| File | Description |
|---|---|
| `workflow-overview.png` | Overall n8n workflow |
| `content-generation.png` | Content research and generation |
| `human-approval-flow.png` | Gmail approval and decision handling |
| `linkedin-publishing-success.png` | Successful LinkedIn publishing execution |

## Validation status

A real end-to-end text-only publication test completed successfully on 22 December 2026: a proposal was generated, sent for human approval, approved, and published to LinkedIn. This validates that tested path only; it does not imply that every branch or failure scenario has been tested.

## Important operational notes

- Keep the original n8n workflow export private unless it has been thoroughly sanitized. It may contain internal identifiers, webhook configuration, credential references, and account-specific settings.
- Never commit API keys, OAuth tokens, passwords, approval URLs, webhook URLs, or execution links.
- Confirm the active schedule in n8n before relying on production timing. The exported workflow contained a mismatch between cron expressions and a human-readable schedule note; see [Testing and validation](docs/testing-and-validation.md).

## Project

MJE Data Consulting — independent consulting in data science, analytics, BI, AI, automation, and software development.

Website: https://mjedataconsulting.com
