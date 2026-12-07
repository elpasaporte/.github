# CLAUDE.md

This is the community health repository of the `elpasaporte` organisation; GitHub applies its files to every repository that has none of its own.

- `profile/README.md` lists every repository of the organisation, one line each. When a repository is added, renamed, or removed, update the table and the diagram.
- Security reports go through GitHub private vulnerability reporting only. Never add an email address or another contact anywhere.
- `CODE_OF_CONDUCT.md` links to the Contributor Covenant 2.1; do not paste its full text.
- The workflows in `.github/workflows/` other than `ci.yaml` are `workflow_call` only, and other repositories call them by path at `@main`: renaming one or an input breaks them.
- Markdown prose is one paragraph per line (MD013 is off in `.markdownlint-cli2.yaml`).
- Run `just ci` before a commit; CI runs the same two linters.
- The repository is public: no key, token, store entry, real `.gpg-id`, email address, or log from a real store.
