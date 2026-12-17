# El Pasaporte

![El Pasaporte logo: a passport with a key on its cover](https://raw.githubusercontent.com/elpasaporte/.github/main/brand/logo.svg)

_El pasaporte_ is Spanish for "the passport": one password store that travels with you to every device.

elpasaporte is a family of open-source tools around one [gopass](https://www.gopass.pw/) password store. The store is a private Git repository of entries encrypted with OpenPGP, in the format of [`pass`](https://www.passwordstore.org/) and gopass. Every tool here reads and writes that same store, with the same `.gpg-id` rules and the same commit messages as gopass on the desktop, so a change made on any device reads the same in `git log`.

## Install

- **Browser:** puente for [Firefox](https://addons.mozilla.org/firefox/addon/puente-gopass/), [Chrome](https://chromewebstore.google.com/detail/puente/dcfljialplggfhjgbpjgkmdidipijddc) and [Edge](https://microsoftedge.microsoft.com/addons/detail/puente/odokaiomapelokcpchbfmhhjmkgddlej), with its host from Homebrew: `brew install elpasaporte/tap/puente-host`.
- **Android and Wear OS:** Pasaporte and reloj from the [F-Droid repository](https://elpasaporte.github.io/tienda/repo/), or the APK from the [releases](https://github.com/elpasaporte/pasaporte-android/releases/latest).
- **Claude Code:** `claude plugin marketplace add elpasaporte/habilidad`, then `claude plugin install pasaporte@habilidad`.

The [website](https://elpasaporte.github.io/install.html) has every step.

## Repositories

| Repository | What it is |
| --- | --- |
| [pasaporte-android](https://github.com/elpasaporte/pasaporte-android) | The Android client: sync over SSH, OpenPGP, autofill, and passkeys through Credential Manager. |
| [puente](https://github.com/elpasaporte/puente) | The browser extension, a fork of gopassbridge with passkeys and a glass design. |
| [pilar](https://github.com/elpasaporte/pilar) | puente's native-messaging host: gopass-jsonapi with the folder icons of the store. |
| [compartir](https://github.com/elpasaporte/compartir) | Share links: a static page that opens a secret encrypted with age for one reader. |
| [formato](https://github.com/elpasaporte/formato) | The gopass passkey test vectors, made by gopass's own code, that pasaporte-android and puente test against. |
| [pasaporte-mac](https://github.com/elpasaporte/pasaporte-mac) | The macOS AutoFill provider: passwords and passkeys from gopass in Safari and every Mac app. |
| [pasaporte-linux](https://github.com/elpasaporte/pasaporte-linux) | The Linux app (GTK 4): search the store, copy passwords and TOTP codes, see passkeys. |
| [reloj](https://github.com/elpasaporte/reloj) | TOTP codes on a Wear OS watch, sent from pasaporte-android. |
| [revisor](https://github.com/elpasaporte/revisor) | An audit of the whole store: weak, reused, leaked and old passwords, and entries without TOTP. |
| [respaldo](https://github.com/elpasaporte/respaldo) | A printed recovery kit for the GPG key: paperkey text, QR codes and a restore procedure. |
| [pasaporte-ios](https://github.com/elpasaporte/pasaporte-ios) | The iPhone app with AutoFill, on the same Swift core as pasaporte-mac. |
| [tienda](https://github.com/elpasaporte/tienda) | The F-Droid repository, so the phone and the watch update themselves. |
| [vigia](https://github.com/elpasaporte/vigia) | A GitHub Action that checks a store repository on each push: recipients, no plaintext. |
| [herencia](https://github.com/elpasaporte/herencia) | Emergency access: the recovery kit split into K-of-N Shamir shares for trusted people. |
| [llavero](https://github.com/elpasaporte/llavero) | Secrets and SSH keys bound to one Mac's Secure Enclave, opened with Touch ID. |
| [mudanza](https://github.com/elpasaporte/mudanza) | Import from Bitwarden, 1Password, Apple, Google and FIDO CXF, passkeys included. |
| [homebrew-tap](https://github.com/elpasaporte/homebrew-tap) | The Homebrew tap for the desktop tools and the extension's native-messaging setup. |
| [habilidad](https://github.com/elpasaporte/habilidad) | A Claude Code skill for gopass: passwords and EFF diceware passphrases, recipients, sync and folder icons. |
| [demo-store](https://github.com/elpasaporte/demo-store) | A store of fake entries for the screenshots and for the app stores' reviewers. |
| [elpasaporte.github.io](https://github.com/elpasaporte/elpasaporte.github.io) | The website, with install steps and the privacy policy. |

## How they fit together

```text
                    private Git repository (the gopass store)
                                     |
       +-----------------+-----------+-----------+-----------------+
       |                 |                       |                 |
  pasaporte-android   pasaporte-mac         pasaporte-linux        puente
     (phone)          (macOS)                (Linux)            (browser)
       |                                                            |
     reloj (watch)                                             pilar (host)

  formato   describes the store that every client reads and writes
  revisor   reads the store and reports on its health
  respaldo  prints a recovery kit for the key that opens the store
  compartir opens a single secret that a client shared as a link
  llavero   keeps what must stay on one Mac in its Secure Enclave
  habilidad teaches Claude Code to work on the store
```

The store stays the one source of truth. No tool keeps a second copy of a secret in plain text, and no tool needs a server of its own: Git carries every change, and OpenPGP keeps every entry readable only by the keys in its `.gpg-id`.

## Contributing

Read [CONTRIBUTING.md](https://github.com/elpasaporte/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/elpasaporte/.github/blob/main/CODE_OF_CONDUCT.md). Report a security problem as [SECURITY.md](https://github.com/elpasaporte/.github/blob/main/SECURITY.md) says, never in a public issue.
