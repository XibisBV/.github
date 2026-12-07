# .github

Default issue forms and pull request template for every XibisBV repository that has none of its
own. GitHub reads them from here when someone opens a new issue or pull request; nothing is copied
into the repositories, so a change here applies everywhere at once.

## Issue forms

| Form      | Issue type | Label         |
|-----------|------------|---------------|
| Bug       | Bug        | `bug`         |
| Feature   | Feature    | `enhancement` |
| Chore     | Task       | `task`        |
| Tech debt | Task       | `tech-debt`   |
| Question  | none       | `question`    |

Every form adds the issue to the Development backlog project (`XibisBV/12`). That needs the person
opening the issue to have write access to the project, and only works for issues opened through a
form on github.com: blank issues and issues created through `gh` or the API are not added.

A repository opts out by adding its own `.github/ISSUE_TEMPLATE/` folder; GitHub then ignores
these defaults for that repository entirely.

## Pull request template

`.github/pull_request_template.md` pre-fills every new pull request description with Why, How,
Testing and Links. A repository with its own pull request template uses that one instead.

This repository is public, as GitHub requires for default files. Keep it free of customer names
and internal details.
