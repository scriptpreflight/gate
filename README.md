<p align="center">
  <a href="https://scriptpreflight.com/gate">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.svg">
      <img src="assets/lockup-light.svg" alt="ScriptPreflight" width="360">
    </picture>
  </a>
</p>

<h1 align="center">ScriptPreflight Gate</h1>

<p align="center">
  <strong>A static preflight of the admin scripts and configs in every pull request, before they reach your tenant.</strong>
</p>

<p align="center">
  <a href="https://github.com/marketplace/actions/scriptpreflight-gate"><img src="https://img.shields.io/github/v/release/scriptpreflight/gate?label=Marketplace&amp;color=0F6CBD" alt="Marketplace version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/scriptpreflight/gate?color=0F6CBD" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-it-checks">What it checks</a> ·
  <a href="#example-result">Example</a> ·
  <a href="#plans-and-keys">Plans and keys</a> ·
  <a href="#your-data">Your data</a> ·
  <a href="#support">Support</a>
</p>

ScriptPreflight Gate reads the scripts and configs changed in a pull request and posts the result as a check
named **ScriptPreflight Gate**, one summary comment kept up to date and, on the Pipeline plan, an inline comment
on each changed line with a finding. Mark the check as required, and Critical or High findings hold the merge
until someone fixes them or accepts the risk with a reason.

Static analysis only: scripts are read as text through the GitHub API and never run. The Action does not check
out your repository.

## What it checks

| Language | File types |
| --- | --- |
| PowerShell | `.ps1`, `.psm1`, `.psd1` |
| Bash | `.sh`, `.bash` |
| Python | `.py` |
| SQL | `.sql` |
| Bicep | `.bicep` |
| cmd | `.cmd`, `.bat` |
| YAML | `.yml`, `.yaml` |
| JavaScript | `.js` |
| JSON | `.json`, only for paths you opt in with `include` |

- Only files added or changed in the pull request are checked. Up to 50 files per run.
- Files over 200 KB or 5,000 lines, and files beyond 50 in one run, are listed as **Not checked**, never passed
  over silently.
- Each finding shows its severity, rule, line span, coverage and a recommendation. The report in your
  ScriptPreflight workspace holds the evidence.
- Where a script is dynamic or uses something the rules do not cover, the file is marked Partial or
  Indeterminate and listed.

### How the check decides

| Result | Default |
| --- | --- |
| Critical findings | Fail. Always; only an acceptance clears it. |
| High findings | Fail |
| Medium findings | Pass with a warning |
| Low findings | Pass |
| Partial coverage | Pass with a warning |
| ScriptPreflight could not check the pull request | Pass with the warning "ScriptPreflight could not check this pull request" |

