# PyCharm Islands Theme

**English | [简体中文](README.zh-CN.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

A Python-focused dark theme for Visual Studio Code, inspired by the PyCharm
Islands color scheme. This project is adapted from
[IntelliJ IDEA Islands Theme](https://github.com/kern0x1b/vscode-intellij-theme)
and adjusts the palette and syntax highlighting for Python development.
Currently, only the Dark variant has been implemented.

## Features

- PyCharm-inspired editor and workbench colors
- Python semantic highlighting for function and method declarations, classes,
  parameters, properties, decorators, magic methods, `self`/`cls`, keywords,
  and built-in constants
- TextMate token colors as a fallback when semantic highlighting is unavailable
- A consistent dark interface designed for extended Python coding sessions

## Installation

### From source

1. Clone or download this repository.
2. Copy the project into a new `mistbeyond.vscode-pycharm-theme` directory in
   your VS Code extensions folder:
   - **Windows:** `%USERPROFILE%\.vscode\extensions`
   - **macOS:** `~/.vscode/extensions`
   - **Linux:** `~/.vscode/extensions`
3. Restart VS Code.
4. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and select
   **Preferences: Color Theme**.
5. Choose **Islands Dark**.

For local development, you can also open the repository in VS Code and press
`F5` to launch an Extension Development Host with the theme loaded.

## Recommended Python Setup

For the best Python highlighting experience, install the
[Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
and [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance).
Semantic highlighting should be enabled in `settings.json`. The following is
my recommended setup for approximating PyCharm's editor appearance on Windows
at 1080p resolution and 100% display scaling. It also disables VS Code's
rainbow bracket-pair colorization for a closer PyCharm-like appearance:

```json
{
  "editor.semanticHighlighting.enabled": true,
  "editor.bracketPairColorization.enabled": false,
  "editor.fontSize": 13,
  "editor.fontWeight": "300",
  "editor.letterSpacing": 0.15,
  "editor.lineHeight": 1.7,
  "editor.fontLigatures": true,
  "editor.fontFamily": "JetBrains Mono, Consolas, 'Courier New', monospace"
}
```

## Contributing

Bug reports, color refinements, and Python syntax improvements are welcome.
Please [open an issue](https://github.com/MistBeyond/vscode-intellij-theme/issues)
with a screenshot and a minimal Python code sample when reporting a
highlighting problem.

See [CHANGELOG.md](CHANGELOG.md) for the release history.

## Author and Acknowledgements

- **Adaptation and maintenance:** [MistBeyond](https://github.com/MistBeyond)
- **Original author:** [kern0x1b](https://github.com/kern0x1b)
- **Original project:**
  [vscode-intellij-theme](https://github.com/kern0x1b/vscode-intellij-theme)

The original project is licensed under the MIT License. Its copyright and
license notices are preserved in [LICENSE.md](LICENSE.md). This derivative
project is not affiliated with, or endorsed by, the original author.

## License

This project is open source under the [MIT License](LICENSE.md).
The original copyright notice and the copyright notice for this adaptation are
both included in the license file.

---

**Not affiliated with JetBrains or PyCharm.**
PyCharm and JetBrains are trademarks of their respective owners.
