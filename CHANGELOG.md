# Changelog

## [0.10.0](https://github.com/mikejhill/codapact-ynab/compare/v0.9.1...v0.10.0) (2027-01-01)


### ⚠ BREAKING CHANGES

* regenerate with Codapact 0.29.0 ([#41](https://github.com/mikejhill/codapact-ynab/issues/41))

### Features

* regenerate with Codapact 0.29.0 ([#41](https://github.com/mikejhill/codapact-ynab/issues/41)) ([2f0b40e](https://github.com/mikejhill/codapact-ynab/commit/2f0b40e75594777b308195430992c1b290e12de0))

## [0.9.1](https://github.com/mikejhill/codapact-ynab/compare/v0.9.0...v0.9.1) (2026-12-23)


### Bug Fixes

* pick keys from the right record ([#35](https://github.com/mikejhill/codapact-ynab/issues/35)) ([af6873c](https://github.com/mikejhill/codapact-ynab/commit/af6873cbcec05d27c7eae9a8cb46564082c9d222))

## [0.9.0](https://github.com/mikejhill/codapact-ynab/compare/v0.8.1...v0.9.0) (2026-12-22)


### Features

* serve the CLI as a local MCP server ([#33](https://github.com/mikejhill/codapact-ynab/issues/33)) ([daeaf83](https://github.com/mikejhill/codapact-ynab/commit/daeaf83c78b91cf0b844a9995182db907f510cdd))

## [0.8.1](https://github.com/mikejhill/codapact-ynab/compare/v0.8.0...v0.8.1) (2026-12-21)


### Bug Fixes

* build source archives in the pax format ([#31](https://github.com/mikejhill/codapact-ynab/issues/31)) ([c8bb15d](https://github.com/mikejhill/codapact-ynab/commit/c8bb15dbfac5e617b826d7b381880193f0276053))

## [0.8.0](https://github.com/mikejhill/codapact-ynab/compare/v0.7.0...v0.8.0) (2026-12-14)


### Features

* sync the YNAB contract to 1.95.0 ([#23](https://github.com/mikejhill/codapact-ynab/issues/23)) ([9469807](https://github.com/mikejhill/codapact-ynab/commit/94698072ee393170cebff0bdd26137a21e6eba15))


### Bug Fixes

* **release:** let the release App start release runs ([#25](https://github.com/mikejhill/codapact-ynab/issues/25)) ([d2fd8ac](https://github.com/mikejhill/codapact-ynab/commit/d2fd8ac415e78ae1eb3a33c553e2dc6c7ba0bd27))

## [0.7.0](https://github.com/mikejhill/codapact-ynab/compare/v0.6.0...v0.7.0) (2026-12-12)


### Features

* regenerate with codapact 0.22.3 ([#21](https://github.com/mikejhill/codapact-ynab/issues/21)) ([d0176cc](https://github.com/mikejhill/codapact-ynab/commit/d0176ccb772120a5f234bfbf261ef9219c1d84c8))

## [0.6.0](https://github.com/mikejhill/codapact-ynab/compare/v0.5.0...v0.6.0) (2026-11-28)


### Features

* doctor verifies the login; ship the agent skill (codapact 0.18.0) ([#15](https://github.com/mikejhill/codapact-ynab/issues/15)) ([4977611](https://github.com/mikejhill/codapact-ynab/commit/4977611584aad399338a64bdf23ce420c7c7a34a))

## [0.5.0](https://github.com/mikejhill/codapact-ynab/compare/v0.4.0...v0.5.0) (2026-11-28)


### Features

* regenerate with Codapact 0.17.3 ([#12](https://github.com/mikejhill/codapact-ynab/issues/12)) ([f1472b5](https://github.com/mikejhill/codapact-ynab/commit/f1472b57ca75de246bb4a9aa313f823f2693871f))

## [0.4.0](https://github.com/mikejhill/codapact-ynab/compare/v0.3.0...v0.4.0) (2026-11-20)


### Features

* generate the README with Codapact 0.11.0 ([#9](https://github.com/mikejhill/codapact-ynab/issues/9)) ([bff4a42](https://github.com/mikejhill/codapact-ynab/commit/bff4a428ebeaa161d25f17e8d7def2fc58c97b7c))

## [0.3.0](https://github.com/mikejhill/codapact-ynab/compare/v0.2.0...v0.3.0) (2026-11-15)


### ⚠ BREAKING CHANGES

* the `ynab` command is now `codapact-ynab`.

### Features

* rename the command to codapact-ynab ([#7](https://github.com/mikejhill/codapact-ynab/issues/7)) ([b9cfb58](https://github.com/mikejhill/codapact-ynab/commit/b9cfb5830f5fe72c30239936fd2424fe11378338))

## [0.2.0](https://github.com/mikejhill/codapact-ynab/compare/v0.1.0...v0.2.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* the package, import, and command are now codapact-ynab, codapact_ynab, and ynab.

### Features

* add protected live CI and UTF-8 CLI output ([#1](https://github.com/mikejhill/codapact-ynab/issues/1)) ([4c88810](https://github.com/mikejhill/codapact-ynab/commit/4c8881037ce5c219a07e0f1b9c33b9128aa06f73))
* replace ynab-api-cli with the Codapact-generated YNAB coda ([#5](https://github.com/mikejhill/codapact-ynab/issues/5)) ([142f982](https://github.com/mikejhill/codapact-ynab/commit/142f982116f6b17c457bb32e2acf27c190954677))

## 0.1.0

- Provide a standalone YNAB REST API CLI with typed generated endpoints and request validation.
- Include XDG connection configuration, diagnostics, discovery, mutation previews, and explicit execution guards.
- Bundle the supplementary `ynab-api-cli` Codex skill and isolated live-test runner.
- Verify reviewed operations, schema features, deterministic generation, and clean installation.
