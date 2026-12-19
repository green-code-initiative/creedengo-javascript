# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Avoid a false positive for Vue images with a bound `:src` attribute

## [3.2.0] - 2026-11-20

### Added

- [#84](https://github.com/green-code-initiative/creedengo-javascript/pull/84) Add rule GCI535 "No imported number format library"
- [#115](https://github.com/green-code-initiative/creedengo-javascript/pull/115) Add Vue SFC template support to JSX‑based rules

### Changed

- [120](https://github.com/green-code-initiative/creedengo-javascript/pull/120) Show support of SonarQube up to 26.11
- [#112](https://github.com/green-code-initiative/creedengo-javascript/pull/112) Clarify rule GCI9 "no-import-all-from-library"
- [#113](https://github.com/green-code-initiative/creedengo-javascript/pull/113) Extend rule GCI530 "no-torch" to detect HTML5 Web API usage

## [3.1.0] - 2026-05-10

### Added

- [#106](https://github.com/green-code-initiative/creedengo-javascript/pull/106) Add ESLint v10 compatibility
- [#107](https://github.com/green-code-initiative/creedengo-javascript/pull/107) Show support of SonarQube 26.4

### Changed

- [#107](https://github.com/green-code-initiative/creedengo-javascript/pull/107) Move to creedengo-rules-specifications v3

### Fixed

- [#101](https://github.com/green-code-initiative/creedengo-javascript/pull/101) Fix spread style attributes in GCI26 and GCI29 rules
- [#103](https://github.com/green-code-initiative/creedengo-javascript/pull/103) Fix false positives caused by import checks in GCI505, GCI522 and GCI523 rules

## [3.0.0] - 2026-02-03

### Added

- [#99](https://github.com/green-code-initiative/creedengo-javascript/pull/99) Add SonarQube Community 25.12+ and SonarQube 2025.6+ support

### Removed

- [#99](https://github.com/green-code-initiative/creedengo-javascript/pull/99) Remove ESLint v7/v8 support
- [#99](https://github.com/green-code-initiative/creedengo-javascript/pull/99) Remove ESLint flat-specific configuration
- [#99](https://github.com/green-code-initiative/creedengo-javascript/pull/99) Remove SonarQube Community &lt; 25.12, SonarQube &lt; 2025.6 support
- [#99](https://github.com/green-code-initiative/creedengo-javascript/pull/99) Remove Node.js &lt; 22 support

## [2.2.0] - 2026-01-15

### Added

- [#51](https://github.com/green-code-initiative/creedengo-javascript/pull/51) Add ESLint v9 and flat config support
- [#95](https://github.com/green-code-initiative/creedengo-javascript/pull/95) Add support for SonarQube up to 25.8

### Changed

- [#79](https://github.com/green-code-initiative/creedengo-javascript/pull/79) Integrate the test project alongside the plugin

## [2.1.0] - 2025-03-31

### Added

- [#40](https://github.com/green-code-initiative/creedengo-javascript/pull/40) Add rule `@creedengo/avoid-autoplay` (GCI36)
- [#45](https://github.com/green-code-initiative/creedengo-javascript/pull/45) Add rule `@creedengo/avoid-keep-awake` (GCI505)
- [#46](https://github.com/green-code-initiative/creedengo-javascript/pull/46) Add rule `@creedengo/prefer-lighter-formats-for-image-files` (GCI31)
- [#68](https://github.com/green-code-initiative/creedengo-javascript/pull/68) Add support for SonarQube up to 25.3

### Fixed

- [#69](https://github.com/green-code-initiative/creedengo-javascript/pull/69) Only support string literals (GCI11)
- [#70](https://github.com/green-code-initiative/creedengo-javascript/pull/70) Only support SQL queries within standard methods (GCI24)
- [#71](https://github.com/green-code-initiative/creedengo-javascript/pull/71) Avoid triggering an exception (GCI12)
- [#73](https://github.com/green-code-initiative/creedengo-javascript/pull/73) Avoid false-positive with nested objects (GCI12)

## [2.0.0] - 2025-01-22

### Added

- [#39](https://github.com/green-code-initiative/creedengo-javascript/issues/39) Add rule `@creedengo/avoid-brightness-override` (GCI522)
- [#41](https://github.com/green-code-initiative/creedengo-javascript/pull/41) Add rule `@creedengo/no-torch` (GCI530)
- [#58](https://github.com/green-code-initiative/creedengo-javascript/pull/58) Add support for SonarQube up to 25.1

### Changed

- [#56](https://github.com/green-code-initiative/creedengo-javascript/issues/56) **BREAKING:** Rename plugin to creedengo-javascript
- [#44](https://github.com/green-code-initiative/creedengo-javascript/pull/44) Implement the rule GCI523 for React Native
- [#52](https://github.com/green-code-initiative/creedengo-javascript/pull/52) Remove trailing dots in Sonar rules descriptions
- [#62](https://github.com/green-code-initiative/creedengo-javascript/pull/62) Fix style attribute checks in GCI26 and GCI29
- Update Docker Compose configuration file to V2

### Deleted

- [#44](https://github.com/green-code-initiative/creedengo-javascript/pull/44) Merge the rule EC8 with GCI523

## [1.5.0] - 2024-03-13

### Added

- Add support for SonarQube up to 10.4
- [#30](https://github.com/green-code-initiative/ecoCode-javascript/issues/30) EC24: define the WHERE clause as a limiting keyword
- [#32](https://github.com/green-code-initiative/ecoCode-javascript/pull/32) Add support for SonarQube 10.4 "DownloadOnlyWhenRequired" feature
- [ecoCode#185](https://github.com/green-code-initiative/ecoCode/issues/185) Add build number to manifest

### Changed

- [#30](https://github.com/green-code-initiative/ecoCode-javascript/issues/30) Improve documentation and clean code taxonomy of all rules

### Fixed

- [#30](https://github.com/green-code-initiative/ecoCode-javascript/issues/30) Fix typo in EC12 rule

## [1.4.0] - 2023-10-30

### Added

- [#14](https://github.com/green-code-initiative/ecoCode-javascript/pull/14) Create SonarQube plugin
- [#21](https://github.com/green-code-initiative/ecoCode-javascript/pull/21) Add rule `@ecocode/avoid-css-animations` (EC29)
- [#18](https://github.com/green-code-initiative/ecoCode-javascript/pull/18) Add rule `@ecocode/limit-db-query-results` (EC24)
- [#19](https://github.com/green-code-initiative/ecoCode-javascript/pull/19) Add rule `@ecocode/no-empty-image-src-attribute` (EC25)
- [#20](https://github.com/green-code-initiative/ecoCode-javascript/pull/20) Add rule `@ecocode/prefer-shorthand-css-notations` (EC26)
- [#22](https://github.com/green-code-initiative/ecoCode-javascript/pull/22) Add rule `@ecocode/provide-print-css` (EC30)
- [#25](https://github.com/green-code-initiative/ecoCode-javascript/pull/25) Add license headers
- [ecoCode#207](https://github.com/green-code-initiative/ecoCode/issues/207) Add release tag analyzis on SonarCloud

### Changed

- [#12](https://github.com/green-code-initiative/ecoCode-javascript/issues/12) Pack ESLint plugin into SonarQube plugin
- [#16](https://github.com/green-code-initiative/ecoCode-javascript/pull/16) Use centralized rules specifications
- Update release process through GitHub Actions
- Backport all existing rules into SonarQube plugin

## [0.2.0] - 2023-05-29

### Added

- Add support for TypeScript rules with **typescript-eslint**
- Add rule `@ecocode/avoid-high-accuracy-geolocation`
- Add rule `@ecocode/no-import-all-from-library`
- Add rule `@ecocode/no-multiple-style-changes`
- Add rule `@ecocode/prefer-collections-with-pagination`

## [0.1.0] - 2023-03-24

### Added

- First alpha version of the ESLint plugin 🚀
- Add rule `@ecocode/no-multiple-access-dom-element`
- Create tooling script to generate SonarQube rules
- Setup mocha and nyc for tests and coverage
- Setup basic coding style tools
- Write complete contributing guide

[unreleased]: https://github.com/green-code-initiative/creedengo-javascript/compare/3.2.0...HEAD
[3.2.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/3.1.0...3.2.0
[3.1.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/3.0.0...3.1.0
[3.0.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/2.2.0...3.0.0
[2.2.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/green-code-initiative/creedengo-javascript/compare/1.5.0...2.0.0
[1.5.0]: https://github.com/green-code-initiative/ecoCode-javascript/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/green-code-initiative/ecoCode-javascript/compare/eslint-plugin/0.2.0...1.4.0
[0.2.0]: https://github.com/green-code-initiative/ecoCode-linter/compare/eslint-plugin/0.1.0...eslint-plugin/0.2.0
[0.1.0]: https://github.com/green-code-initiative/ecoCode-linter/compare/6d305511db82bf8faa4833528641535e605dbacf...eslint-plugin/0.1.0
