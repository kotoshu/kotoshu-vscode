# Store artefacts and listings

Everything in this directory and in `artifacts/` is prepared for submission to
the Visual Studio Marketplace and Open VSX. **Nothing has been published**:
publisher accounts, tokens and the namespace claim are owner-gated and none
were used (the owner steps are in [PREPUBLISH.md](../PREPUBLISH.md)).

## Ready artefact

| Artefact | Size | SHA-256 |
|---|---|---|
| `artifacts/kotoshu-vscode-0.1.0.vsix` | 123,778 bytes | `65cf049d31f6508d2b02ad931f7a94aaf126360c9e6ad86a95b55d5f8b45a876` (also in `artifacts/SHA256SUMS`) |

The `.vsix` was built on 2027-01-02 from `main` at `4989aaa` plus this
directory's `.vscodeignore`/`.gitignore` change, with:

```bash
npm ci
npm run package     # typecheck + esbuild + check-manifest + vsce package
```

It contains 7 files (`extension.vsixmanifest`, `[Content_Types].xml`, and under
`extension/`: `package.json`, `readme.md`, `LICENSE.txt`, `changelog.md`,
`dist/extension.js`); `store/`, `artifacts/`, `src/` and the tests are excluded
by `.vscodeignore`. Rebuilding can change the zip timestamps and so the hash;
`npm run package` prints the new `.vsix` name (`kotoshu-vscode-0.1.0.vsix`)
which can be copied into `artifacts/` and re-hashed.

## Listing metadata

- `marketplace-listing.md` — Visual Studio Marketplace listing fields.
- `open-vsx-listing.md` — Open VSX listing fields.

Both are derived from `package.json` and `README.md` so the listings match what
the extension declares.

## Owner-gated blockers

### Visual Studio Marketplace

- Microsoft account owning the `kotoshu` publisher identity
  (<https://marketplace.visualstudio.com/manage>) — the publisher ID must be
  `kotoshu`, matching `"publisher"` in `package.json`.
- `VSCE_PAT` Azure DevOps personal access token (Marketplace → Manage scope,
  all accessible organizations), stored as a repository secret for the
  `Release (Marketplace)` workflow.
- `VSCE_PAT` has been retirable in favour of Entra ID publishing; the scoped
  PAT steps and the `vsce publish --azure-credential` alternative are in
  PREPUBLISH.md.

### Open VSX

- Open VSX account (GitHub sign-in), Eclipse Publisher Agreement accepted, and
  the `kotoshu` namespace claimed once with `npx ovsx create-namespace kotoshu -p <token>`.
- `OPEN_VSX_TOKEN` access token stored as a repository secret for the
  `Release (Open VSX)` workflow.

### Optional pre-publish items (owner)

- Icon: no `media/icon.png` exists (no invented artwork); listings render
  without one.
- Demo GIF: the README has a `TODO(owner)` placeholder.
- Listing URLs referenced in `README.md`
  (`marketplace.visualstudio.com/items?itemName=kotoshu.kotoshu-vscode`,
  `open-vsx.org/extension/kotoshu/kotoshu-vscode`) are the planned addresses and
  are not live until the first publish.
