# Decision log: historical entries

<!-- kit:historical-intro -->
These entries are `rejected`, `superseded by XXXX`, `absorbed into <path>#<anchor>`,
`evidence; used by XXXX`, `evidence; replaced by XXXX` or `done`. They are not in the read path. Read an entry here only to find
the reason for a decision. The [index](README.md) has the Active and Proposed entries and the
[Rules](README.md#rules).
<!-- /kit -->

### Historical

| # | Decision | Status |
|---|----------|--------|
| [6ARW](entries/6ARW-lost-issue-lookup-by-bot-author.md) | The lookup of a lost issue takes only an issue whose author is the `Bot` account `GITHUB_APP_BOT_LOGIN`, not `performed_via_github_app` | absorbed into `skellyspecs/certify-reports/report-format.md#31-fields`, `skellyspecs/certify-reports/report-format.md#33-host`, `skellyspecs/certify-reports/report-format.md#41-content`, `skellyspecs/certify-reports/report-format.md#6-privacy-rules`, `skellyspecs/certify-reports/report-format.md#8-versioning-of-the-format`, [relay/README.md What the relay does](../relay/README.md#what-the-relay-does), [The issue](../relay/README.md#the-issue), [Answers for the app developers](../relay/README.md#answers-for-the-app-developers), [Limits](../relay/README.md#limits), [8. Check the variables](../relay/README.md#8-check-the-variables), [22](../relay/README.md#22-costs-and-free-plan-limits), [Part 2](../relay/README.md#part-2-the-github-app), [5. Check that the app files the issues](../relay/README.md#5-check-that-the-app-files-the-issues), [7. Protect the branch main](../relay/README.md#7-protect-the-branch-main), [Limits of this design](../relay/README.md#limits-of-this-design), [review.md 3](../review.md#3-check-privacy) |
| [E6PB](entries/E6PB-public-repository-of-skellycam-and-the-move-at-release.md) | The public repository of skellycam; the three repositories move to the freemocap organisation at the release; text only, the schema id stays 1.10.0 | absorbed into `skellyspecs/certify-reports/report-format.md#9-packages`, `skellyspecs/certify-reports/report-format.md#8-versioning-of-the-format` |
| [MM1F](entries/MM1F-relay-hardened-after-security-review.md) | The relay is hardened after a security review: privacy rules 17 to 20, the clean note, a cap on commits, no CORS, `text/markdown` only | superseded by 6ARW |
