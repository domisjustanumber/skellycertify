# BDJ3 — Format 1.11.0: one standard for modified code, with `tree_check`, `tree_rule` and `dependencies`

**Status:** absorbed into [`report-format.md` 2.5](../../report-format.md#25-runtime-rules),
[3.1](../../report-format.md#31-fields), [3.2](../../report-format.md#32-package),
[5.3](../../report-format.md#53-common-reason-codes), [7.1](../../report-format.md#71-validity),
[8](../../report-format.md#8-versioning-of-the-format), 2026-12-09 (direct commit to `main`).
Accepted 2026-12-09 (owner).

## Decision

The format version is 1.11.0. The schema id is `skellycertify.report/1.11.0`. It is one minor
change. The aim: a report tells whether the certify checks ran against the code of `commit` or
against code that was changed on the computer. The rule is the same for each repository and for
each way of install.

1. The meaning of `package.tree_modified` does not change.
2. `package` can have three optional fields:
   - `tree_check`: how the package found `tree_modified` in this run: `git`, `record`,
     `manifest`, `build-file` or `none`.
   - `tree_rule`: the sha256 of the tree-rule file as committed, or `null` when the package has no
     valid tree-rule file.
   - `dependencies`: one item for each sibling package whose code the run loads, with `name`,
     `version`, `commit`, `tree_modified` and `tree_check`.
3. The code of a package is each file in the code roots of its tree-rule file
   `certify-tree-rule.toml`. Model files are not code.
4. Each package that writes a module report and each sibling in `dependencies` keeps a tree-rule
   file. Today these are skellytracker, skellycam, freemocap, skellyforge, skellysync, skellylogs,
   skellypings and the Blender add-on.
5. A tree-rule file that the commit holds and the tree does not gives `true`. A commit with no
   tree-rule file gives `null`.
6. Two new common reason codes, for schema 1.11.0 or later:
   - `tree-not-checked`: `tree_modified` is `false`, but `tree_check` is not `git`, `record` or
     `manifest`.
   - `dependency-modified`: an item of `dependencies` has a `tree_modified` that is not `false`,
     or a `tree_check` that is not one of these three values.
7. The shared part of the tree rule and the shared test cases are in the agents-and-ADR kit. Each
   repository runs the cases with its own code. The cases name
   [`report-format.md` 3.2](../../report-format.md#32-package) as their source. A case that changes
   the meaning of `true`, `false` or `null` needs a change of 3.2 first.

[`report-format.md`](../../report-format.md) states each rule in full.

## Reason

- The owner decided each point (relayed from the freemocap session on 2026-12-09, then put to the
  owner in this repository).
- A value that only the build wrote does not show that the running code equals the commit. A file
  can change after the build or the install.
- A minor step reaches the aim. A narrower meaning of `false` would change the meaning of a field,
  and [section 8](../../report-format.md#8-versioning-of-the-format) makes that a major change. A
  reader of major version 1 would refuse each report of the new version.
- A sibling is code that runs in the app. A changed sibling makes the app result as weak as a
  changed app.
- `tree_rule` as a sha256 identifies the exact rule, also the part that the repository adds. The
  version of the shared part alone does not.

## Consequences

- The relay does not check `tree_modified`, `commit` or the codes of `evidence.reasons`. It needs no
  change and no deploy.
- Each package must write the new fields and the schema id 1.11.0. A frozen or installed build needs
  a check at run time (`record` or `manifest`) to give valid evidence.
- The kit must change its `no-rule` case and add a case for a generated version file. Each
  repository lists its own generated version file, for example `_version.py`, in the `[repo]
  ignored_in_code` of its tree-rule file.

## Alternatives rejected

- A narrower meaning of `false`, as format 2.0.0. It is a major change for the same effect.
- `true` for each package with no valid tree-rule file, as the `no-rule` case of the kit gives
  today. A commit that never had a rule file is not a proof of a change.
- `**/_version.py` in the shared `ignored_in_code` of the kit. An ignored `.py` file in a code root
  can shadow real code, and the check must find that. Each repository names only the file that its
  build writes.
- The relay checks the new fields. It does not check `commit` or `tree_modified` either. The
  reviewer checks validity ([`review.md` 4](../../review.md#4-check-validity)).

## Open work

[open-work.md](../open-work.md)
