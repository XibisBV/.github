# .github

Organization-wide defaults for every XibisBV repository: issue forms, a pull request template and
community health files that apply to any repository without its own, workflow templates to start
CI from, shared Claude review and secret scan workflows, a Dependabot starter, and the
organization's public profile.

The defaults are read from here; nothing is copied into the repositories, so a change here applies
everywhere at once. Workflow templates are the exception: they are copied when a repository adds
one, and later changes here do not reach that copy.

## Issue forms

| Form      | Issue type | Label         |
|-----------|------------|---------------|
| Bug       | Bug        | `bug`         |
| Feature   | Feature    | `enhancement` |
| Chore     | Task       | `task`        |
| Tech debt | Task       | `tech-debt`   |
| Security  | Bug        | `security`    |
| Question  | none       | `question`    |

Every form adds the issue to the Development backlog project (`XibisBV/12`). That needs the person
opening the issue to have write access to the project, and only works for issues opened through a
form on github.com: issues created through `gh` or the API are not added, and need adding by hand.

Blank issues are switched off in `config.yml`, so the chooser offers only the forms. People with
write access to a repository still see a blank issue option, which skips the backlog as well.

The Security form asks for a severity but cannot set a label from the answer: set the matching
`severity:*` label during triage. Never paste secrets or working exploit payloads into an issue;
the edit history keeps them after they are removed.

A repository opts out by adding its own `.github/ISSUE_TEMPLATE/` folder; GitHub then ignores
these defaults for that repository entirely.

## Pull request template

`.github/pull_request_template.md` pre-fills every new pull request description with Why, How,
Testing and Links. A repository with its own pull request template uses that one instead.

## Community health files

| File                         | Covers                                                   |
|------------------------------|----------------------------------------------------------|
| `.github/CONTRIBUTING.md`    | Issue to branch to pull request, commits, tests and docs |
| `.github/SECURITY.md`        | Reporting a vulnerability through the Security form      |
| `.github/SUPPORT.md`         | Where to get help on a repository                        |
| `.github/CODE_OF_CONDUCT.md` | Contributor Covenant 2.1, reported to the README owner   |

Each applies to a repository that has no file of the same kind of its own, in its root, `docs/` or
`.github/` folder.

## Workflow templates

Offered under Actions, New workflow, in every repository of the organization.

| Template                           | Runs                                                                     |
|------------------------------------|--------------------------------------------------------------------------|
| `workflow-templates/dotnet-ci`     | `dotnet restore`, `format --verify-no-changes`, Release build, tests     |
| `workflow-templates/node-ci`       | `npm ci`, then the `format:check`, `lint`, `test:ci` and `build` scripts |
| `workflow-templates/claude-review` | The shared Claude review on every pull request                           |
| `workflow-templates/secret-scan`   | The shared gitleaks secret scan on every push and pull request           |

Adjust the copy to the repository: the .NET or Node version, a solution or project path when the
root holds more than one, or a working directory for a project in a subfolder. The Node template
expects the four npm scripts to exist.

## Claude review

`.github/workflows/claude-review.yml` is a reusable workflow holding the shared review prompt. A
repository calls it with the `claude-review` template, which is a few lines long, so a change to
the prompt here reaches every repository on its next pull request. The optional `focus` input adds
project-specific rules to the shared ones.

It needs the `CLAUDE_CODE_OAUTH_TOKEN` secret, which is set at the organization level for private
repositories; the caller passes only that secret, by name. Because this repository is public, the
prompt is public too: keep customer names and internal details out of it, and put them in the
calling repository's `focus`.

## Secret scan

`.github/workflows/secret-scan.yml` is a reusable workflow that runs gitleaks over the working tree
and over the new commits: a pull request's commits, or on a push the pushed range (from the default
branch for a new branch, and the whole history after a force push). It downloads a pinned gitleaks
release and checks it against the published checksum, so no gitleaks-action license key is needed.
It needs no build, so it suits repositories without any CI as well. To upgrade gitleaks, change
`GITLEAKS_VERSION` here.

A finding fails the run. A false positive goes in a `.gitleaksignore` in the calling repository,
by the fingerprint gitleaks prints. A real secret must be rotated: removing it from the code does
not remove it from the history.

## Dependabot

GitHub cannot apply a `dependabot.yml` from here, so `templates/dependabot.yml` is a starter to
copy to `.github/dependabot.yml` in a repository. It checks NuGet, npm and GitHub Actions weekly
and groups minor and patch updates into one pull request per ecosystem. Remove the ecosystems the
repository does not use, and point `directory` at the folder holding the solution or
`package.json` when that is not the root.

## Linting this repository

`.github/workflows/lint.yml` runs `yamllint --strict` (configured in `.yamllint.yml`) and a pinned,
checksum-verified actionlint over the workflows and workflow templates on every push and pull
request.

## Organization profile

`profile/README.md` is shown on the organization's public GitHub page.

This repository is public, as GitHub requires for default files. Keep it free of customer names
and internal details.
