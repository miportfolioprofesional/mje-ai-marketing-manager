# Workflow Operations Guide

## Before enabling production

1. Confirm the intended n8n workflow is published.
2. Confirm the active trigger and timezone.
3. Confirm the business context and content rules are current.
4. Confirm the Gmail approval destination is the intended professional account.
5. Confirm LinkedIn authorization is valid.
6. Keep `linkedin_publish_enabled` disabled while testing generation and approval behavior.
7. Review the latest executions and resolve any errors before enabling publication.

## Standard content lifecycle

1. The workflow gathers business, portfolio, and research context.
2. The content-generation step prepares a LinkedIn proposal.
3. The proposal is recorded with identifying/version information.
4. Gmail sends the approval request.
5. The reviewer chooses one of the available decisions:
   - **Approve** — allows the approved version to continue toward the publication gate.
   - **Reject** — stops that proposal from being published.
   - **Request changes** — sends the proposal through the revision path.
6. The workflow checks that the proposal identity and version still match.
7. The publishing gate checks the enablement setting and approval status.
8. If all checks pass, the LinkedIn publication step is attempted and the result is reflected in the execution history.

## Approval timing and revisions

The configured Gmail approval interaction has a 20-hour response window. Revision handling is bounded to a maximum of three revision cycles. If an approval request expires or a run fails, inspect the execution and current proposal state before taking action; do not assume an expired request was approved.

## Monitoring

Review n8n's execution list for:
- Trigger runs and their timestamps.
- Research or model errors.
- Gmail approval delivery and response.
- Version/hash validation results.
- Publishing gate decisions.
- LinkedIn publication result.

Do not rely only on the editor view for production activity; published trigger executions are available through the workflow's execution history.

## Safe operational changes

- Test changes with publication disabled.
- Use a fresh proposal/version for approval tests.
- Verify the exact content being approved.
- Enable publication only when the review and gate behavior are understood.
- After a configuration change, run a controlled test and inspect the resulting execution.
