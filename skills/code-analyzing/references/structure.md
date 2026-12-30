# Search by structure, and find copies

Each document goes to the `graphql` tool, as the `code-analyzing` skill tells.

A tree-sitter query:

```graphql
{ code { queryAst(language: "swift", query: "(function_declaration) @function") { items { path startLine endLine symbol { qualifiedName } } nextCursor } } }
```

The chunks of code that are near copies:

```graphql
{ code { findDuplicates(path: "Sources/App/Greeter.swift") { items { similarity a { path startLine endLine } b { path startLine endLine } } nextCursor } } }
```
