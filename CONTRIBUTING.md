# Contributing to elpasaporte

Thank you for helping. These rules apply to every repository in the organisation; a repository's own `README.md` and `CLAUDE.md` add the rules for its language and its build.

## Before you start

- Open an issue before a large change, so we can agree on the shape first.
- Security problems go through private vulnerability reporting, as [SECURITY.md](SECURITY.md) says, never through a public issue.
- Read the [code of conduct](CODE_OF_CONDUCT.md).

## The store comes first

Every tool reads and writes the same gopass store, and the desktop's gopass is the reference.

- An entry that a tool reads and writes again keeps its exact shape.
- Never encrypt for fewer recipients than `.gpg-id` names.
- Commit messages in the store use gopass's own wording, so the history reads the same from every device.
- The format is written down in [formato](https://github.com/elpasaporte/formato). A change to the format starts there.

## Keep secrets out

Every repository here is public. Never commit a key, a password, a token, a store entry, a real `.gpg-id`, an email address, or a log from a real store. Tests make their own throwaway keys and stores in temporary folders.

## Make the change

1. Fork the repository and make a branch.
2. Keep the change small and about one thing.
3. Add or change tests for what you change.
4. Run `just ci`. It runs the same checks as the CI workflow, and it must pass.
5. Update the `README.md` and the `CLAUDE.md` when the change makes them stale.

## Commits and pull requests

- Commit subjects follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, and so on.
- In Markdown, write one paragraph per line; do not wrap lines by hand.
- Fill in the pull request template, and link the issue it closes.

## License

By contributing, you agree that your work is released under the MIT License of the repository.
