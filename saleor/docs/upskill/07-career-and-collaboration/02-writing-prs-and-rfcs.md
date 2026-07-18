# Writing PRs And RFCs

## PR Description Template

- What changed
- Why
- How it was tested
- Risks
- Rollback or follow-ups

## Commit Message Guidance

Follow the repository guidance in [CONTRIBUTING.md](../../CONTRIBUTING.md#L343-L360): short imperative subject, optional body, one logical concern per commit.

## When To Write An RFC

Write one when:

- changing auth semantics
- changing webhook or GraphQL public contracts
- changing migration strategy
- refactoring a large cross-layer flow

## Mini RFC Template

- Problem
- Current behavior
- Proposed change
- Alternatives considered
- Risk and rollback
- Test strategy
- Open questions

