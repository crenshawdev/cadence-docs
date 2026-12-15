# Agree on a policy

The testing policy answers two questions before implementation: what needs proving, and what evidence is enough to finish?

You accept it for the project. Planning, implementation, review, debugging and verification then work from that same agreement. Required tests run unattended in GitHub Actions, including their setup, services and cleanup.

## Set it up

`/cadence:cad-agile` asks about testing last, on any run where the project has no policy yet, and `/cadence:cad-next` waits until it does. To set or change it at any time:

```text
/cadence:cad-config --testing
```

Cadence reads the existing tests, coverage settings and workflows. The recommendation names the testing scope, thresholds, production files, exclusions, coverage commands and required CI jobs. It also identifies areas that warrant deeper testing and whether the packaged product needs verification.

Accept it or adjust it. Cadence then saves the settings, writes `.github/cadence/coverage-policy.json` and says what's still missing. When CI has no coverage job, an agile project gets an item to build one at the top of its backlog. The policy file has to be committed, even if you keep planning records local.

## Choose the depth

| Scope | What it calls for |
|---|---|
| `focused` | Unit and component tests, with integration tests where the interaction itself needs proving. |
| `integrated` | The focused scope plus integration tests across the main paths. |
| `thorough` | Deeper failure and limit testing where a concrete requirement or plausible consequential defect calls for it. |

The scope is a starting point. A focused project may still need careful tests around billing or destructive operations. Those areas belong in `testing.strong_areas` or the project's identified risk surfaces, with a reason for the additional work. The [stopping rule](scope.md) applies at every depth.

Coverage recommendations start at 85% for lines and branches, preserving higher existing thresholds. Go is measured by statements instead, and stable Rust can't measure branches, so there you choose. Unsupported metrics are explained before acceptance. A percentage marked estimated or unknown is never used as a measured result.

## Keep policy changes deliberate

The planner and executor don't change thresholds, exclusions, accepted commands or required jobs to get their work through. Reopen the policy with `/cadence:cad-config --testing` when the project's requirements change.

A lower threshold, disabled metric or wider exclusion is an explicit adjustment. It should be visible as one.

Required acceptance criteria stay required. Cadence can't make one optional because it is difficult to test. Optional visual observations can be recorded separately, but they don't substitute for required automated checks.

See [required CI jobs](ci.md) for what happens when a check needs CI.
