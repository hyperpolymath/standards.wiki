# Hyperpolymath Standards

Organisation-wide standards, specifications, and governance templates for the Hyperpolymath ecosystem.

## Quick Start

See the [main README](https://github.com/hyperpolymath/standards#readme) for the full standards catalogue.

## Key Concepts

- **6A2 Format Family** -- 7 machine-readable project metadata formats in A2ML: STATE, META, ECOSYSTEM, AGENTIC, NEUROSYM, PLAYBOOK, and LANGUAGES. Every hyperpolymath repo must have these in `.machine_readable/`.
- **Monorepo architecture** -- All A2ML specification satellites (meta-a2ml, playbook-a2ml, agentic-a2ml, neurosym-a2ml, languages-a2ml, axel-protocol, lol) have been absorbed into this monorepo for easier maintenance and atomic cross-spec changes.
- **Governance framework** -- Canonical source for language policy, build system standards (Mustfile/justfile, no Makefiles), licensing framework (PMPL-1.0-or-later), CI/CD enforcement workflows, and reusable CODE_OF_CONDUCT/CONTRIBUTING/SECURITY templates.

## Satellites

| Subdirectory | Content |
|-------------|---------|
| `meta-a2ml/` | META.a2ml, STATE.a2ml, ECOSYSTEM.a2ml specs, IANA registration |
| `playbook-a2ml/` | PLAYBOOK.a2ml spec |
| `agentic-a2ml/` | AGENTIC.a2ml spec, contractiles, Nickel configs |
| `neurosym-a2ml/` | NEUROSYM.a2ml spec |
| `languages-a2ml/` | LANGUAGES.a2ml spec |
| `axel-protocol/` | AXEL protocol spec |
| `lol/` | Localisation standard (always accompanies i18n work) |

## CI infrastructure

- **Reusable workflows** -- `scorecard-reusable.yml`, `codeql-reusable.yml`, `governance-reusable.yml`, `hypatia-scan-reusable.yml`, etc. -- callable from per-repo wrappers so security/compliance gating evolves centrally. SHA-pinned per the security policy.
- **Language-maturation grades** -- ARG (Adoption Readiness Grade) + FRG (Foundations Readiness Grade) under `adoption-readiness-grades/` and `foundations-readiness-grades/`. Per-language profiles live in `<repo>/spec/{ARG,FRG}-PROFILE.adoc` and are aggregated into the [nextgen-languages dashboard](https://github.com/hyperpolymath/nextgen-languages). TRG (Trust) + CRG (Compliance) profile templates also live in `standards/`.
- **GH Actions budget rebalancing** -- ongoing rebalancing of the estate's CI minutes consumption. Canonical caller workflows ship at the conservative-cost defaults (e.g. scorecard weekly Monday 04:23 UTC, not daily). See [issue #231](https://github.com/hyperpolymath/standards/issues/231) for the scorecard fan-out and [issue #233](https://github.com/hyperpolymath/standards/issues/233) for the CodeQL policy decision.

## Related Projects

- [developer-ecosystem](https://github.com/hyperpolymath/developer-ecosystem) -- Development workflow tools
- [reposystem](https://github.com/hyperpolymath/reposystem) -- Repository system management (contractiles, scaffoldia)
- [rsr-template-repo](https://github.com/hyperpolymath/rsr-template-repo) -- Rhodium Standard Repository template
- [Hypatia](https://github.com/hyperpolymath/hypatia) -- Neurosymbolic CI/CD scanning
- [nextgen-languages](https://github.com/hyperpolymath/nextgen-languages) -- Estate language-status dashboard with ARG/FRG grade matrix

## Contributing

See [CONTRIBUTING.md](https://github.com/hyperpolymath/standards/blob/main/CONTRIBUTING.md).

## License

[PMPL-1.0-or-later](https://github.com/hyperpolymath/palimpsest-license)
