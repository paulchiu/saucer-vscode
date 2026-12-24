# Saucer

[![CI](https://github.com/paulchiu/saucer-vscode/actions/workflows/ci.yml/badge.svg)](https://github.com/paulchiu/saucer-vscode/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/paulchiu/saucer-vscode/graph/badge.svg?token=3PY54ZDG9N)](https://codecov.io/gh/paulchiu/saucer-vscode)
[![License](https://img.shields.io/github/license/paulchiu/saucer-vscode)](https://github.com/paulchiu/saucer-vscode/blob/main/LICENSE)

A VS Code extension for copying code references, similar to IntelliJ's Copy Reference. It copies a symbol or line as a Markdown reference with a link back to the source on GitHub, GitLab, Bitbucket or Azure DevOps, ready to paste into a chat or pull request.

It has been tested with TypeScript, but should work with other languages where VS Code's symbol detection works.

## Installation

Requires VS Code 1.106.0 or later. Open the Extensions view (Ctrl+Shift+X), search for "Saucer" and click Install.

## Usage

1. Put the cursor on a symbol, or select a few lines of code.
2. Right-click and select "Copy Reference", or press `Alt+Shift+C` (`Opt+Shift+C` on macOS).
3. If asked, choose a reference format:
   - **Symbol**: the symbol path, e.g. `Class.method`
   - **Filename (with line)**: the file name and line, e.g. `foo.ts:10`
   - **Filename (no line)**: the file name only, e.g. `foo.ts`

## Examples

A symbol, with the relative path included (the default):

```md
`src/utils/symbol.ts:getSymbol` ([GitHub](https://....))
```

The same symbol with `saucer.includeRelativePath` off:

```md
`getSymbol` ([GitHub](https://....))
```

A single line:

```md
`git.ts:42` ([GitLab](https://....))
```

A selection of several lines:

```md
`referenceRange.ts:10-20` ([Bitbucket](https://....))
```

## Source links

With `saucer.linkSource` on (the default), the reference is formatted as Markdown and gets a link to the file on the repository's remote:

- GitHub: `([GitHub](https://github.com/user/repo/blob/[branch]/src/utils/[file]#L[number]))`
- GitLab: `([GitLab](https://gitlab.com/user/repo/-/blob/[branch]/src/utils/[file]#L[number]))`
- Bitbucket: `([Bitbucket](https://bitbucket.org/user/repo/src/[branch]/src/utils/[file]#lines-[numbers]))`
- Azure DevOps: `([Azure DevOps](https://dev.azure.com/organization/project/_git/project?path=src%2Futils%2Fvscode.ts&version=GB[branch]&line=[number]&lineEnd=[number]))`

Other Git remotes fall back to a plain `[source](url)` link with limited functionality.

## Settings

- `saucer.includeRelativePath`: include the relative file path in references (default `true`), e.g. `src/foo.ts:10`. When `false`, only the file name is used, e.g. `foo.ts:10`.
- `saucer.linkSource`: add a source link when one is available (default `true`). When `false`, the reference is copied as plain text.
- `saucer.cursorReferenceType`: format used for a cursor position (default `Ask`). Options: `Ask`, `Symbol`, `Filename (with line)`, `Filename (no line)`.
- `saucer.selectionReferenceType`: format used for a selection (default `Ask`). Same options as above.
- `saucer.useGitRoot`: resolve paths from the git root, so it works when VS Code is opened on a subdirectory (default `true`).

## License

MIT
