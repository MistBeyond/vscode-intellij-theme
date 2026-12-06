# Contributing

Thanks for considering a contribution — bug reports, color refinements, and
Python syntax improvements are all welcome.

## Setup

```
git clone https://github.com/MistBeyond/vscode-intellij-theme.git
cd vscode-intellij-theme
pnpm install
code .
```

Press `F5` in VS Code to launch an Extension Development Host with the theme
loaded, so you can preview color changes live.

## Making theme changes

The active theme definition is `themes/pycharm-islands-dark-theme.json`.
After editing, reload the Extension Development Host window (`Cmd+R` / `Ctrl+R`)
to see changes without restarting.

## Packaging

Run `pnpm package` to create a local VSIX for testing. Use `pnpm exec vsce ls`
to inspect the files that will be included in the package.

## Pull requests

- One theme/fix per PR, with a short description of what changed and why.
- Include a before/after screenshot for visual changes.
- Update `CHANGELOG.md` under `[Unreleased]`.

## Reporting bugs

Open a [GitHub issue](https://github.com/MistBeyond/vscode-intellij-theme/issues)
with the language/file type affected, a screenshot, and the active theme variant
(Islands Dark).
