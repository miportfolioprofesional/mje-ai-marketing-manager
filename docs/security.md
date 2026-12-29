# Security and Data Handling

## Public repository policy

This repository is intended to contain documentation, not live workflow configuration or secrets.

Do **not** commit:
- The original n8n workflow export unless it has been sanitized and independently reviewed.
- API keys, access tokens, OAuth refresh tokens, passwords, or private keys.
- Gmail approval URLs or response tokens.
- n8n webhook URLs, execution URLs, or instance-specific endpoints.
- Credential IDs, internal Data Table IDs, private account identifiers, or other unnecessary internal metadata.
- Private client data, unpublished proposals, or personal information.

The workflow export was intentionally excluded from this documentation repository because exports can expose internal identifiers and account-specific configuration even when obvious API keys are absent.

## Credential management

Keep credentials in n8n's credential store or the relevant provider's secure authorization mechanism. Do not place secrets in prompts, README files, screenshots, issue descriptions, or commit messages.

If a secret is accidentally committed:
1. Revoke or rotate the exposed credential immediately.
2. Remove the secret from the repository.
3. Review commit history and any forks or cached copies.
4. Review provider access logs where available.
5. Treat the credential as compromised even after deletion from the latest revision.

## Human approval and publication controls

- Human review is required before publication.
- The approval flow has a configured response window.
- Version/hash validation helps ensure the reviewed proposal is the one that reaches publication.
- The `linkedin_publish_enabled` setting provides an additional operational gate.
- Keep publication disabled during tests that do not require a real post.

These controls reduce risk but do not replace monitoring and careful review.

## Screenshots

Before adding screenshots, inspect and redact:
- Email addresses and personal profile details that are not necessary.
- Approval links, webhook URLs, tokens, and execution URLs.
- Credential names or IDs where they expose internal configuration.
- Private content or customer information.

Only add screenshots that are safe for a public repository.
