# Python Language Runtime Model

## Concept -> Code -> Drill: Python Modules Execute At Import Time

Why it matters: in Django, settings, signal registration, task discovery, and schema assembly often happen during import.

Real code:

- [saleor/settings.py](../../saleor/settings.py#L79-L84) sets process memory limits during import.
- [saleor/celeryconf.py](../../saleor/celeryconf.py#L30-L70) configures Celery and autodiscovers tasks during import.

Failure modes:

- Import side effects that depend on missing env vars.
- Circular imports in large repos.

Drill: find one more import-time side effect in this repo.

## Concept -> Code -> Drill: Classes Describe Data And Behavior

Real code:

- Django models in [saleor/account/models.py](../../saleor/account/models.py#L139-L205)
- GraphQL mutations in [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L123-L201)

Beginner note: in Python, classes are very lightweight compared with some Java mental models. Frameworks like Django and Graphene use class definitions as declarative configuration.

## Concept -> Code -> Drill: Dictionaries Are Often the Mutation Working Shape

Real code:

- `cleaned_input` in [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L139-L150)
- `cleaned_input` in [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L341-L466)

Why it matters: junior engineers often expect a strongly typed DTO at every step. Saleor often converts typed GraphQL input into a cleaned Python dict, then persists from that dict.

Pitfall checklist:

- Do not assume a raw GraphQL input field survives unchanged to the save step.
- Watch for popped keys such as `metadata` and `private_metadata`.

## Concept -> Code -> Drill: Exceptions Are a Control Surface

Real code:

- GraphQL validation errors are turned into API errors in [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L87-L118).
- `PermissionDenied` is raised from decorators in [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L70-L114).

Why it matters: Python code may look linear, but many important failure paths are exception-driven.

## Concept -> Code -> Drill: Context Managers Express Scoped Behavior

Real code:

- [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16) wraps `transaction.atomic()`.
- [saleor/graphql/views.py](../../saleor/graphql/views.py#L223-L229) nests tracing and metrics context managers.

Beginner Django note: `with transaction.atomic():` means "all DB writes in this block succeed together or roll back together."

## Self-Grade

- Weak: can read syntax but cannot explain why dict cleaning or context managers matter.
- Solid: can connect Python constructs to actual Saleor flow steps.
- Strong: can spot where Python flexibility helps and where it hides invariants.

