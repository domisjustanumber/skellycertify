# J96E — One form for the list of check names, no name that is only a placeholder, and the pair check `<label>:pair`

**Status:** absorbed into [`report-format.md` 3.6](../../report-format.md#36-example-skellytracker),
[5.7](../../report-format.md#57-the-list-of-check-names-of-a-package),
[8](../../report-format.md#8-versioning-of-the-format), [9](../../report-format.md#9-packages),
[`review.md` 4](../../review.md#4-check-validity),
[7.1](../../review.md#71-skellytracker-an-execution-provider), 2026-12-09 (direct commit to
`main`). Accepted 2026-12-09 (owner).

## Decision

This entry supersedes [ADR-9K1Q](9K1Q-one-list-of-check-names-for-each-package.md). The rules of
9K1Q that stay are in
[`report-format.md` 5.7](../../report-format.md#57-the-list-of-check-names-of-a-package). These
rules change or are new:

1. The list of check names of a package is one YAML file. Its top-level key `checks` holds a list of
   entries. Each entry has `name` and `level`. An entry of an experimental check also has
   `device_classes`. A package can add more keys.
2. The key `certify_spec` of the `kit.toml` of the repository names the file. The kit tool
   `check_other_systems.py` can then match a `script-purpose: certify-check <name>` exactly.
3. A placeholder is a lower-case word in `<` and `>`. It matches one or more characters of the
   alphabet of a check name ([3.4](../../report-format.md#34-check)), `:` included.
4. A name must not be one placeholder alone.
5. The pair check of skellytracker is `<label>:pair`, from the skellytracker release that writes
   1.11.0. A report of 1.10.0 or earlier names it `<label>`. The reviewer reads the name that
   belongs to the schema id of the report.

The schema id of these rules is 1.11.0, with
[ADR-BDJ3](BDJ3-format-1-11-0-modified-code-standard.md). They change no field, no allowed value and
no check of the relay.

## Reason

- The owner decided each point (relayed from the freemocap session on 2026-12-09, then put to the
  owner in this repository).
- A tool of the kit must read the list of each repository in one way. In skellycam the names are
  code spans in prose. A tool cannot read them exactly.
- skellytracker already has a YAML list of this form (`skellytracker/core/eps/certify_checks.yaml`).
- A name that is only a placeholder matches each name, so the match tells nothing. A fixed part
  always limits it.
- `<check>:exit` of skellytracker needs a placeholder that matches `:`.
- The reviewed rows of skellytracker hold `ep`, `os`, `gpu` and the result, not the check name. So
  the rename changes no row.

## Consequences

- skellycam and freemocap move their list to a YAML file of this form.
- skellytracker renames its pair check and its `gate` names that use it.
- Each repository adds `certify_spec` to its `kit.toml`.

## Alternatives rejected

- A `placeholders:` map with a pattern for each placeholder, so that a placeholder can be the whole
  name. The owner chose the simpler rule and the rename.
- A list of the allowed first parts of a name for each repository in `kit.toml`. It is a second copy
  of the names, and it drifts.
- No fixed form, as 9K1Q decided. A tool cannot read each list exactly.

## Open work

[open-work.md](../open-work.md)
