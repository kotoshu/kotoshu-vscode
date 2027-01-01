# Open VSX listing metadata

Prepared for the first publish; the listing is not live. Publish steps and the
required owner credential (`OPEN_VSX_TOKEN`) are in
[../PREPUBLISH.md](../PREPUBLISH.md).

## Identity

| Field | Value |
|---|---|
| Namespace | `kotoshu` (must be claimed once with `npx ovsx create-namespace kotoshu -p <token>`) |
| Name | `kotoshu-vscode` |
| Extension ID | `kotoshu.kotoshu-vscode` |
| Display name | Kotoshu Spell Checker |
| Version | 0.1.0 |
| Planned listing URL | <https://open-vsx.org/extension/kotoshu/kotoshu-vscode> (not live) |
| Pricing | Free, open source |
| License | BSD-2-Clause |

## Description (short)

Semantic spell checking for prose files via the kotoshu-lsp language server.

## Description (long)

Kotoshu spell checking for VS Code-compatible editors (VSCodium and other
Open VSX-based editors) — a client extension that runs the
[kotoshu-lsp](https://github.com/kotoshu/kotoshu-lsp) language server and shows
its diagnostics, quick fixes, and hover suggestions while you edit. Kotoshu is
a semantic spell checker with Hunspell-style dictionaries; the engine and the
language server run locally and speak LSP over stdio.

Features:

- Diagnostics for Markdown, AsciiDoc and plaintext files, with quick fixes and
  hover suggestions from the language server.
- Add-to-personal-dictionary command (delegates to the server when it supports
  the command, with a local fallback to `~/.config/kotoshu/personal.dic`).
- Restart Language Server command and an output channel for server logs.
- Settings: `kotoshu-lsp.serverPath`, `kotoshu-lsp.trace`, `kotoshu-lsp.logFile`
  and the experimental `kotoshu.checkCode`.

Requirements:

- The `kotoshu-lsp` server on `PATH` (`gem install kotoshu-lsp`, Ruby 3.1+;
  use 0.1.1 or later — the first 0.1.0 gem published to RubyGems was empty), or
  set `kotoshu-lsp.serverPath`.
- A dictionary for the language; the server downloads it into
  `~/.cache/kotoshu/` on first use, or pre-warm with `kotoshu setup en`.

## Categories and tags

- Categories: `Linters`, `Other`
- Keywords: `spell`, `spellcheck`, `spell checker`, `spelling`, `proofreading`,
  `hunspell`, `lsp`, `language server`, `markdown`, `asciidoc`
- Gallery banner: color `#0b0d0a`, theme `dark`

## Compatibility

- VS Code `^1.85.0` (`engines.vscode` in `package.json`)
- Activation events: `onLanguage:plaintext`, `onLanguage:markdown`,
  `onLanguage:asciidoc`, `onCommand:kotoshu.restartServer`,
  `onCommand:kotoshu.addToPersonalDictionary`

## Links and support

- Repository: <https://github.com/kotoshu/kotoshu-vscode>
- Issues: <https://github.com/kotoshu/kotoshu-vscode/issues>
- Homepage: <https://github.com/kotoshu/kotoshu-vscode#readme>
- Changelog: `CHANGELOG.md` (0.1.0)

## Also VS Code Marketplace?

The same `.vsix` is prepared for the Visual Studio Marketplace
(`marketplace-listing.md`); Open VSX is the registry used by VSCodium and other
Open VSX-based editors.

## Privacy and permissions

- The extension is a language-server client: it starts the locally installed
  `kotoshu-lsp` process and communicates over stdio. It has no telemetry and
  collects no data.
- It does not bundle the Ruby runtime or the language server.

## Artefact

`artifacts/kotoshu-vscode-0.1.0.vsix` — 123,778 bytes, SHA-256
`65cf049d31f6508d2b02ad931f7a94aaf126360c9e6ad86a95b55d5f8b45a876` (see
`store/README.md`).

## Owner-gated blockers

- Open VSX account, Eclipse Publisher Agreement acceptance and the `kotoshu`
  namespace claim.
- `OPEN_VSX_TOKEN` repository secret (profile → Settings → Access Tokens).
- Icon (`media/icon.png`, 128×128) and demo GIF: optional, owner-supplied.
