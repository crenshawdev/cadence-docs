# Existing projects and migration

Updating Cadence doesn't silently accept a testing policy for every repository. A project on the agile path is asked the next time `/cadence:cad-agile` runs, and `/cadence:cad-next` waits for the answer. Anywhere else, nothing changes until you accept one.

To adopt the policy in a project already using Cadence:

```text
/cadence:cad-config --testing
```

Cadence reads the current settings, coverage configuration and workflows, then presents the recommendation alongside what it would change. For an existing codebase that hasn't used Cadence, `/cadence:cad-agile` offers the same policy during setup.

## Keep useful tests and existing gates

Migration doesn't require rewriting the suite. Existing tests count wherever they adequately establish the required behavior. The work is to identify real gaps, agree on the measurement scope and connect the required checks to CI.

Higher existing thresholds are preserved. Unknown coverage needs measurement; it isn't evidence that the project meets or misses the threshold.

Accepting the settings doesn't install a working CI job. On an agile project an item to build the missing one goes to the top of the backlog. Elsewhere, that work is yours to plan.

## The four retired switches

Cadence 3.11.1 retires `test_attack`, `test_evidence`, `check_inspection` and `independent_rerun` from the `workflow` settings, along with the evidence, inspection and re-run steps they turned on. Nothing reads them any more, with or without a policy.

A config that still holds one gets a warning on every read, and setting one is refused. The warning names the two commands that remove it, and Cadence doesn't remove a retired setting from your config for you. Other settings in the same file keep working.

## Existing human-verification criteria

An old `human-verify` label doesn't make required behavior optional. Under the policy, that criterion needs an automated check.

Only your explicit decision makes a required criterion optional. Visual observations can remain useful, but they don't certify required behavior or hold up completion as optional observations.

These settings govern projects Cadence manages. They don't lower Cadence's own development coverage gates, which remain 95% lines and 88% branches in this release.
