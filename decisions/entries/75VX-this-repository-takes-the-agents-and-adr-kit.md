# 75VX — This repository takes the agents and ADR kit: `kit.toml`, skills in `.agents/skills/`, 18 skipped units

**Status:** accepted, 2026-12-14 (user). It stays accepted: the list of skipped units has no absorb
document.

## Decision

This entry changes items 1, 2, 4 and 6 of
[ADR-0001](0001-decision-log-agents-md-and-private-data.md). Its other items do not change.

1. **Kit.** `tools/kit_sync.py` syncs the kit text with `repo-kit/` of freemocap/project. The first
   pull takes version 1.0.0-alpha.0, commit `c4876045c7bf2a12af1b8659847a0de7d2e3b7a1`.
   [Section 4](../../AGENTS.md#4-project-rules) of `AGENTS.md` gives the rules for the kit text.
2. **Values.** `kit.toml` holds the values of this repository for the tools. It replaces the constants
   in the tools, for example `LOG_DIRS` and `ALLOWED_EMAILS`. It allows the two reviewed test
   addresses of the relay.
3. **Skills.** The skills are in `.agents/skills/`. Git does not track `.claude/`.
   [Section 2](../../AGENTS.md#2-skills) of `AGENTS.md` gives the rules.
4. **Log.** The Evidence table is in [`evidence.md`](../evidence.md). The rules for a change to the
   log are in the skill [`change-decision-log`](../../.agents/skills/change-decision-log/SKILL.md).
5. **Skipped units.** `[sync] skip` of `kit.toml` holds 18 units:
   - the five units of the other-systems rule and the two units of the certify tree rule, because
     this repository has no certify self-test;
   - the six units of the UI style system, because it has no UI;
   - five units of the versions and releases, because this repository makes no release:
     `AGENTS.md#versions`, `towncrier.toml`, `.github/workflows/versions.yml` and the skills
     `add-change-note` and `release-version`.
6. **`tools/release.py` stays.** The hook block `local-hooks` runs its `check`. The check passes in a
   repository with no bumpver config.
7. **Relay.** The relay has no version number. The tag of each deploy records the commit
   ([step 11](../../relay/README.md#11-deploy) of the relay README).

## Reason

- The kit files here were a copy of 2026-11-19. The copy had no link to the kit, so this repository
  got no later change of the kit.
- Nobody installs the relay, and only one copy is live. Nothing read the `version` of
  `relay/package.json`, and it stayed `1.0.0`. skellyspecs gives the version of the report format.

## Alternatives rejected

- **Wait for the first release of the kit.** The other repositories of the workspace take the alpha
  version now. A later pull takes the release.
