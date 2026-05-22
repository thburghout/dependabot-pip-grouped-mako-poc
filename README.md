# Dependabot pip-updater: grouped security-update name-matching bug

Minimal reproduction of a Dependabot bug where the **grouped**
security-update code path for the `pip` ecosystem silently drops
vulnerable dependencies whose security-advisory `dependency-name` casing
differs from the PEP 503-normalized name in the project's lockfile.

Concrete instance used here: **GHSA-2h4p-vjrc-8xpq / CVE-2026-44307** —
Mako path traversal, affects `Mako <= 1.3.11`, patched in `1.3.12`. The
advisory record in GHSA carries `package.name = "Mako"` (capital M).
Poetry's `poetry show` output (which Dependabot's pip updater uses to
build its dependency snapshot) emits `mako` (lowercase) per PEP 503.

## What this repo contains

- `pyproject.toml` — pins `mako==1.3.11` as a direct dependency.
- `poetry.lock` — Poetry-generated lockfile with `name = "mako"` and
  `version = "1.3.11"`.
- `.github/dependabot.yml` — enables the `pip` ecosystem with daily
  scheduling and a `groups: applies-to: security-updates` block whose
  pattern matches every dependency. `open-pull-requests-limit: 0`
  disables regular version-update PRs but does **not** affect security
  updates.

## Expected behavior

Dependabot's pip ecosystem should open a security PR bumping `mako` from
`1.3.11` to `1.3.12` (the first patched version per the advisory),
grouped under the configured group name.

## Actual behavior

A Dependabot alert is created for the vulnerable `mako` entry, but **no
security PR is opened**. The Dependabot job log shows the group being
skipped because Dependabot believes no dependencies match it — even
though `mako` is in the manifest and the lockfile, and an advisory
explicitly targets it:

```text
Job definition: { ...
  "dependencies":["Mako","Mako"],
  "allowed-updates":[{"dependency-type":"direct","update-type":"all"}],
  "dependency-groups":[{"name":"pip-grouped-security",
                        "rules":{"patterns":["*"]},
                        "applies-to":"security-updates"}],
  "security-advisories":[
    {"dependency-name":"Mako","affected-versions":["<= 1.3.11"]},
    ...
  ],
  ...
}

WARN  Please check your configuration as there are groups where no
      dependencies match:
- pip-grouped-security

This can happen if:
- the group's 'pattern' rules are misspelled
- your configuration's 'allow' rules do not permit any of the dependencies
  that match the group
- the dependencies that match the group rules have been removed from your
  project

Starting grouped update job for thburghout/...
Found 1 group(s).
WARN  Skipping update group for 'pip-grouped-security' as it does not
      match any allowed dependencies.
Marking group 'pip-grouped-security' as handled.
Adding dependencies as handled: ().
Found no dependencies to update after filtering allowed updates in /
```

The group pattern is `"*"` (matches anything) and the only direct
dependency in the project is `mako`, so the "no dependencies match" claim
is incorrect.

## Why this is a name-casing bug

The job-definition `dependencies` list and the `security-advisories`
entries use `"Mako"` (the casing from the GHSA record). The dependency
snapshot built from `poetry show --only main` lists `mako` (lowercase,
PEP 503). When the grouped update path filters its candidate set against
the group rules and `allowed-updates`, the lookup between the
advisory-side name and the snapshot-side name is case-sensitive, so the
`mako` snapshot entry is never recognized as the dependency targeted by
the `Mako` advisory. The group ends up empty and gets marked handled.

The bug is specific to the grouped code path: an otherwise identical
project without a `groups:` block goes down Dependabot's singular
security-update path, which normalizes the names and bumps the
dependency without issue.

## Impact

Any security advisory whose upstream-declared package name differs in
casing from the PEP 503-normalized form (`Mako`, `Jinja2`, `Pillow`,
`PyYAML`, `SQLAlchemy`, `Werkzeug`, …) will be silently ignored for any
repo whose `dependabot.yml` groups security updates. Affected projects
will see open Dependabot alerts without corresponding PRs.

## Reproduction

1. Fork or recreate this repo on a GitHub account with Dependabot alerts
   enabled.
2. Confirm an alert is created for `mako 1.3.11` referencing
   GHSA-2h4p-vjrc-8xpq.
3. Wait for the next Dependabot security run, or retry it from the
   Dependabot Insights page.
4. Observe: alert remains open, no PR is opened. Inspect the job log
   under *Insights → Dependency graph → Dependabot* and confirm the
   `Starting grouped update job` / `Skipping update group ...` /
   `Adding dependencies as handled: ().` sequence.

## Workaround

Until upstream fixes the matcher, the simplest project-side workaround
is to bump the vulnerable dependency directly (`poetry add mako@^1.3.12`
or pin `mako >= 1.3.12` and rerun `poetry lock`). With the lockfile no
longer holding a vulnerable version, the advisory stops applying and the
matcher's case bug stops mattering for that specific advisory.
