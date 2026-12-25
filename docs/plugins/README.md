# The contract

What a plugin that calls a filing plugin can rely on, and what a server of the contract does. The contract is the
`.proto` files of [`/proto`](../../proto) and one page here. They depend on the code of no implementation: a caller or
an implementation copies both folders at one commit. How the contract may change is under
[Versions](../../README.md#versions).

| Page | Package |
|---|---|
| [Filing](filing.md) | `magntre.filing.v1` |

## Calling

A call is gRPC over TLS with a token that the platform core minted for the target and the method, sent as
`authorization: Bearer <token>`. The token, the TLS rules and how a caller finds the target that offers a method
are in the core's [token specification](https://github.com/magntre/core/blob/main/docs/spec/token.md) and
[API](https://github.com/magntre/core/blob/main/docs/spec/api.md).

The call is made for the tenant of the token, never for a field of the request. Set a deadline on every call.

A request is at most 4 MiB, counted after decompression; a larger one answers `RESOURCE_EXHAUSTED`. A server may
limit how many calls run at once: it queues none, and refuses one over the limit with `RESOURCE_EXHAUSTED`, after
which the call did not happen and can be sent again later. A request that is too large fails however often it is
sent: split it.

`UNAUTHENTICATED` and `PERMISSION_DENIED` are as the core's specification says. No answer holds an enum value
named `_UNSPECIFIED`.

## Another implementation

It registers the same scope names with the same methods, serves [the person's page](filing.md#the-persons-page), and
answers as these pages say. It serves one authority, and documents what that country's filings take. The core checks
none of this, so the operator who installs one trusts it.
