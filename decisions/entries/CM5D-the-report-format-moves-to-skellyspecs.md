# CM5D — The report format moves to skellyspecs

**Status:** accepted, 2026-12-11 (user; answer Q9 of the task "Move file format versions into
skellyspecs as SemVer", and skellyspecs ADR-6V2R).

## Decision

1. **Format.** The certify report format is in skellyspecs, in `certify-reports/report-format.md`.
   skellyspecs gives its version in `formats.toml` (skellyspecs ADR-YA05). The schema id keeps the
   form `skellycertify.report/X.Y.Z`. The version stays `1.12.0`.
2. **Pointer.** [`report-format.md`](../../report-format.md) of this repository is a pointer to
   skellyspecs. Do not change the format here.
3. **Entries.** The 29 entries of the format moved to the log `certify-reports/decisions/` of
   skellyspecs with their IDs. This log cites them as plain text `skellyspecs ADR-<ID>`. The
   entries 0001, 6ARW, MM1F, TK35, E6PB and this entry stay here.
4. **What stays.** The relay, the issue form, [`review.md`](../../review.md) and the reports stay
   here. A link of this repository to a section of the format is code text, for example
   skellyspecs `certify-reports/report-format.md#42-layout`.
5. **Relay.** When a change of the format touches a field or a value that the relay checks, the
   relay and its tests change here. The relay pins skellyspecs, and it accepts a pre-release
   `X.Y.Z-alpha.N` of a known major ([open-work.md](../open-work.md)).

## Reason

- The user's rule (2026-12-11): each file format takes its version from skellyspecs and uses
  SemVer.
- The user (answer Q9): move the format and keep the relay and the inbox here.

## Open work

See [open-work.md](../open-work.md).
