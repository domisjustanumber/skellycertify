# W2TK — The camera name when the product text is empty or cannot be read

**Status:** absorbed into [`report-format.md` 6](../../report-format.md#6-privacy-rules),
[8](../../report-format.md#8-versioning-of-the-format), 2026-12-09 (direct commit to `main`).
Accepted 2026-12-09 (owner).

## Decision

Source 5 of rule 16 of [section 6](../../report-format.md#6-privacy-rules) also applies when
source 3 gives no text. Source 3 gives no text when the package cannot read the USB product string,
or when the filter of rule 16 leaves no character (for example `!!! ###`). Such a camera has the
name `Camera vvvv:pppp`.

All other rules of [ADR-PS04](PS04-personal-device-class-text-before-product-string.md) stay. This
entry does not supersede it.

This change of the text is in format 1.11.0. It changes no field, no allowed value and no check of
the relay, so the schema id stays `skellycertify.report/1.11.0`
([section 8](../../report-format.md#8-versioning-of-the-format)).

## Reason

- Rule 16 gave no name for a camera with a known USB id that is not in the list and has no usable
  product text. Source 5 covered only a name that a rule refuses.
- `Camera vvvv:pppp` already exists, holds no personal data and identifies the model.
- skellycam already writes this name in this case. It asked for the rule on 2026-12-09.

## Alternatives rejected

- A new fixed text, for example `Camera (no name)`. It drops the USB id, which identifies the model.
- No rule. Each package can then write a different name.
- A patch version 1.11.1. Each writer must then change its schema id with no change of the format.

## Open work

[open-work.md](../open-work.md)
