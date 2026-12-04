# 9HHK — A package can read git at run time only from a source checkout

**Status:** absorbed into [`report-format.md` 2.5](../../report-format.md#25-runtime-rules),
[8](../../report-format.md#8-versioning-of-the-format), 2026-12-04 (direct commit to `main`).
Accepted 2026-12-04 (owner).

## Decision

A package that runs from a source checkout can read git to get its commit and the state of its tree.
A frozen or installed build must not need git. It gets its commit from metadata that the build
writes. The fields `commit` and `tree_modified` of
[3.2](../../report-format.md#32-package) do not change.

The schema id stays `skellycertify.report/1.10.0`. The change fixes text of the document. It changes
no field, no allowed value and no check of the relay. The owner decided it on 2026-12-04.
[Section 8](../../report-format.md#8-versioning-of-the-format) lists it in the 1.10.0 item.

## Reason

A source checkout has git, and git is the only source of `tree_modified`. A frozen or installed
build can run on a system with no git.

## Alternatives rejected

- Keep "the function must not need git at run time" for all builds. A source checkout then cannot
  report `tree_modified`.

## Open work

See [open-work.md](../open-work.md).
