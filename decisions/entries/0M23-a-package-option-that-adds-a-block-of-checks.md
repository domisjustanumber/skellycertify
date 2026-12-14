# 0M23 — A package option that adds a block of checks

**Status:** absorbed into [`report-format.md` 2.2](../../report-format.md#22-arguments),
[5.7](../../report-format.md#57-the-list-of-check-names-of-a-package),
[8](../../report-format.md#8-versioning-of-the-format), 2026-12-10 (direct commit to `main`).
Accepted 2026-12-10 (owner).

## Decision

1. A package option can add a block of checks to a level. Its default is off.
2. Without the option, the level is complete. The plan does not list or count the checks of the
   block. The report does not hold them, not even as `not-run`. The run is not `partial-run`.
3. With the option, the checks of the block are part of the level, and the usual rules apply.
4. In the list of check names ([5.7](../../report-format.md#57-the-list-of-check-names-of-a-package)),
   an entry of such a check has the key `option` with the name of the option.
5. This change of the text is in format 1.12.0. It changes no field and no allowed value.

## Reason

- skellycam asked on 2026-12-10 (its ADR-V87Y): `opencv_checks=True` adds the OpenCV block to
  `full`. A `full` run without it must be complete.
- [2.2](../../report-format.md#22-arguments) covered only an option that selects a part of a level,
  which gives `partial-run`.

## Alternatives rejected

- The block is part of `full`, so a run without it is `partial-run`. Then no normal `full` run is
  valid evidence.

## Open work

[open-work.md](../open-work.md)
