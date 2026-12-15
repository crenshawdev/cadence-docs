# Required CI jobs

Under an accepted testing policy, every required test runs in GitHub Actions without someone preparing data, starting a service or certifying the result. Automatically provisioned services are fine; their setup and cleanup belong in the job.

`testing.required_jobs` names the jobs Cadence checks. When one is missing, accepting the policy adds an item to the top of an agile backlog to build it, because the dependencies, fixtures and services are specific to the project. Existing workflows are extended rather than overwritten.

## Check the product as it will be used

Where packaging is relevant, a required job builds the artifact, installs it in its supported installation state, launches it and exercises its entry point without undeclared development dependencies.

A fresh runner by itself doesn't establish that the package works. A service's clean-start check is also a separate concern: it starts the service from clean state with its provisioned dependencies.

## When a test can't run locally

The plan names the required job that runs it. The executor writes the test and doesn't run it, and the job runs it once the commit is on GitHub.

## What counts as a pass

Cadence reads GitHub check runs for a specific commit. Every configured required job must succeed. Matrix runs match the configured job name followed by ` (`; all matching runs must succeed.

A completed check with a skipped, cancelled or other non-success conclusion doesn't pass. A missing run, unavailable GitHub CLI or failed API request leaves the result pending.

The wait is bounded to at most nine minutes per call. By then the request is open. A timeout leaves it open and unmerged, and `/cadence:cad-land` again goes on waiting.

On GitHub, the policy's landing path checks the required jobs at the branch head before merging. A green result for an earlier commit doesn't satisfy that requirement. Policy mismatches or reported weakening stop the unattended landing path too.

## Other forges

Cadence enforces this policy through GitHub Actions. On GitLab, Forgejo or Gitea it can't read the results, so an unattended land opens the request and leaves the merge to you. A required pending check doesn't become optional because that integration is unavailable; it remains required until settled by an automated check or explicitly made optional by you.
