# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.2] - 2026-12-07

### Changed

- Updated project metadata and contribution links for the independent PyCharm theme.
- Excluded development assets and source icons from the extension package.

### Removed

- Removed unused legacy themes, screenshots, and Java-specific grammar injections.

## [1.0.1] - 2026-12-07

### Changed

- Removed fixed bracket-pair foreground colors from the theme, allowing VS Code
  to use its own bracket colorization.
- Recommended disabling `editor.bracketPairColorization.enabled` for a closer
  PyCharm-like appearance.

## [1.0.0] - 2026-12-07

This is the first independent release of the PyCharm Islands Theme derivative.
It is based on IntelliJ IDEA Islands Theme v2.0.2 (`c3c9c4d`). The original
copyright and project attribution are preserved in `LICENSE.md` and `README.md`.
For earlier changes, see the
[upstream changelog](https://github.com/kern0x1b/vscode-intellij-theme/blob/v2.0.2/CHANGELOG.md).

### Added

- Initial PyCharm Islands Dark theme for Visual Studio Code.
- Python-focused semantic highlighting and TextMate token colors.
- English and Simplified Chinese documentation.
- Original floating code-window icon in SVG, PNG, and multi-size ICO formats.
- Extension packaging script using pnpm and `@vscode/vsce`.
