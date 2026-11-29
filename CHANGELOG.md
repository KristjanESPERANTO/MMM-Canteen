# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2.9.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.8.1...v2.9.0) (2026-11-29)

### Added

* **config:** add module config schema ([8e28e94](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/8e28e94954747e7af7b5431aac6407ace88de9a8))

### Chores

* move changelog config to mjs ([0b3a448](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/0b3a4488c53c4b1410d2e551e9b2f1a30365bc43))
* update devDependencies ([01398e3](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/01398e39a10bf5b61e6128cf3066a501b29eeb57))

### Code Refactoring

* apply new linter rules ([a4a7abe](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/a4a7abe58fb73b11701f23cddb9c8ef604570db6))

## [2.8.1](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.8.0...v2.8.1) (2026-09-12)

### Bug Fixes

* clear update interval on module stop ([4f52cfa](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/4f52cfa595e9450d67f8df0c4c6efd5bcf97e387))
* use locale-based date formatting for correct local day ([a175833](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/a175833f3d33e218062b8affa6ba8284f5793f82))

### Chores

* update devDependencies ([09671b4](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/09671b48434a779451ff0605813ab2a576780d2d))
* update GitHub Actions ([6328c60](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/6328c60232d201d8cd511d4a1b3c838eb242790f))
## [2.8.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.7.0...v2.8.0) (2026-03-12)


### Features

* add translations for hardcoded strings ([7cbb899](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/7cbb899e22d7a1feebea5ffafca1df3ff0fbfef0))


### Chores

* add cspell to lint-staged for spell checking ([f165036](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/f1650363d717be58d00f8f45499da68d22c8a9ca))
* add DEBUG level to logLevel ([af7ed77](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/af7ed77830a514f7fc2785e553a3e8edbc66d9b6))
* change runner from ubuntu-latest to ubuntu-slim in automated tests ([cfd43d5](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/cfd43d58859342ecb4774310ef55efcda0b93fc5))
* fix eslint config to use correct plugin extends ([1a855e3](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/1a855e32b44030b8b3afc8f7fc9338c6ee20c9a1))
* remove module prefix from log messages ([e531a10](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/e531a10bf809e29b0b889d235193aa0a90abc9f6))
* remove obsolete cspell words leftover from NJK template ([f26a2f7](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/f26a2f7eecc4317a643fb9de4cd8523a6e5e384e))
* update .prettierignore to include CHANGELOG.md ([8023aa9](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/8023aa95dd1a6db6f75b9ca851d5ad5197643a33))
* update devDependencies ([2e42b7e](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/2e42b7e9702c4b3cbfc4281ce2c8e17f9797dcab))
* update prepare script to ensure it runs without failure ([9c51002](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/9c510023bcf7739454c3122b03d10baa8e5e18c6))

## [2.7.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.6.3...v2.7.0) (2025-12-18)

### Features

- add demo configuration ([717678b](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/717678bc4eeab760f2c22d7d5b68e136c98e7300))
- add openmensa new API with fallback detection ([80a535d](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/80a535d53fcdb1dd4cc410c1d64d7f033830fc40))

### Chores

