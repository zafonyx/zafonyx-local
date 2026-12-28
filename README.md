# Zafonyx Local — Public Security Documentation

[Zafonyx Local](https://www.zafonyx.com) is a local vault for security data on Windows, macOS,
iOS/iPadOS, and Android. Logins, passkeys, SSH keys, API keys, and key pairs stay on your devices.
Share them across devices, export a sealed backup, and import it back. There is no cloud vault and
no cloud sync. This repository is its public security documentation: what the product protects,
how it is designed to protect it, and what it does not claim.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | Releases 2.0 through 2.4.1 (shipped) and 2.5.0 (planned) |
| **Audience** | Security reviewers, procurement teams, integrators, users |
| **Licence** | [CC BY-ND 4.0](LICENSE) |
| **Canonical locale** | English (`docs/en/`) — authoritative for meaning |

---

## Languages

| Locale | Documentation | Security policy |
|--------|---------------|-----------------|
| English (`en`) | [docs/en/README.md](docs/en/README.md) | [docs/en/SECURITY.md](docs/en/SECURITY.md) |
| العربية (`ar`) | [docs/ar/README.md](docs/ar/README.md) | [docs/ar/SECURITY.md](docs/ar/SECURITY.md) |
| Deutsch (`de`) | [docs/de/README.md](docs/de/README.md) | [docs/de/SECURITY.md](docs/de/SECURITY.md) |
| Español (`es`) | [docs/es/README.md](docs/es/README.md) | [docs/es/SECURITY.md](docs/es/SECURITY.md) |
| Français (`fr`) | [docs/fr/README.md](docs/fr/README.md) | [docs/fr/SECURITY.md](docs/fr/SECURITY.md) |
| Italiano (`it`) | [docs/it/README.md](docs/it/README.md) | [docs/it/SECURITY.md](docs/it/SECURITY.md) |
| 日本語 (`ja`) | [docs/ja/README.md](docs/ja/README.md) | [docs/ja/SECURITY.md](docs/ja/SECURITY.md) |
| 한국어 (`ko`) | [docs/ko/README.md](docs/ko/README.md) | [docs/ko/SECURITY.md](docs/ko/SECURITY.md) |
| Nederlands (`nl`) | [docs/nl/README.md](docs/nl/README.md) | [docs/nl/SECURITY.md](docs/nl/SECURITY.md) |
| Português (`pt`) | [docs/pt/README.md](docs/pt/README.md) | [docs/pt/SECURITY.md](docs/pt/SECURITY.md) |
| 简体中文 (`zh`) | [docs/zh/README.md](docs/zh/README.md) | [docs/zh/SECURITY.md](docs/zh/SECURITY.md) |
| 繁體中文（香港） (`zh_Hant_HK`) | [docs/zh_Hant_HK/README.md](docs/zh_Hant_HK/README.md) | [docs/zh_Hant_HK/SECURITY.md](docs/zh_Hant_HK/SECURITY.md) |
| 繁體中文（台灣） (`zh_Hant_TW`) | [docs/zh_Hant_TW/README.md](docs/zh_Hant_TW/README.md) | [docs/zh_Hant_TW/SECURITY.md](docs/zh_Hant_TW/SECURITY.md) |

Folder names match the product Flutter locales.

---

## Evaluate this product in 30 minutes

Read the English set in this order (other locales mirror the same paths under `docs/{locale}/`):

| Time | Read | The question it answers |
|------|------|-------------------------|
| 5 min | [English front page](docs/en/README.md) | What is it, and what is it honestly not? |
| 10 min | [Cryptography](docs/en/cryptography.md) | Which primitives, which keys, where they rest, what is unproven |
| 5 min | [Threat model](docs/en/threat-model.md) | Who we defend against, and who we explicitly do not |
| 5 min | [Data protection](docs/en/data-protection.md) | What can leave the device (very little) and under whose control |
| 5 min | [Assurance](docs/en/assurance.md) and [open questions](docs/en/open-questions.md) | What is verified, what is merely designed, what is unproven |

Then use the [enterprise FAQ](docs/en/enterprise-faq.md) for procurement-shaped answers, and
[docs/en/SECURITY.md](docs/en/SECURITY.md) (or the [root security switchboard](SECURITY.md)) if you
are reporting a vulnerability.

The disclosure model and milestones index live in
[documentation-set.md](docs/en/documentation-set.md).

---

## Repository layout

```
README.md                 this switchboard
SECURITY.md               security-policy switchboard
LICENSE                   CC BY-ND 4.0
Makefile                  documentation check entry point
docs/en/                  canonical English document set
docs/{locale}/            translated mirrors (same relative paths)
docs/pro-product/         internal RD specs and plans (not the public set)
tools/docs_check.py       disclosure and consistency gate
tools/hooks/              commit-msg hook
.github/workflows/        runs the gate on every push and pull request
```

Locally: `make check` and `make self-test`. Enable the commit-msg hook once per clone:

```bash
git config core.hooksPath tools/hooks
```

## Reporting a vulnerability

Do not open a public issue. See [SECURITY.md](SECURITY.md) for locale links to the full policy.
Never send real vault contents, passwords, seeds, or private keys.

## Licence

These documents are licensed under [CC BY-ND 4.0](LICENSE): you may redistribute them
unmodified, with attribution. The product itself is proprietary.
