# SigmaOS-craft

Crafting system — item registry, recipes (ingredient to output), inventory management with atomic state persistence

**Status:** Implemented · rust · GPL-3.0-or-later

## Component Contract

- **Provides:** `sigmaos-craft`
- **Depends on:** none declared
- **Test evidence:** `GitHub Actions CI workflow present (.github/workflows)`

## Overview

Crafting system — item registry, recipes (ingredient to output), inventory management with atomic state persistence

SigmaOS component built with Rust, following SOLID principles, modularity,
fail-fast error handling, and secure defaults.

## Structure

- `src/lib.rs` — library implementation
- `src/main.rs` — CLI entry point
- `docs/` — architecture, principles, API, testing, security docs

## Principles

SOLID, DRY, KISS, YAGNI, fail-fast, defensive programming, information hiding,
encapsulation, abstraction, layered design, race-free concurrency, deterministic
testing, reproducible builds, secure defaults, least privilege.

## License

GPL-3.0-or-later
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-craft) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **Office** repositories:

- [SigmaOS-betteroffice](https://github.com/AaryanSinghChauhan09/SigmaOS-betteroffice) — Office document model — unified text docs, spreadsheets, and slides serializing to the SigmaOS .sdoc JSON format
- [SigmaOS-genoffice](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice) — Office-document suite meta-component — docs, HTML, Markdown, PDF, sheets, slides
- [SigmaOS-iloveapi](https://github.com/AaryanSinghChauhan09/SigmaOS-iloveapi) — iLoveAPI client library
- [SigmaOS-onlyoffice](https://github.com/AaryanSinghChauhan09/SigmaOS-onlyoffice) — Integration for ONLYOFFICE editors: package management, config deployment, and CLI helpers.

## Commands

`sigmaos-craft` — Crafting system.

- `inventory/recipes/craftable/craft/give/init/path`
- State persists under `$XDG_STATE_HOME/sigmaos/` or `$XDG_CONFIG_HOME/sigmaos/`.

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-craft)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
