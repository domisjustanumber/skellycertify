# 5BM6 — The app offers the exact file before a send; it does not have to show it

**Status:** absorbed into [`report-format.md` 4.1](../../report-format.md#41-content),
[6](../../report-format.md#6-privacy-rules), [8](../../report-format.md#8-versioning-of-the-format),
[`relay/README.md` Answers for the app developers](../../relay/README.md#answers-for-the-app-developers),
2026-12-04 (direct commit to `main`). Accepted 2026-12-04 (owner).

## Decision

Before the app sends a report to the relay, the app must offer the person the exact file: a way to
open it. The person can send the file and not open it. The app must still get the clear consent of
the person to send. The note must be clean before the app offers or sends the file (rule 18 of
[section 6](../../report-format.md#6-privacy-rules)).

The schema id stays `skellycertify.report/1.10.0`. The change fixes text of the document. It changes
no field, no allowed value and no check of the relay. The owner decided it on 2026-12-04.
[Section 8](../../report-format.md#8-versioning-of-the-format) lists it in the 1.10.0 item.

## Reason

The "Submit report" button of freemocap sends at once. A second button opens the exact file. The
owner keeps this design. The consent is the "send" of the person. The relay checks the file and the
note, so the file stays safe when the person does not open it.

## Alternatives rejected

- Keep "show": the app must show the exact file before each send. This forces a view that the app
  of freemocap does not have.

## Open work

See [open-work.md](../open-work.md).