You can change these levels in `.scriptpreflight.yml` (see [Settings](#settings)).

## Quick start

1. Create a pipeline key on the Pipelines page at <https://scriptpreflight.com>. It starts with `spk_`.
2. In your repository, add it as the secret `SCRIPTPREFLIGHT_KEY` (Settings, Secrets and variables, Actions).
3. Add this workflow as `.github/workflows/scriptpreflight.yml`:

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
      - uses: scriptpreflight/gate@v0.2.3
        with:
          api-key: ${{ secrets.SCRIPTPREFLIGHT_KEY }}
```

4. In branch protection, mark the **ScriptPreflight Gate** check as a required status check.

No checkout step is needed or used.

> [!IMPORTANT]
> Require the **ScriptPreflight Gate** check, not the workflow job (`preflight`). The job finishes green even
> when the gate fails, so that an accepted block is not left behind a red job. The gate result is the check,
> and the step output `gate`.

<details>
<summary>More setup notes</summary>

**The `issue_comment` trigger.** It lets the Action see `/preflight accept` comments and needs no job-level
`if:`. The Action ignores comments that are not on a pull request, comments written by bots and comments that
are not a `/preflight accept` command, and it ends without calling ScriptPreflight. Every comment on an issue
or pull request still starts a short job. To skip even that, you can add this optional condition to the job.
It uses `contains`, not `startsWith`, because GitHub expressions cannot trim and the Action also accepts the
command after leading spaces or blank lines; the Action still checks every comment that gets through.

```yaml
    if: github.event_name != 'issue_comment' || (github.event.issue.pull_request && contains(github.event.comment.body, '/preflight accept'))
```

**Keep the default `github-token`.** The Action finds its own summary and inline comments by their author, the
GitHub Actions bot that the workflow token posts as. With a personal access token in `github-token` the
comments are posted as that user, the Action does not recognise them as its own, and each run adds a new
summary comment instead of editing the existing one.

**Pull requests from forks** get no ScriptPreflight Gate result: GitHub gives them no secrets, so the step
exits without checking anything. If the check is required, it stays pending on a fork pull request, and a
maintainer must merge or bypass it deliberately.

**When the step itself fails.** Only when it could not write the ScriptPreflight Gate check run (for example
the workflow lacks `checks: write`), because then nothing else would show the result.

</details>

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-key` | Yes | | ScriptPreflight pipeline key (spk_...). Store it as a repository secret. |
| `fail-when-unreachable` | No | `false` | Fail the check when ScriptPreflight cannot check the pull request (API unreachable, timeout, allowance, kill switch). Default is to warn and pass. |
| `github-token` | No | `${{ github.token }}` | Token for the GitHub API. The default workflow token is enough. |

The pipeline key is masked in the log.

## Outputs

| Output | Description |
| --- | --- |
| `gate` | Conclusion of the ScriptPreflight Gate check (success, failure or neutral). |
| `sarif-file` | Path of the SARIF file written to the runner temp directory. |

The SARIF file is SARIF 2.1.0. You can upload it as an artifact or to code scanning in a later step.

## Example result

<p align="center">
  <img src="assets/check-result-example.svg" alt="Example ScriptPreflight Gate summary comment: Blocking findings: 1 High. Counts table with 0 Critical, 1 High, 1 Medium and 0 Low, three checked files and one inline comment for a High finding on lines 18 to 22." width="840">
</p>

<sub>Synthetic data. The summary comment lists counts by severity, the checked files with report links and
the files not checked. On the Pipeline plan each Critical, High or Medium finding on a changed line also gets
an inline comment.</sub>

## Accepting a block

Someone with write access comments on the pull request:

```text
/preflight accept <reason>
```

The reason is required. The Action checks the commenter's permission with the GitHub API, records the
acceptance for the findings on the latest commit, sets the check to "Accepted risk" and posts a note with the
findings, who accepted, when and why. A later commit that changes those lines or adds a new Critical or High
finding fails the check again. Accepting never changes a finding or a report.

## Settings

An optional `.scriptpreflight.yml` is read from the base branch, never from the pull request, so a pull
request cannot loosen its own check:

```yaml
include: ["config/**/*.json"]
exclude: ["vendor/**"]
levels:
  high: fail
  medium: warn
  partial: warn
  unavailable: warn
```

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

Set `partial` or `unavailable` to `fail` to block on them. A block that ScriptPreflight recorded on a run (a
coverage-limited file, a file whose check failed) can be accepted with `/preflight accept <reason>`, like a
finding. When ScriptPreflight could not be reached at all, there is no run to accept: re-run the job.

## Plans and keys

| | Trial | Pipeline plan |
| --- | --- | --- |
| ScriptPreflight Gate check on the pull request | Yes | Yes |
| Counts by severity and files not checked | Yes | Yes |
| Report links for signed-in workspace members | Yes | Yes |
| Findings with rule and line span in inline comments | No | Yes |

- Pipeline keys start with `spk_` and are created on the Pipelines page at <https://scriptpreflight.com>.
  Revoke a key there at any time to stop it.
- With no Pipeline plan and no trial left, the check passes with "Pipeline checks need the Pipeline plan".
- Plans and details: <https://scriptpreflight.com/gate>.

## Your data

- Scripts are read as text through the GitHub API with the workflow token. They are never run, imported or
  test-run, on the runner or by ScriptPreflight. The Action does not check out or clone your repository.
- Each run sends to `https://api.scriptpreflight.com/pipeline`: the path, language and content of each changed
  file selected for checking, the repository id and name, the pull request number, the head and base commit
  SHAs, the Action version and your gate levels. For a `/preflight accept` comment it also sends the
  commenter's GitHub login and id and the reason.
- The `github-token` is used only for GitHub API calls and is never sent to ScriptPreflight. The pipeline key
  is masked in the log.
- The Action connects only to the GitHub API and `api.scriptpreflight.com`.
- `.scriptpreflight.yml` is read from the base branch only.
- Report links open only for signed-in members of your ScriptPreflight workspace.

## Support

- Help and questions: <https://scriptpreflight.com/contact>
- Product page: <https://scriptpreflight.com/gate>
- Bugs in the Action: open an issue in this repository. Do not paste scripts, keys or report content into an
  issue.

## Licence

MIT. See [LICENSE](LICENSE).
