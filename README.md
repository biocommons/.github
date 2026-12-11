# biocommons .github repo

This repo contains biocommons-wide configuration and templates.

The contents of this repo are used in various ways by GitHub. Here's a summary:

- `.github/ISSUE_TEMPLATE` are used by all organization repos directly.  Changes to these templates will be available to other organizations repos. NOTE: If repos have their own `.github/ISSUE_TEMPLATE` directory, these templates will not be available (so don't do that).

- `.github/workflows/` contains two kinds of workflows:
  - `_*.yml` are reusable workflows (`on: workflow_call`) that other biocommons repos call, e.g. `uses: biocommons/.github/.github/workflows/_stale.yml@3`. Pin a major-version tag (`@3`), not `@main`.
  - All other files are this repo's own workflows. They are copies of the callers in `workflow-templates/`, which is the source of truth for callers in all biocommons repos (including `template-py`), so repos can be reconciled file by file.
  - GitHub requires reusable workflows to live directly in `.github/workflows/`; the `_` prefix keeps them from colliding with callers of the same name and sorts them first. Renamed in 3.0.0; tags `1` and `2` keep the old paths.

- `docs/` contains templates for `CODE_OF_CONDUCT.md`, etc.

- `etc/` contains global configuration, such as labels. (This is a Reece-ism.)

- `profile/README.md` is our organizational README at https://github.com/biocommons/

- `workflow-templates/` holds the canonical caller for each workflow. Repos copy the ones that apply (they also appear under Actions → New workflow). Change callers here first, then copy them out.

---

    docs/
    ├── CODE_OF_CONDUCT.md
    ├── CONTRIBUTING.md
    ├── GOVERNANCE.md
    └── SUPPORT.md
    etc/
    └── labels.yml
    profile/
    └── README.md
    workflow-templates/
    ├── biocommons.svg
    ├── claude-review.properties.json
    ├── claude-review.yml
    ├── labels.properties.json
    ├── labels.yml
    ├── python-ci-cd.properties.json
    ├── python-ci-cd.yml
    ├── stale.properties.json
    ├── stale.yml
    ├── stats-dispatch.properties.json
    └── stats-dispatch.yml
    .github/
    ├── CODEOWNERS
    ├── ISSUE_TEMPLATE
    │   ├── bug-report.md
    │   ├── feature-request.md
    │   └── project-proposal.yml
    ├── labels.yml
    └── workflows
        ├── _claude-review.yml
        ├── _labels.yml
        ├── _python-ci-cd.yml
        ├── _stale.yml
        ├── _stats-dispatch.yml
        ├── labels.yml
        ├── stale.yml
        └── stats-dispatch.yml