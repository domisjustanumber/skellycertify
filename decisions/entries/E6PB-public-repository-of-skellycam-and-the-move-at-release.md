# E6PB — The public repository of skellycam; the three repositories move at the release

**Status:** absorbed into `skellyspecs/certify-reports/report-format.md#9-packages`,
`skellyspecs/certify-reports/report-format.md#8-versioning-of-the-format`, 2026-12-04 (direct commit to `main`).
Accepted 2026-12-04 (owner).

## Decision

The public repository of skellycam is `https://github.com/domisjustanumber/skellycam` for now. A
commit on each pushed branch of the three repositories (skellytracker, freemocap, skellycam)
counts. At the release, each of the three repositories moves to the freemocap organisation.
Section 9 (skellyspecs `certify-reports/report-format.md#9-packages`) then names the new repositories.

The schema id stays `skellycertify.report/1.10.0`. The change fixes text of the document. It changes
no field, no allowed value and no check of the relay. The owner decided it on 2026-12-04.
Section 8 (skellyspecs `certify-reports/report-format.md#8-versioning-of-the-format`) lists it in the 1.10.0 item.
Statement 8 of [`review.md`](../../review.md) and the term "public repository" stay true.

## Reason

skellycam now has a public repository, so a commit of skellycam can count as public. The owner plans
the move of the three repositories at the release.

## Alternatives rejected

- Leave the repository of skellycam unset. A reviewer cannot confirm a commit of skellycam.

## Open work

See [open-work.md](../open-work.md).

_Edited 2026-12-11 (this PR): link repair._
