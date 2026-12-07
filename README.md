# elpasaporte/.github

_El pasaporte_ is Spanish for "the passport": one gopass password store that travels with you to every device.

This is the community health repository of the [elpasaporte](https://github.com/elpasaporte) organisation. GitHub uses its files for every repository in the organisation that has no file of its own.

## What is here

- [`profile/README.md`](profile/README.md) is the organisation's front page: what elpasaporte is, and every repository in it.
- [`SECURITY.md`](SECURITY.md) says how to report a vulnerability: through GitHub's private vulnerability reporting, never in a public issue.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) apply to every repository.
- [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) has the bug and feature issue forms, and [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) is the pull request template.
- [`.github/workflows/`](.github/workflows/) has reusable workflows that other repositories call.

## Reusable workflows

Call them from a job in another repository's workflow:

```yaml
jobs:
  markdownlint:
    uses: elpasaporte/.github/.github/workflows/markdownlint.yaml@main
  actionlint:
    uses: elpasaporte/.github/.github/workflows/actionlint.yaml@main
```

`markdownlint.yaml` runs [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) on `**/*.md`; the `globs` input changes the files, and a `.markdownlint-cli2.yaml` in the calling repository changes the rules. `actionlint.yaml` runs [actionlint](https://github.com/rhysd/actionlint) on the workflows; the `version` input picks the release.

## Checks

```bash
just ci
```

It runs markdownlint-cli2 through `pnpm dlx` and actionlint (the installed one, else through `go run`), the same checks as the CI workflow.

## License

[MIT](LICENSE)