- setup commit-and-tag-version ([638922f](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/638922f3bf623262c527d0467d8d7e3b0d469592))
- update actions/checkout and actions/setup-node to v6 ([c8212aa](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/c8212aac43287a811e46f7b52754bda5dd998d44))
- update contributors format in package.json ([2091fa9](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/2091fa9e78dc0bfceca89559ea7e9d60320724e8))
- update devDependencies ([be75602](https://github.com/KristjanESPERANTO/MMM-Canteen/commit/be756029df004531f44a8470f7adf3d54e808fe1))

## [2.6.3](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.6.2...v2.6.3) - 2025-10-17

### Changed

- chore: replace `husky` with `simple-git-hooks` for pre-commit linting
- chore: update actions/setup-node to v5
- chore: update devDependencies

## [2.6.2](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.6.1...v2.6.2) - 2025-08-18

### Changed

- chore: update devDependencies
- chore: update actions/checkout to v5

## [2.6.1](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.6.0...v2.6.1) - 2025-07-03

### Changed

- chore: add missing `type` field in `package.json`
- chore: update devDependencies

## [2.6.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.5.3...v2.6.0) - 2025-06-02

### Added

- feature: add keyword filters for meals (#26)

### Changed

- chore: update devDependencies
- ci: replace `stylelint` and `markdownlint` with plugins

## [2.5.3](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.5.2...v2.5.3) - 2025-05-04 - Maintenance update

### Changed

- chore: refactor ESLint config to use `defineConfig` and cleanup rules
- chore: remove `engines` field from `package.json`. Since older Node versions reached EOL a long time ago, this no longer makes much sense.
- chore: remove unused release script
- chore: setup `husky` and `lint-staged`
- chore: update devDependencies
- chore: use `node --run` instead of `npm run` for CI and development command

## [2.5.2](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.5.1...v2.5.2) - 2025-04-21

### Changed

- chore: update devDependencies
- chore: reorder importConfigs and update stylistic rules
- docs: add npm install command to developer commands section
- refactor: replace 'self' with 'that' for consistency in context binding

## [2.5.1](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.5.0...v2.5.1) - 2025-04-06 - Maintenance update

### Changed

- chore: Update devDependencies
- refactor: update ESLint configuration to use new import plugin structure

## [2.5.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.4.0...v2.5.0) - 2025-03-12

### Changed

- Replace `Temporal` API by built-in `Date` API. With that the module doesn't need a dependency to run anymore.

## [2.4.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.3.4...v2.4.0) - 2025-03-12

### Fixed

- Fix switchTime bug (seems it appeared with the switch to dayjs).

### Changed

- Replace `dayjs` by `Temporal` API
- Display date according to the `locale` value indicated in the config.js file
- chore: Disable no-duplicate-heading rule in markdownlint
- chore: Improve logging

## [2.3.4](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.3.3...v2.3.4) - 2025-03-11

### Fixed

- Fix position in examples

### Changed

- chore: Update devDependencies
- chore: Optimize ESLint stylistic configuration
- chore: Simplify stylelint configuration

## [2.3.3](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.3.2...v2.3.3) - 2025-02-24

### Changed

- Replace `moment.js` by `day.js`
- chore: Update devDependencies
- chore: Simplify ESLint calls
- chore: Replace `eslint-plugin-import` with `eslint-plugin-import-x`
- chore: Sort `package.json` keys

### Added

- chore: Add License and Changelog sections to README
- chore: Add GitHub workflow

## [2.3.2](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.3.1...v2.3.2) - 2024-12-17 - Maintenance update

- chore: Add Code of Conduct
- chore: Add release script
- chore: Add description to CHANGELOG.md
- chore: Correct formatting of copyright notices
- chore: Update devDependencies
- chore: Add "@eslint/json" and "@eslint/markdown" for linting markdown and JSON files

## [2.3.1](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.3.0...v2.3.1) - 2024-11-04 - Maintenance update

- Add spell check
- Update dependencies
- Update license file

## [2.3.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.2.0...v2.3.0) - 2023-08-15

- Remove 'node-fetch' dependency (use build-in fetch API instead)

## [2.2.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.1.0...v2.2.0) - 2022-12-21

- Add veggie column 🌱

## [2.1.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v2.0.0...v2.1.0) - 2022-12-20

- Add support for multiple instances 🙂

## [2.0.0](https://github.com/KristjanESPERANTO/MMM-Canteen/compare/v1.1.0...v2.0.0) - 2022-12-18

First fork version 🚀

- Handle closed days: Inspired by the fork of joshua-martius: <https://github.com/joshua-martius/MMM-Canteen>
- Replace deprecated 'request' by 'node-fetch'
- Some rework like linting and formatting
- Optimize CSS
- Optimize installation process
- Fix issues
