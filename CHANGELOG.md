# Node ansi logger and stringify changelog

[![npm version](https://img.shields.io/npm/v/node-ansi-logger.svg)](https://www.npmjs.com/package/node-ansi-logger)
[![npm downloads](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/Luligu/b21088ab9c9f2b119b42c33f0fef218d/raw/npm-node-ansi-logger.json)](https://www.npmjs.com/package/node-ansi-logger)
![Node.js CI](https://github.com/Luligu/node-ansi-logger/actions/workflows/build.yml/badge.svg)
![CodeQL](https://github.com/Luligu/node-ansi-logger/actions/workflows/codeql.yml/badge.svg)
[![codecov](https://codecov.io/gh/Luligu/node-ansi-logger/branch/main/graph/badge.svg)](https://codecov.io/gh/Luligu/node-ansi-logger)
[![tested with Vitest](https://img.shields.io/badge/tested_with-Vitest-6E9F18.svg?logo=vitest&logoColor=white)](https://vitest.dev)
[![styled with Oxc](https://img.shields.io/badge/styled_with-Oxc-9BE4E0.svg?logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/formatter.html)
[![linted with Oxc](https://img.shields.io/badge/linted_with-Oxc-9BE4E0.svg?logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/linter.html)
[![TypeScript Native](https://img.shields.io/badge/TypeScript_Native-3178C6?logo=typescript&logoColor=white)](https://github.com/microsoft/typescript-go)
[![ESM](https://img.shields.io/badge/ESM-Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

---

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

If you like this project and find it useful, please consider giving it a star on [GitHub](https://github.com/Luligu/node-ansi-logger) and sponsoring it.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="120"></a>

---

## [3.3.4] - Dev branch

### Changed

- [package]: Bump `@types/node` to v.26.6.12.
- [package]: Bump `oxfmt` to v.0.84.0.
- [package]: Bump `oxlint` to v.1.99.0.
- [agents]: Update `.agents/README.md` to v.1.0.8.
- [config]: Update `.github/agents/matterbridge-no-delegate.agent.md` to v.1.0.1.
- [config]: Update `.github/agents/matterbridge-orchestrator.agent.md` to v.1.0.2.
- [vscode]: Update `.vscode/settings.json` to v.1.0.23.
- [agents]: Update `AGENTS.md` to v.1.0.15.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.2.
- [scripts]: Update `scripts/downloads.mjs` to v.2.3.0.
- [workflows]: Add `.github/workflows/badges.yml`.
- [scripts]: Update `scripts/badges.mjs` to v.1.0.2.
- [package]: Bump `oxlint-tsgolint` to v.7.1.2000.
- [package]: Bump `typescript` to v.7.1.2.
- [agents]: Update `.agents/rules/testing.instructions.md`, `.claude/rules/testing/testing.instructions.md` and `.github/instructions/testing/testing.instructions.md` to v.1.0.9.
- [agents]: Update `.claude/settings.json` to v.1.0.13.
- [codex]: Update `.codex/config.toml` to v.1.0.10.
- [agents]: Remove `.github/copilot-instructions.md`.
- [vscode]: Update `.vscode/extensions.json` to v.1.0.6.
- [agents]: Remove `CLAUDE.md`.
- [agents]: Remove `GEMINI.md`.
- [styleguide]: Update `STYLEGUIDE.md` to v.1.2.0.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.3.3] - 2026-11-28

### Added

- [logger]: Add the `yy` (2-digit year) and `SSS` (milliseconds) tokens to the custom timestamp format (e.g. `yy-MM-dd HH:mm:ss.SSS`).

### Changed

- [package]: Bump `@types/node` to v.26.6.11.
- [package]: Bump `@vitest/coverage-v8` to v.5.1.2.
- [package]: Bump `oxfmt` to v.0.80.0.
- [package]: Bump `oxlint` to v.1.95.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2009.
- [package]: Bump `vitest` to v.5.1.2.
- [config]: Update `.oxlintrc.json` to v.1.2.1.
- [agents]: Update `AGENTS.md` to v.1.0.12.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.0.
- [scripts]: Update `scripts/downloads.mjs` and `scripts/prepublish-clean.mjs` to v.2.2.1.
- [config]: Add `.github/agents/matterbridge-no-delegate.agent.md`.
- [config]: Add `.github/agents/matterbridge-orchestrator.agent.md`.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.3.2] - 2026-11-13

### Added

- [logger]: Add `AnsiLogger.isLogLevel()` and `AnsiLogger.isTimestampFormat()` static type guard helpers.
- [logger]: Add an opt-in global circular message cache with configurable capacity, snapshots, callback replay, clearing and static setter/getter.
- [devcontainer]: Add [`Dev Container`](.devcontainer/README.md) v.2.2.0 with dual Node and Bun runtime support.
- [agents]: Add a [`shared setup`](.agents/README.md) for all agents: OpenAI Codex, Claude Code, GitHub Copilot and Google Gemini / Antigravity.
- [agents]: Add [`commit message instructions`](.github/commit-message-instructions.md) v.1.0.0 for the VS Code Copilot "Generate Commit Message" button (Conventional Commits).

### Changed

- [logger]: BREAKING: Remove the deprecated `logDebug` constructor option. Use `logLevel` instead.
- [vscode]: Update `.vscode/settings.json` to v.1.0.21.
- [config]: Update Oxlint and Oxfmt configurations to v.1.1.0 and Antigravity settings to v.1.0.5.
- [config]: Update `vitest.config.ts` to v.2.0.9.
- [styleguide]: Update `STYLEGUIDE.md` to v.1.1.1.
- [scripts]: Update scripts to v.2.0.0.
- [package]: Upgrade package.
- [package]: Bump `oxfmt` to v.0.78.0.
- [package]: Bump `oxlint` to v.1.93.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2007.
- [package]: Bump `vitest` to v.5.1.0.
- [package]: Bump `@vitest/coverage-v8` to v.5.1.0.
- [package]: Bump `@types/node` to v.26.6.6.
- [codex]: Update `.codex/config.toml` to v.1.0.8.
- [agents]: Update `.github/commit-message-instructions.md` to v.1.0.1.
- [vscode]: Update `.vscode/tasks.json`.
- [agents]: Update `AGENTS.md` to v.1.0.12.
- [config]: Update `CODE_OF_CONDUCT.md` to v.1.0.0.
- [config]: Update `CONTRIBUTING.md` to v.1.0.1.
- [scripts]: Update `scripts/downloads.mjs`.
- [scripts]: Update `scripts/git-sync-dev.mjs`.
- [config]: Update `src/logger.ts`.
- [config]: Update `vitest/cache.test.ts`.
- [config]: Update `vitest/logger.branchcoverage.test.ts`.
- [config]: Update `vitest/logger.test.ts`.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.0.
- [config]: Add `TOOLCHAIN.md` v.1.0.1.
- [agents]: Update `.agents/README.md` to v.1.0.6.
- [agents]: Update `.agents/rules/testing.instructions.md`, `.claude/rules/testing/testing.instructions.md` and `.github/instructions/testing/testing.instructions.md` to v.1.0.8.
- [agents]: Update `.agents/skills/verify-agent-context/SKILL.md`, `.claude/skills/verify-agent-context/SKILL.md` and `.github/skills/verify-agent-context/SKILL.md` to v.1.0.6.
- [agents]: Update `.antigravity/settings.json` to v.1.0.6.
- [agents]: Update `.claude/settings.json` to v.1.0.12.
- [codex]: Update `.codex/rules/default.rules` to v.1.0.8.
- [workflows]: Update `.github/workflows/build.yml` to v.2.0.6.
- [workflows]: Update `.github/workflows/codecov.yml` to v.2.0.5.
- [workflows]: Update `.github/workflows/codeql.yml` to v.2.0.0.
- [workflows]: Update `.github/workflows/publish.yml` to v.2.0.5.
- [config]: Update `.gitignore` to v.1.0.5.
- [config]: Update `.oxfmtrc.json` to v.1.2.0.
- [config]: Update `.oxlintrc.json` to v.1.2.0.
- [vscode]: Update `.vscode/extensions.json` to v.1.0.6.

### Fixed

- [logger]: Honor the NO_COLOR standard: any non-empty value (not only `1`) disables colors in the logger, ansi helpers and stringify.
- [logger]: `logFileSize` now returns `0` instead of `undefined` right after a log file path is set.
- [logger]: Correct typos in the timer stop message and the file-size limit message.
- [logger]: Correct the `setGlobalCallback` and `logTimeStampColor` JSDoc.
- [ansi]: Move the unsafe type assertion suppression to match the current lint diagnostic.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.3.1] - 2026-08-29

### Added

- [devcontainer]: Add Dev Container (Bun and Node) v.2.0.0.

### Changed

- [package]: Apply uniform style.
- [package]: Update dependencies.
- [package]: Upgrade package.
- [package]: Bump `oxfmt` to v.0.65.0.
- [package]: Bump `oxlint` to v.1.80.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2001.
- [package]: Bump `@types/node` to v.26.4.0.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.3.0] - 2026-06-20

### Added

- [ansi]: Add `ansi.ts` — a chainable ANSI tagged template styling API (`AnsiTag` type).
- [ansi]: Add named style exports: `bold`, `dim`, `italic`, `underline`, `inverse`, `strikethrough`.
- [ansi]: Add foreground color exports: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `gray`.
- [ansi]: Add background color exports: `bgBlack`, `bgRed`, `bgGreen`, `bgYellow`, `bgBlue`, `bgMagenta`, `bgCyan`, `bgWhite`.
- [ansi]: Add log-level color exports: `success` (sky cyan), `debug`, `info`, `notice`, `warn`, `error`, `fatal`.
- [ansi]: Add dynamic color methods: `rgb(r, g, b)`, `hex(color)`, `bgRgb(r, g, b)`, `bgHex(color)`.
- [ansi]: Styles are fully chainable (e.g. `bold.red\`text\``, `bgBlue.green.bold\`text\``).
- [ansi]: Nested style restoration — outer styles are automatically re-applied after inner style resets.

### Changed

- [package]: Update dependencies.
- [package]: Bump package to `automator` v.3.1.12 and the [new toolchain](README.md#repository-setup).
- [package]: Bump `typescript` to v.6.0.3.
- [package]: Bump `.devcontainer/devcontainer.json` config to v.1.0.4.
- [package]: Bump `.vscode/settings.json` config to v.1.0.3.
- [package]: Bump `.vscode/extensions.json` config to v.1.0.4.
- [package]: Bump `.vscode/tasks.json` config to v.1.0.3.
- [workflows]: Bump `build.yml` workflow to v.2.0.5.
- [workflows]: Bump `codecov.yml` workflow to v.2.0.5.
- [workflows]: Bump `publish.yml` workflow to v.2.0.5.
- [workflows]: Bump `codeql.yml` workflow to v.2.0.0.
- [package]: Refactor `scripts`.
- [package]: Add package script `typecheck`.
- [package]: Add Node.js 26 to package `engines` field.
- [workflows]: Add Node.js 26 to `build.yml` Node matrix and remove Node.js 20.
- [devcontainer]: Add `Claude Code VS Code extension` to Dev Container.
- [devcontainer]: Add `Codex VS Code extension` to Dev Container.
- [devcontainer]: Add `Jest / Vitest Runner VS Code extension` to Dev Container.
- [devcontainer]: Add `Vitest VS Code extension` to Dev Container.
- [agent]: Add `.github\copilot-instructions.md` for Copilot.
- [agent]: Add `CLAUDE.md` for Claude.
- [codex]: Add `AGENTS.md` for Codex.
- [codex]: Add `.codex\config.toml` configuration for Codex.
- [codex]: Add `.codex\rules\default.rules` rules (sandbox) for Codex.
- [agent]: Add agent custom instructions (`testing`) for Copilot and Claude.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.2.1] - 2026-04-10

### Changed

- [package]: Update dependencies.
- [package]: Update actions versions in workflows.
- [package]: Bump package to `automator` v.3.1.5.
- [package]: Bump `typescript` to v.6.0.2.
- [package]: Bump `typescript-eslint` to v.8.58.1.
- [package]: Bump `eslint` to v.10.2.0.
- [package]: Bump `prettier` to v.3.8.2.
- [package]: Add `type checking` script for Jest tests.
- [package]: Add `CODE_OF_CONDUCT.md`.
- [package]: Add `@eslint/json`.
- [package]: Add `@eslint/markdown`.
- [package]: Add `CONTRIBUTING.md`.
- [package]: Add `STYLEGUIDE.md`.
- [package]: Replace `eslint-plugin-import` with `eslint-plugin-simple-import-sort`.
- [devcontainer]: Update `Dev Container` configuration.
- [devcontainer]: Add `postStartCommand` to the Dev Container configuration.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [3.2.0] - 2026-02-06

### Added

- [AnsiLoggerParams]: Added logNameColor, logTimeStampColor and maxFileSize.
- [stringify]: Added jsonStringify().
- [constructor]: Added support for environment variable NO_COLOR=1 (https://no-color.org) to set logWithColors.
- [constructor]: Added support for environment variable NODE_ANSI_LOGGER_TIMESTAMP_FORMAT to set logTimestampFormat.
- [constructor]: Added support for environment variable NODE_ANSI_LOGGER_TIMESTAMP_CUSTOM_FORMAT to set logCustomTimestampFormat.
- [constructor]: Added static create(params: AnsiLoggerParams).

### Changed

- [package]: Updated dependencies.
- [package]: Bump to Automator v. 3.0.5.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>
