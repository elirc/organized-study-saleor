# Trace Tables

## UI/API Trace: Dashboard Or Storefront GraphQL Request

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| HTTP request arrives | [saleor/urls.py](../../saleor/urls.py#L17-L23) | POST body | client -> Django | route to `GraphQLView` | wrong endpoint assumptions |
| Parse params | [saleor/graphql/views.py](../../saleor/graphql/views.py#L351-L352) | query string, vars, op name | GraphQL view | JSON -> GraphQL inputs | malformed JSON |
| Parse document | [saleor/graphql/views.py](../../saleor/graphql/views.py#L331-L337) | GraphQL document | backend parser | text -> AST | syntax error |
| Validate cost | [saleor/graphql/views.py](../../saleor/graphql/views.py#L429-L451) | numeric cost | validator | AST -> complexity score | expensive query abuse |

## Persistence Trace: Checkout Line Addition

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| grouped line input | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L268-L281) | line data objects | mutation | raw input -> grouped logical lines | duplicate/merge bugs |
| checkout lock | [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L205-L210) | checkout row lock | DB | token -> locked row | stale checkout |
| line lock | [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L212-L216) | checkout line rows | DB | checkout pk -> locked lines | deadlock if order changes |
| create/update/delete | [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L243-L266) | ORM objects | utils | line data -> DB mutation | oversell or duplicate line |

## Auth Trace: JWT To User

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| token extraction | [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L128-L131) | header/cookie token | request | request -> token string | missing token |
| payload decode | [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L131-L137) | dict payload | JWT manager | string -> claims | wrong token type |
| user load | [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L140-L149) | `User` or `None` | dataloader | email -> user | deleted/inactive user |
| revocation check | [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L150-L153) | token key | user model | compare stored vs payload | replayed stale token |

## Error Trace: App Installation Failure

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| mutation request | [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L63-L76) | cleaned input | GraphQL mutation | validate manifest URL and permissions | invalid request accepted |
| enqueue task | [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L84-L86) | job id | mutation -> Celery | sync request -> async job | missing task |
| install fails | [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63) | exception | worker | exception -> message/status | opaque failure |

