# elpasaporte

_El pasaporte_ is Spanish for "the passport": one password store that travels with you to every device.

elpasaporte is a family of open-source tools around one [gopass](https://www.gopass.pw/) password store. The store is a private Git repository of entries encrypted with OpenPGP, in the format of [`pass`](https://www.passwordstore.org/) and gopass. Every tool here reads and writes that same store, with the same `.gpg-id` rules and the same commit messages as gopass on the desktop, so a change made on any device reads the same in `git log`.

## Repositories

| Repository | What it is |
| --- | --- |
| [passwords-droid](https://github.com/elpasaporte/passwords-droid) | The Android client: sync over SSH, OpenPGP, autofill, and passkeys through Credential Manager. |
| [puente](https://github.com/elpasaporte/puente) | The browser extension, a fork of gopassbridge with passkeys and a glass design. |
| [compartir](https://github.com/elpasaporte/compartir) | Share links: a static page that opens a secret encrypted with age for one reader. |
| [formato](https://github.com/elpasaporte/formato) | The written format of the store: entries, `.gpg-id`, passkeys, and commit messages. |
| [pasaporte-mac](https://github.com/elpasaporte/pasaporte-mac) | The macOS app. |
| [pasaporte-linux](https://github.com/elpasaporte/pasaporte-linux) | The Linux app. |
| [reloj](https://github.com/elpasaporte/reloj) | One-time codes on the watch. |
| [revisor](https://github.com/elpasaporte/revisor) | A health check of the store: weak, reused, and old passwords. |
| [respaldo](https://github.com/elpasaporte/respaldo) | Encrypted backups of the store. |
| [homebrew-tap](https://github.com/elpasaporte/homebrew-tap) | The Homebrew tap that installs the desktop tools. |
| [elpasaporte.github.io](https://github.com/elpasaporte/elpasaporte.github.io) | The website. |

## How they fit together

```text
                    private Git repository (the gopass store)
                                     |
       +-----------------+-----------+-----------+-----------------+
       |                 |                       |                 |
  passwords-droid   pasaporte-mac         pasaporte-linux        puente
     (phone)          (macOS)                (Linux)            (browser)
       |
     reloj (watch)

  formato   describes the store that every client reads and writes
  revisor   reads the store and reports on its health
  respaldo  copies the store, still encrypted, to a second place
  compartir opens a single secret that a client shared as a link
```

The store stays the one source of truth. No tool keeps a second copy of a secret in plain text, and no tool needs a server of its own: Git carries every change, and OpenPGP keeps every entry readable only by the keys in its `.gpg-id`.

## Contributing

Read [CONTRIBUTING.md](https://github.com/elpasaporte/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/elpasaporte/.github/blob/main/CODE_OF_CONDUCT.md). Report a security problem as [SECURITY.md](https://github.com/elpasaporte/.github/blob/main/SECURITY.md) says, never in a public issue.
