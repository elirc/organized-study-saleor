# Saleor Upskill Curriculum

This curriculum turns this Saleor backend repository into a deliberate practice lab for engineers who are new to Python and Django, but who want to grow from "I can follow the code" to "I can own changes with judgment." It is grounded in the actual repository shape, test setup, GraphQL surfaces, async jobs, and operational concerns found in this checkout.

Saleor is a headless commerce backend built around Django, GraphQL, PostgreSQL, Celery, and a large modular app layout. The main request surface is the GraphQL API wired in [saleor/urls.py](../../saleor/urls.py#L17-L23), not an in-repo React client. The schema is assembled from many domain modules in [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145). The repo also includes background workers in [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70), webhook transport code in [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147), and a large pytest fixture/test ecosystem in [conftest.py](../../conftest.py#L13-L50).

## Who This Is For

- Brand-new junior engineer new to Python, Django, GraphQL, and large backend repos.
- Junior engineer who already knows basic Python syntax but is new to backend architecture and production habits.
- Mid-level engineer who can ship code, but needs a map of Saleor’s conventions and risks.
- Senior engineer doing architecture review, mentoring, or contribution planning.

## How To Use It

### One weekend

1. Read [00-fast-track.md](./00-fast-track.md).
2. Read [01-system-map.md](./01-codebase-cartography/01-system-map.md).
3. Trace two flows in [05-key-flows.md](./01-codebase-cartography/05-key-flows.md).
4. Do two drills in [01-annotation-drills.md](./04-code-reading-gym/01-annotation-drills.md).

### Two weeks

1. Finish the cartography module.
2. Read the stack module with extra attention to [01-language-runtime-model.md](./02-stack-and-language-mastery/01-language-runtime-model.md) and [02-framework-mental-models.md](./02-stack-and-language-mastery/02-framework-mental-models.md).
3. Work through [05-pattern-catalog.md](./03-architecture-and-patterns/05-pattern-catalog.md).
4. Pick 2-3 tickets from [01-good-first-tickets.md](./06-contribution-practice/01-good-first-tickets.md).

### Eight weeks

1. Complete all architecture and quality modules.
2. Do at least four debugging scenarios and four review katas.
3. Ship one junior ticket and design one mid-level ticket.
4. Write one mini RFC using [02-writing-prs-and-rfcs.md](./07-career-and-collaboration/02-writing-prs-and-rfcs.md).

### Ongoing contribution practice

1. Use the command sheet in [command-cheatsheet.md](./08-reference/command-cheatsheet.md).
2. Before each change, skim [risk-register.md](./08-reference/risk-register.md).
3. After each change, self-score with [learning-rubrics.md](./08-reference/learning-rubrics.md).

## Learning Tracks

- Codebase map: where the major apps, contracts, and flows live.
- Python and Django mastery: mental models for reading and changing the code safely.
- Architecture and patterns: boundaries, invariants, consistency, async work, and permissions.
- Quality engineering: testing, debugging, performance, security, and observability.
- Contribution practice: ticket drills from easy to senior.
- Career growth: review, RFCs, maintainer communication, interview prep.

## Recommended Paths

### Brand-new junior

Start with [00-fast-track.md](./00-fast-track.md), then the cartography module, then the first two stack files. Keep a scratchpad of new words from [03-domain-glossary.md](./01-codebase-cartography/03-domain-glossary.md).

### Junior with basic stack familiarity

Start with the cartography module, then [05-key-flows.md](./01-codebase-cartography/05-key-flows.md), [05-pattern-catalog.md](./03-architecture-and-patterns/05-pattern-catalog.md), and [02-writing-tests-here.md](./05-quality-engineering/02-writing-tests-here.md).

### Mid-level engineer new to this repo

Read [01-system-map.md](./01-codebase-cartography/01-system-map.md), [01-boundaries-and-layers.md](./03-architecture-and-patterns/01-boundaries-and-layers.md), [06-architecture-critique.md](./03-architecture-and-patterns/06-architecture-critique.md), and [01-code-review-mindset.md](./07-career-and-collaboration/01-code-review-mindset.md) first.

### Senior engineer doing architecture review

Read [05-key-flows.md](./01-codebase-cartography/05-key-flows.md), [02-data-model-and-persistence.md](./03-architecture-and-patterns/02-data-model-and-persistence.md), [04-side-effects-async-and-reliability.md](./03-architecture-and-patterns/04-side-effects-async-and-reliability.md), [06-architecture-critique.md](./03-architecture-and-patterns/06-architecture-critique.md), and [risk-register.md](./08-reference/risk-register.md).

## Conventions

- File anchors: prefer links such as [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145). When that is awkward, a `path:line-line` reference is used.
- Fake code: every fake example is labeled `Illustrative fake code: not from this repo.`
- Drills: most sections end with a task, not just a summary.
- Self-grading: strong answers identify boundaries, invariants, failure modes, and test strategy.
- Verification notes: key docs mention what was inspected and what remains uncertain.

## Senior Mindset

A junior often asks, "How do I make it work?" A mid-level engineer asks, "Is this the right pattern for this codebase?" A senior engineer asks, "What does this change commit us to, who pays the cost later, how do we limit blast radius, and what evidence would tell us we were wrong?"

