# Next release

## What a caller has to do

Nothing beyond the breaking changes below: this is the first release.

## What an implementation has to do

Nothing: this is the first release.

## Breaking changes

- Against what `main` first had: `replaces` naming a filing with a later standing one in its series is refused, also
  where it was accepted. A caller names the `newest_standing` of that filing.

## Added

- `magntre.filing.v1` with `FilingService`, the scopes `filing.read` and `filing.pay`, and its refusal codes.
