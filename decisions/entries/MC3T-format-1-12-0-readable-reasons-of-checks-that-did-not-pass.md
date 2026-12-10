# MC3T — Format 1.12.0: readable reasons in the table of the checks that did not pass

**Status:** absorbed into [`report-format.md` 4.2](../../report-format.md#42-layout),
[5.3](../../report-format.md#53-common-reason-codes),
[5.4](../../report-format.md#54-codes-of-a-package),
[8](../../report-format.md#8-versioning-of-the-format),
[`relay/README.md` The issue](../../relay/README.md#the-issue), 2026-12-10 (direct commit to
`main`). Accepted 2026-12-10 (owner).

## Decision

1. Part 8 of [4.2](../../report-format.md#42-layout) is the table `| Package | Module | Reason |`.
   The columns `Test` and `Result` go. The same checks get a row as before.
2. `Reason` is the text for the person of the reason code. The list of codes of a package gives the
   text of each of its codes ([5.4](../../report-format.md#54-codes-of-a-package)). This format
   gives the texts of the common codes of a check or a section
   ([5.3](../../report-format.md#53-common-reason-codes)).
3. A code has one text: the text of the owner of the code. An app that writes the report file uses
   the text of the package. It does not replace it.
4. A code with no text shows `did not pass a check`.
5. A code can be marked as a note for the team. A check with such a code has no row. `not-built` is
   such a code.
6. Rows that are the same are one row.
7. A text has at most 200 characters, uses only the characters of rule 18 and obeys rule 17.
8. The relay copies the rows of the table from the Markdown part into the issue. It puts each cell
   through its normal filter for a value of a report. It does not compare the table with the JSON,
   and it never refuses a report because of the table.
9. A report of 1.11.0 or earlier keeps the old table. The relay builds the issue table of such a
   report from the JSON, as before.
10. This is a minor change, 1.12.0, as the change of a table header in 1.10.0.

## Reason

- A person reads the Markdown part and the issue. A reason code is not easy to read. The owner asked
  for a readable reason in both places.
- The JSON part keeps each check name, result and code. The team and an agent read the details
  there. So the Markdown table needs no accuracy check, only a safety check.
- One text for each code, kept by its owner, gives the same words in each app and in each issue.

## Alternatives rejected

- A view only in freemocap. The View reports window shows the report file as it is sent, so the app
  cannot change the table alone.
- A text field in the JSON. It adds free text to the data. The owner chose to copy the Markdown
  table into the issue instead.
- The issue keeps the codes. The owner wants the same easy table in the issue.
- The relay compares the table with the JSON and refuses a mismatch. The table is for reading only.
- An app replaces the texts of a package. The report file and the issue can then differ between
  apps for one code.

## Open work

[open-work.md](../open-work.md)
