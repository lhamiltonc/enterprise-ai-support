# Enterprise AI troubleshooting
## SSO
Confirm scope, identity provider, affected users and recent changes. Compare SAML issuer, audience, ACS URL, certificate validity and clock skew against approved configuration. Never request raw assertions containing personal data; redact evidence.
## API
Separate authentication (401), authorization (403), throttling (429) and service failures (5xx). Capture request ID, UTC time, sanitized request shape and response status. Respect retry-after and use bounded exponential backoff for retryable requests.
## Fictional case
A tenant reports sign-in failures after certificate rotation. Confirm the new certificate fingerprint through approved channels, compare configuration and coordinate a controlled update with the tenant administrator. Verify a test user and document rollback.
## Escalation
Include scope, impact, reproduction, expected versus actual behavior, evidence and next owner. Never expose API keys or customer prompts.