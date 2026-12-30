# The index and the language servers

Each document goes to the `graphql` tool, as the `code-analyzing` skill tells.

## Check the index and the language servers

```graphql
{ code { status { filesWalked filesParsed filesEmbedded filesLspIndexed filesLspUnavailable isEmbeddingEnabled isDrained } lspStatus { command languages state error attempts } projects { items { language path languageServer { command state } } } } }
```

## The index fills in the background

The index starts when the session starts, and a large repository takes some
minutes. `status` gives the progress. Do not wait for it:

- `file`, `symbol`, `search` and `grep` answer from the files that the index
  already holds. An empty result early in a session can mean "not indexed
  yet". Try again later, or use the file tools for that one search.
- The edges that a language server answers (`definition`, `hover`,
  `references`, `workspaceSymbols`, the `callers` of a `Position`) work
  immediately.
- An empty `callers` of a `Symbol` or an empty `blastRadius` for code that
  clearly has callers usually means that the language server layer is not
  complete yet. Use the `callers` of a `Position` at the symbol, which asks the
  server now. Look at `lspStatus` only to see whether the server runs.

## Language servers

- **Only tree-sitter results for a language that must have a server:** read
  `lspStatus`. The host installs an absent server when it can, and that
  takes some minutes. Do not install a server yourself. Continue with the
  tree-sitter results.
- **A server answers only the methods that it has.** An empty edge means that
  the server does not have the method, or that the code holds no match.
  Python's `pylsp` has no call hierarchy, thus `callers`, `blastRadius` and
  the `callers` of a `Position` answer from references. It has no
  `workspaceSymbols` (use the `search symbols` operation) and no
  `implementations` (use `references`).
- **`clangd` gives no symbols:** it needs a `compile_commands.json` file.
  Without it, use the tree-sitter results for C and C++ files.
- **The servers run, but the call graph is empty:** build the language server
  layer again, and let the index fill again:

  ```graphql
  mutation { code { rebuildIndex(input: { layer: LSP }) { filesLspIndexed isDrained } } }
  ```
