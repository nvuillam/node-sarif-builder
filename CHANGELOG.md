# Changelog


## [Unreleased] Beta

## [5.0.1] 2026-12-21

- Map the `jar` file extension to `Java` in `EXTENSIONS_LANGUAGES`, so artifacts with a `.jar` uri no longer get `sourceLanguage: "unknown"`
- Fix `SarifResultBuilder.initSimple`: do not default a missing `endColumn` to 1, which produced empty or inverted regions. An omitted `endColumn` now follows the SARIF default (end of `endLine`)

## [5.0.0] 2026-08-11

- **Minimal npm dependencies for better security**: shrink the dependency footprint and patch 32 known vulnerabilities (1 critical) in transitive dev dependencies
  - Remove ava, @ava/typescript, nyc, @istanbuljs/nyc-config-typescript, codecov, ts-node, fs-extra and their whole transitive dependency tree
  - Migrate test suite from ava/nyc to Node's built-in test runner and coverage
- BREAKING CHANGE: Upgrade NodeJs minimum version to Node 22
- Migrate ESLint config to flat config (`eslint.config.js`) for ESLint v10
- Upgrade dependency @eslint/js to v10
- Upgrade MegaLinter to v10
- CI: Harden GitHub Actions workflows (pin third-party actions to commit SHA, fix zizmor security findings)
- Upgrade actions/checkout to v7 and actions/setup-node to v7
- Fix CI: drop registry-url from setup-node now that it no longer stubs NODE_AUTH_TOKEN
- Upgrade NPM dependencies

## [4.1.0] 2026-04-19

- Upgrade to Typescript v6
- Upgrade NPM dependencies

## [4.0.0] 2026-02-28

- Refactors SARIF processing for improved performance
- Add more test cases
- Upgrade NPM dependencies

## [3.4.0] 2025-12-30

- Upgrade NPM dependencies
- CI: Use NPM trusted publishers for better security
- Add .npmignore to decrease package size

## [3.3.1] 2025-11-23

- Upgrade NPM dependencies

## [3.3.0] 2025-11-16

- Upgrade NodeJs minimum version to Node 20
- Upgrade NPM dependencies
- Upgrade Github Actions workflows dependencies
- Upgrade MegaLinter to v9

## [3.2.0] 2024-08-22

- Upgrade npm dependencies
- Upgrade MegaLinter to v8

## [3.1.0] 2024-16-03

- Update schema to final 2.1.0 release (but the schema definition remains the same)
  - New value:  `$schema: 'http://json.schemastore.org/sarif-2.1.0.json'`
  - Previous value: `$schema: 'http://json.schemastore.org/sarif-2.1.0-rtm.5.json'`
- Add github-dependents-info workflow

## [3.0.0] 2023-11-26

- BREAKING CHANGE: New minimal version of Node.js: v18
- Upgrade Github Actions workflows
- Upgrade MegaLinter
- Upgrade npm dependencies

## [2.0.3] 2022-10-23

- Run yarn-audit-fix to upgrade dependencies with security issues (minimist, node-fetch)
- CI: Upgrade MegaLinter to v6

## [2.0.2] 2022-01-30

- Update License to MIT

## [2.0.1] 2022-01-12

- Update JSON schema to <http://json.schemastore.org/sarif-2.1.0-rtm.5.json>

## [2.0.0] 2022-01-12

- Mandatory properties `toolDriverName` and `toolDriverVersion` for SarifRunBuilder
- Change default schema version to <https://www.schemastore.org/schemas/json/sarif-2.1.0-rtm.5.json>
- When possible, automatically populate SARIF properties:
  - `artifact.sourceLanguage`
  - `result.locations.location.physicalLocation.artifactLocation.index`
  - `result.ruleIndex`
- Fix bug when initSimple is called without region properties

## [1.0.0] 2022-01-11

- Initial version
