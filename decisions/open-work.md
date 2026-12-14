# Open work

This file holds the open work of the [decision log](README.md). Read the items that apply to your
task. Delete an item when its work is done. The PR that closes an item records the result.

- **The first real certify report.** `reports/` holds no report yet. Run skellytracker's
  `tools/certify_platform.py` on a computer of the owner, send the file through the relay, and
  review it with [`review.md`](../review.md).
- **The relay: turn off the test mode.** The live relay runs in test mode since 2026-11-20 for the
  first hand-ins from freemocap. No report counts as evidence while it is on. Set `TEST_MODE` to
  `"false"` in `relay/wrangler.jsonc` and deploy, with the approval of the owner.
- **The relay: measure the size limit against a real report.** The relay refuses a file larger than
  262,144 bytes (`MAX_BYTES` in `relay/src/handler.js`). The first full report of skellytracker in
  format 1.10.0 (2026-11-23, five labels on two GPUs, 152 checks) has 38,518 bytes as a file. The
  specification of skellycam gives a limit of 128 KiB for a full report with four cameras. This limit is an estimate, not a measurement. An app report with six cameras can then be
  larger than the limit of the relay. The owner decided on 2026-11-23 to keep the limit until a real
  report is measured. When the first full report of skellycam exists, put it and a full report of
  skellytracker in one file. Measure the size of the file and the time of the checks of the relay.
  The CPU limit of the relay is 10 ms for each request ([`relay/README.md`](../relay/README.md)).
  Increase `MAX_BYTES` only if the measurement shows that it is necessary.
- **The relay: the versions of skellyspecs (skellyspecs ADR-6V2R).** The report format is now in
  skellyspecs (`certify-reports/`), and skellyspecs gives its version in `formats.toml`. Pin a
  full commit SHA of skellyspecs, not a tag (skellyspecs ADR-35EN). Accept a pre-release
  `skellycertify.report/X.Y.Z-alpha.N` of a known major. Test the relay against the schema ids that
  `formats.toml` of the pinned commit gives. The open
  work of the format, and the requests from packages, are in skellyspecs
  `certify-reports/decisions/open-work.md`.
