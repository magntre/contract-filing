# Magntre filing contract

The contract of a plugin that files returns with a tax authority: what a plugin that calls it can rely on, and what
another filing plugin has to do to take its place. It is in early development and has no release.

| Contract | Package | What it is for |
|---|---|---|
| [Filing](docs/plugins/filing.md) | `magntre.filing.v1` | filing what another plugin has worked out, and holding the tax numbers that takes |

It knows no country. Each tax authority gets a plugin of its own on this contract.

A contract is two things, which together are all that an implementation or a caller in any language gets: the
`.proto` files in [`proto/`](proto) and the [written behaviour](docs/plugins/README.md). There is no server,
client or generated code here. Calls are authorised by tokens of the
[platform core](https://github.com/magntre/core).

## Depending on it

Copy the folders `proto/` and `docs/plugins/` at one commit into your repository, record the commit beside the
copy, and generate code from your copy with the tools of your language. Do not edit the copy. To move to a
later commit, copy both folders again, and first read what changed in the written behaviour.

## Versions

From release 0.1, changes within a major version only add: messages, methods and fields with new numbers, and a
number is never reused. Before 1.0 the second number is the major version, so 0.2 may break what 0.1 did and
0.1.1 may not. Before release 0.1 the contract can change in any way.

What a caller can observe is part of a contract, not only the shape of the messages: which calls are refused and
with what reason, how a repeat is answered, defaults and ordering. A change that makes a request that worked
fail, or that gives a caller a new reason to handle, is not an addition.

Each release has notes that say what a caller has to do, written from
[the template](docs/releases/TEMPLATE.md). The notes of the next release are collected in
`docs/releases/next.md`.

`./dev breaking` compares the `.proto` files with `main` and with the last release. A break against `main`
passes only when the change adds a line starting with `- ` under `## Breaking changes` in those notes, where it
is reviewed with the change. A break against the last release needs such a line to be there. The release
that carries it gets the version number [Versions](#versions) asks for, which the check does not judge. No tool
sees a break of the written behaviour, so the same line is added by hand.

## Development

You need Git and Docker with the Compose plugin. Every tool runs in a container through `./dev`:

    ./dev check            what the CI build runs: lint, format and checks of the text
    ./dev breaking         finds breaking changes; needs origin/main and the release tags to be fetched
    ./dev buf format -w    formats the .proto files

## License

[Apache License 2.0](LICENSE).
