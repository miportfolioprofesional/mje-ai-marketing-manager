# Testing and Validation

## End-to-end test record

**Date:** 22 December 2026  
**Result:** Successful for the tested text-only publication path.

The observed test completed the following sequence:

1. The workflow was manually triggered for a controlled test.
2. A LinkedIn content proposal was generated.
3. Gmail sent a human approval request.
4. The reviewer submitted an approval response.
5. n8n received and processed the response.
6. The publication gate allowed the approved proposal to continue.
7. A text-only post was successfully published to the LinkedIn profile.

This is evidence that this specific end-to-end path worked at the time of the test. It does not validate every content category, branch, error condition, retry behavior, or future production run.

## Known schedule discrepancy

The workflow export contained a mismatch between the cron expressions and the human-readable schedule note.

**Cron expressions in the export:**
- Monday: 12:00
- Tuesday: 12:00
- Wednesday: 13:00
- Thursday: 12:00
- Friday: 11:00

**Human-readable node note:**
- Tuesday: 12:30
- Wednesday: 16:00
- Thursday: 14:30

**Timezone:** `America/Argentina/Cordoba`

These values are inconsistent. Do not treat the note as proof of the active schedule. Inspect the actual Schedule Trigger configuration in n8n, confirm the intended days and times, and verify a production execution timestamp after publishing any correction.

## Recommended validation checklist

- [ ] Schedule Trigger matches the approved production schedule.
- [ ] Workflow timezone is correct.
- [ ] Business context and prompt rules are current.
- [ ] Research sources are available and failures are handled.
- [ ] Generated content contains no fabricated client work, metrics, or outcomes.
- [ ] Approval email reaches the intended reviewer.
- [ ] Approve, reject, and request-changes paths behave as expected.
- [ ] Expired approval requests do not publish.
- [ ] Version and hash checks prevent stale content from publishing.
- [ ] Publication remains blocked when `linkedin_publish_enabled` is false.
- [ ] LinkedIn publication result is checked in the execution history and on LinkedIn.
- [ ] Error paths and operational alerts are reviewed.

## Testing principles

Use non-production or publication-disabled tests wherever possible. A successful execution should be verified from both n8n's execution data and the destination platform. Never infer successful publication solely from an upstream node completing.
