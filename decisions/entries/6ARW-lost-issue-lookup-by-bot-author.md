# 6ARW — The lookup of a lost issue identifies the app by the bot author of the issue

**Status:** absorbed into `skellyspecs/certify-reports/report-format.md#31-fields`,
`skellyspecs/certify-reports/report-format.md#33-host`, `skellyspecs/certify-reports/report-format.md#41-content`,
`skellyspecs/certify-reports/report-format.md#6-privacy-rules`, `skellyspecs/certify-reports/report-format.md#8-versioning-of-the-format`,
[`relay/README.md` What the relay does](../../relay/README.md#what-the-relay-does),
[The issue](../../relay/README.md#the-issue),
[Answers for the app developers](../../relay/README.md#answers-for-the-app-developers),
[Limits](../../relay/README.md#limits),
[8. Check the variables](../../relay/README.md#8-check-the-variables),
[22. Costs and free-plan limits](../../relay/README.md#22-costs-and-free-plan-limits),
[Part 2: the GitHub App](../../relay/README.md#part-2-the-github-app),
[5. Check that the app files the issues](../../relay/README.md#5-check-that-the-app-files-the-issues),
[7. Protect the branch main](../../relay/README.md#7-protect-the-branch-main),
[Limits of this design](../../relay/README.md#limits-of-this-design),
[`review.md` 3](../../review.md#3-check-privacy), 2026-12-04 (direct commit to `main`). Accepted
2026-12-04 (owner).

## Decision

This entry supersedes [ADR-MM1F](MM1F-relay-hardened-after-security-review.md) in full.

Rule 9 of [ADR-MM1F](MM1F-relay-hardened-after-security-review.md) changes. The relay looks for a
lost issue by its marker. It takes an issue only when all of these are true:

- The issue has the label `certify-report`.
- The author of the issue has `user.type` `Bot`.
- The author has `user.login` equal to the variable `GITHUB_APP_BOT_LOGIN`. The value is the bot
  account of the GitHub App of the relay, `skellycertify-relay[bot]`.

The relay does not use `performed_via_github_app.client_id`. `GITHUB_APP_BOT_LOGIN` is a plain
variable in `relay/wrangler.jsonc`. A login is not a secret and not an account id. When the
variable is missing, the lookup takes no issue (fail closed). With the token of Part 1, the lookup
takes no issue. The owner decided this on 2026-12-04.

The other rules of [ADR-MM1F](MM1F-relay-hardened-after-security-review.md) stay. The headings in
the status line above state them.

## Reason

- GitHub gives `performed_via_github_app: null` for each issue that the relay made with its app
  token. So the old lookup never found an issue. After a half-done send (the issue was made, the
  `.issue` file was not written), a retry made a second issue.
- Only the app can write as `<slug>[bot]`. So an issue by another account that holds the marker
  still does not count.
- A variable needs no extra GitHub call. The relay does not need to get the slug of the app with
  `GET /app` and the app JWT.

## Evidence

- Issues 3 to 7 of `domisjustanumber/skellycertify`, found live on 2026-11-23: the relay made them
  with the app token. GitHub gives `user.login` `skellycertify-relay[bot]`, `user.type` `Bot` and
  `performed_via_github_app: null` for each of them.
- `relay/src/github.js`, `findIssue`, and the tests of the lookup in `relay/test/handler.test.js`.

## Alternatives rejected

- Get the slug at run time with `GET /app` and the app JWT. It is correct also after a rename of the
  app, but it is more code and one more call for each lookup. A rename is rare, and the check of
  [Part 2 step 5](../../relay/README.md#5-check-that-the-app-files-the-issues) finds it.
- Make a missing `GITHUB_APP_BOT_LOGIN` give `relay-misconfigured`. The variable is necessary only
  for the lookup. A missing value then stops each send, not only the rare lookup.

## Not repeated

- Do not identify the app of an issue by `performed_via_github_app`. GitHub gives `null` for an
  issue that an app installation token made.

## Open work

[open-work.md](../open-work.md)

_Edited 2026-12-11 (this PR): link repair._
