# 664C — The schema id of the report file and of each module report

**Status:** absorbed into [`report-format.md` 8](../../report-format.md#8-versioning-of-the-format),
[`relay/README.md` The issue](../../relay/README.md#the-issue), 2026-12-10 (direct commit to
`main`). Accepted 2026-12-10 (owner).

## Decision

1. The schema id of the report file is the version of the program that writes the file. It decides
   the form of the Markdown part.
2. The schema id of a module report is the version of the package that wrote it. It decides the
   rules for that module report.
3. One file can hold module reports with different schema ids of one major version. This replaces
   the rule "The module reports and the report file of one run use the same schema id" of
   [section 8](../../report-format.md#8-versioning-of-the-format).
4. The relay takes the form of the issue table of part 8 of
   [4.2](../../report-format.md#42-layout) from the schema id of the file, not of the first module.
5. This change of the text is in format 1.12.0. It changes no field and no allowed value.

## Reason

- The packages and the app release on their own. freemocap writes 1.12.0 while skellycam still
  writes 1.11.0. One rule for each run forces them to release each format version together.
- The rules of [7.1](../../report-format.md#71-validity) already apply by the version of each
  module report, and a reader of major version 1 reads each 1.x module report.
- The writer of the file writes the Markdown part. So the relay must read the form of the copied
  table from the schema id of the file. Before, a 1.11.0 module first in a 1.12.0 file gave the old
  table.

## Alternatives rejected

- Keep the rule. freemocap must then write 1.11.0 until skellycam moves, and each later format
  version needs a joint release.

## Open work

[open-work.md](../open-work.md)
