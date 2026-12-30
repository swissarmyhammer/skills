# Edits and diagnostics

Each document goes to the `graphql` tool, as the `code-analyzing` skill tells.

## Check the diagnostics after an edit

The errors and the warnings of each file that your change can affect:

```graphql
{ code { blastRadius(scope: "working") { files { path file { diagnostics { line column severity message symbol { qualifiedName } } } } } } }
```

## Rename a symbol, or apply a quick fix

The endpoint writes no file. Apply the edits with the file tools:

```graphql
{ code { position(path: "Sources/App/Greeter.swift", line: 7) { symbol { qualifiedName } renameEdits(newName: "makeGreeting") { path startLine startColumn endLine endColumn newText } codeActions { title kind isPreferred edits { path startLine newText } } } } }
```
