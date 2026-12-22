# ScriptPreflight Gate

A GitHub Action that runs a static preflight on the scripts and configs changed in a pull request
(PowerShell, Bash, Python, SQL, Bicep, cmd, YAML, JavaScript; JSON by opt-in) and posts the result as a
check named **ScriptPreflight Gate**, a summary comment and inline comments.

Static analysis only: scripts are read, never run. The Action does not check out your repo. It reads
the changed files through the GitHub API and sends them to `https://api.scriptpreflight.com/pipeline`.

## Setup

1. On the Pipelines page at <https://scriptpreflight.com>, create a pipeline key (it starts with `spk_`).
2. In the repo, add it as the secret `SCRIPTPREFLIGHT_KEY` (Settings, Secrets and variables, Actions).
3. Add the workflow below as `.github/workflows/scriptpreflight.yml`.
4. In branch protection, mark the **ScriptPreflight Gate** check as a required status check. Require that
   check, not the workflow job (`preflight`): the job finishes green even when the gate fails, so that an
   accepted block is not left behind a red job. The gate result is the check, and the step output `gate`.

```yaml
on:
  pull_request:
  issue_comment:
    types: [created]
permissions:
  contents: read
  pull-requests: write
  checks: write
jobs:
  preflight:
    runs-on: ubuntu-latest
    steps:
      - uses: scriptpreflight/gate@v1
        with:
          api-key: ${{ secrets.SCRIPTPREFLIGHT_KEY }}
```

No checkout step is needed or used.

The `issue_comment` trigger needs no job-level `if:`. The Action itself ignores comments that are not on a
pull request, comments written by bots and comments that are not a `/preflight accept` command, and it
ends without calling ScriptPreflight. Every comment on an issue or pull request still starts a short job;
to skip even that, you can add this optional condition to the job. It uses `contains`, not `startsWith`,
because GitHub expressions cannot trim and the Action also accepts the command after leading spaces or
blank lines; the Action still checks every comment that gets through.

```yaml
    if: github.event_name != 'issue_comment' || (github.event.issue.pull_request && contains(github.event.comment.body, '/preflight accept'))
```

Keep the default `github-token`. The Action finds its own summary and inline comments by their author,
the GitHub Actions bot that the workflow token posts as. With a personal access token in `github-token`
the comments are posted as that user, the Action does not recognise them as its own, and each run adds
a new summary comment instead of editing the existing one.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `api-key` | (required) | Pipeline key. Masked in the log. |
| `fail-when-unreachable` | `false` | Fail the check when ScriptPreflight cannot check the pull request. |
| `github-token` | `${{ github.token }}` | Token for the GitHub API. |

Outputs: `gate` (the check conclusion) and `sarif-file` (a SARIF 2.1.0 file in the runner temp
directory, which you can upload as an artifact or to code scanning in a later step).

## What the check does

- Critical or High findings fail the check. Medium findings and Partial coverage pass with a warning.
- When ScriptPreflight cannot check the pull request (API unreachable, a 10 minute timeout, allowance
  used up, repo limit, service paused, key not accepted), the check passes with the visible warning
  "ScriptPreflight could not check this pull request" unless `fail-when-unreachable` is `true`.
- Pull requests from forks get no "ScriptPreflight Gate" result: GitHub gives them no secrets, so the step
  exits without checking anything. If the check is required, it stays pending on a fork pull request, and a
  maintainer must merge or bypass it deliberately.
- The step itself fails only when it could not write the "ScriptPreflight Gate" check run (for example the
  workflow lacks `checks: write`), because then nothing else would show the result.
- Files over 200 KB or 5,000 lines, and files beyond 50 in one run, are listed as Not checked.

## Settings

An optional `.scriptpreflight.yml` is read from the base branch, never from the pull request, so a
pull request cannot loosen its own check:

```yaml
include: ["config/**/*.json"]
exclude: ["vendor/**"]
levels:
  high: fail
  medium: warn
  partial: warn
  unavailable: warn
```

Critical always fails; only an acceptance clears it.

## Gate levels

Each level is `fail`, `warn` or `pass` (`unavailable` is `warn` or `fail`). `warn` passes the check with a
warning in the summary; `fail` blocks the merge when the check is required.

| Level | Default | Applies to |
| --- | --- | --- |
| `critical` | `fail` | Critical findings. Always `fail`; the setting cannot change it. |
| `high` | `fail` | High findings. |
| `medium` | `warn` | Medium findings. |
| `low` | `pass` | Low findings. |
| `partial` | `warn` | Checked files whose coverage is limited (Partial, Indeterminate or Failed coverage). |
| `unavailable` | `warn` | Files whose check failed or timed out, and pull requests ScriptPreflight could not check at all (API unreachable, timeout, allowance, service paused). `fail-when-unreachable: true` sets it to `fail`. |

With the default `warn`, a file that was only partly checked never gets the "No Critical or High findings"
wording; the title says "No blocking findings: ..." with the reason, and the summary lists the file.

Set `partial` or `unavailable` to `fail` to block on them. A block that ScriptPreflight recorded on a run
(a coverage-limited file, a file whose check failed) can be accepted with `/preflight accept <reason>`, like
a finding. When ScriptPreflight could not be reached at all, there is no run to accept: re-run the job.

## Accepting a block

Someone with write access comments on the pull request:

```text
/preflight accept <reason>
```

The reason is required. The Action checks the commenter's permission with the GitHub API, records
the acceptance for the findings on the latest commit, sets the check to "Accepted risk" and posts a
note with the findings, who accepted, when and why. A later commit that changes those lines or adds
a new Critical or High finding fails the check again. Accepting never changes a finding or a report.

Report links open only for signed-in members of your ScriptPreflight workspace.

## Your data

Each run sends the changed files to ScriptPreflight to be checked. ScriptPreflight's servers read scripts as
text and never run them. Revoke a pipeline key on the Pipelines page at <https://scriptpreflight.com> at any
time to stop it. Plans are shown at <https://scriptpreflight.com/pricing>.

## Licence

MIT. See [LICENSE](LICENSE).
