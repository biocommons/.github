# biocommons .github repo

This repo contains biocommons-wide configuration and templates.

The contents of this repo are used in various ways by GitHub. Here's a summary:

- `.github/ISSUE_TEMPLATE` are used by all organization repos directly.  Changes to these templates will be available to other organizations repos. NOTE: If repos have their own `.github/ISSUE_TEMPLATE` directory, these templates will not be available (so don't do that).

- `.github/workflows/` contains two kinds of workflows:
  - `reusable-*.yml` are reusable workflows (`on: workflow_call`) that other biocommons repos call, e.g. `uses: biocommons/.github/.github/workflows/reusable-stale.yml@3`. Pin a major-version tag (`@3`), not `@main`.
  - All other files are this repo's own workflows. They have the same names and contents as the corresponding workflows in other biocommons repos (see `template-py`), so repos can be reconciled file by file.
  - GitHub requires reusable workflows to live directly in `.github/workflows/`; the `reusable-` prefix keeps them from colliding with callers of the same name. Renamed in 3.0.0; tags `1` and `2` keep the old paths.

- `docs/` contains templates for `CODE_OF_CONDUCT.md`, etc.

- `etc/` contains global configuration, such as labels. (This is a Reece-ism.)

- `profile/README.md` is our organizational README at https://github.com/biocommons/

- workflow-templates are *templates* available for manual selective incorporation into other repos.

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
    ├── labels.yml
    ├── python-package.yml
    ├── stale.properties.json
    ├── stale.svg
    └── stale.yml
    .github/
    ├── CODEOWNERS
    ├── ISSUE_TEMPLATE
    │   ├── bug-report.md
    │   ├── feature-request.md
    │   └── project-proposal.yml
    ├── labels.yml
    └── workflows
        ├── labels.yml
        ├── reusable-claude-review.yml
        ├── reusable-python-ci-cd.yml
        ├── reusable-stale.yml
        ├── reusable-stats-dispatch.yml
        ├── stale.yml
        └── stats-dispatch.yml