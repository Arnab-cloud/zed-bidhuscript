# BidhuScript for Zed

A [Zed](https://zed.dev) extension that adds language support for [**BidhuScript**](https://github.com/TheRealSoutrikDas/BidhuScript), powered
directly by its own [tree-sitter grammar](https://github.com/Arnab-cloud/tree-sitter-bidhuscript).

## Features

- Syntax highlighting for `.bidhu` files, driven by a real tree-sitter parser rather than
  regex heuristics — keywords, types, functions, methods, parameters, properties, and
  literals are all resolved from the actual syntax tree.
- Recognizes `blueprint` definitions, `forge` functions/methods, arrays, and all of
  BidhuScript's built-in types.

## Installation

### From the Zed extension registry

1. Open Zed
2. Open the command palette and run `zed: extensions`
3. Search for **BidhuScript**
4. Click **Install**

_(Once this extension has been published — see [Publishing](#publishing) below.)_

### As a dev extension (local / before publishing)

1. Clone this repository
2. In Zed, open the command palette and run `zed: extensions`
3. Click **Install Dev Extension** and select the cloned folder
4. Open any `.bidhu` file

If you make changes to this extension afterward, use the **Rebuild** button next to it in
the extensions panel to pick them up.

## How it works

- [`extension.toml`](./extension.toml) declares the `bidhuscript` grammar, pointing Zed at
  the [tree-sitter-bidhuscript](https://github.com/Arnab-cloud/tree-sitter-bidhuscript)
  repository pinned to a specific commit (`rev`). Zed clones and compiles the grammar from
  that exact commit — it is **not** auto-updated when the grammar repo changes.
- [`languages/bidhuscript/config.toml`](./languages/bidhuscript/config.toml) registers the
  language itself and associates it with the `.bidhu` file extension.
- [`languages/bidhuscript/highlights.scm`](./languages/bidhuscript/highlights.scm) defines
  the syntax highlighting rules, mirrored from the grammar repository's own
  `queries/highlights.scm`.

## Known limitations

- BidhuScript's grammar currently has no comment syntax, so there's no comment-toggle
  support (`cmd-/` / `ctrl-/`) yet. This should be added to `languages/bidhuscript/config.toml`
  once the grammar itself supports comments.

## Updating the grammar pin

Because Zed pins the grammar to an exact commit, changes pushed to
[tree-sitter-bidhuscript](https://github.com/Arnab-cloud/tree-sitter-bidhuscript) are **not**
picked up automatically. To update:

1. Get the new commit SHA from the grammar repository
2. Update `rev` under `[grammars.bidhuscript]` in `extension.toml`
3. If `queries/highlights.scm` changed upstream, copy the updates into
   `languages/bidhuscript/highlights.scm` here too
4. In Zed, run `zed: extensions` → **Rebuild** (or reinstall the dev extension)

## Related

- [BidhuScript](https://github.com/TheRealSoutrikDas/BidhuScript) — the language itself
- [tree-sitter-bidhuscript](https://github.com/Arnab-cloud/tree-sitter-bidhuscript) — the
  tree-sitter grammar this extension is built on

## License

MIT — see [LICENSE](./LICENSE).
