# Code Review Mindset

## Review Layers

1. Does it work?
2. Is it correct under concurrency, auth, and async failure?
3. Will it stay correct?
4. Does it fit Saleor’s patterns?
5. Is it kind to future maintainers?

## Repo-Specific Checklist

- Does the GraphQL field/mutation description stay accurate?
- Are permission boundaries explicit?
- Are writes atomic where needed?
- Are webhook/plugin side effects dispatched through existing helpers?
- Does the change respect replica vs writer concerns?
- Are tests targeted and readable?

## Good Review Comment Examples

> Can we keep the checkout lock order the same as the existing helper? I’m worried this change could reintroduce deadlock risk in concurrent cart edits.

> This field looks private. Should it use `PermissionsField` so the schema and runtime permission check stay aligned?

