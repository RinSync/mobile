# Build Flutter client

Status: draft / 0.1.0

Use shared API contract, OS secure storage, lifecycle-aware reconnect, push notifications without message content by default, media permission prompts and offline read cache. Android/iOS targets.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.
