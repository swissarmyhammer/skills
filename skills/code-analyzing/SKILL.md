---
name: code-analyzing
description: Use to find and search code symbols, definitions, references, usage, and impact. Also use early in a session to find the project types and how to build, test, or format them.
compatibility: Uses the `code` tool and the `graphql` tool, with the GraphQL group `code`, of a host such as FoundationModelsMultitool when the session has them, and the `files` tool when it does not.
---

# Code Analyzing

{% if tools.codeContext.enabled %}
The code of the session folder is a graph: files, symbols and positions, from
an index of tree-sitter and the language servers. You read it in two ways:

- The `code` tool has three operations: `search` (code near a free-text
  query), `search symbols`, and `detect projects`.
- Each other question is a walk of the graph: one GraphQL document in the
  `graphql` tool. The document selects the group `code`: `{ code { … } }`.

**Rule:** Before you read or grep a code file with the file tools, ask the
code graph.

| You want | Do not use | Use |
|---|---|---|
| The parts of a file | a read of the full file | `file(path:)` with `symbols` |
| The source of a function or a class | a read with an offset and a limit | `symbol(name:)` with `source` |
| The definition of a name | a grep for `def name` or `class Name` | the `search symbols` operation, then `symbol(name:)` |
| The callers of a function | a grep for the name | `symbol(name:)` with `callers` |
| All uses of a name | a grep for the name in a directory | `symbol(name:)` with `references`, or `grep(pattern:)` |
| The code that holds a text | a grep for the files with a match | `grep(pattern:glob:)` |
| The tests for a symbol | a grep in `tests/` | `grep(pattern:glob:)` with a glob of the test files |
| The effect of a change | many greps | `blastRadius(paths:symbol:)`, or `blastRadius(scope: "working")` for the changes that you made |

## The `code` tool

Call an operation directly, with its name in `op`, or in a `runCode` snippet
as `tools.code.<operation>`. Each operation gives one page: `items`, and a
`nextCursor` while more items follow. To get the next page, call again with
that `nextCursor` as `cursor`.

| What it does | Direct call | In a `runCode` snippet |
|---|---|---|
| Find the code chunks near a free-text query | `code({ op: "search", query: "where the greeting text is made" })` | `tools.code.search({ query: "where the greeting text is made" })` |
| Find the symbols whose name is near a query, of one kind if you want | `code({ op: "search symbols", query: "greet", kind: "method" })` | `tools.code.searchSymbols({ query: "greet", kind: "method" })` |
| Find the projects and their languages | `code({ op: "detect projects" })` | `tools.code.detectProjects({})` |

The kinds of a symbol are `function`, `method`, `type` and `other`.
{% else %}
This session has no code context. Do not call the `code` tool, and do not send the group `code` to the `graphql` tool. Find the code with the `files` tool. In a `runCode` snippet, each call is `tools.files.<verb>`; check `correction` in each result.

| You want | Use |
|---|---|
| The files of a directory | `tools.files.search({ glob: "*.py", path: "src" })` |
| The definition of a name | `tools.files.search({ pattern: "class Name" })` |
| The source of a function or a class | `tools.files.read({ path, start, end })`. A line of `lines` is `N: text`. |
| The callers and all uses of a name | `tools.files.search({ pattern: "<name>" })` |
| The tests for a symbol | `tools.files.search({ pattern: "<name>", glob: "*test*" })` |

A search gives one page: `items`, and a `nextCursor` while more follow. Read each page, and loop on `nextCursor`, not on the count of items.
{% endif %}

## Project detection

{% if tools.codeContext.enabled %}
**Call `detect projects` early in your session**, before you change a file:

```js
return await tools.code.detectProjects({});
```

The result gives one project for each language, from the marker file of that
language, for example `Package.swift`, `Cargo.toml`, `pyproject.toml`,
`setup.py`, `package.json` or `go.mod`.
{% else %}
**Find the projects early in your session**, before you change a file. Each
project has a marker file, for example `Package.swift`, `Cargo.toml`,
`pyproject.toml`, `setup.py`, `package.json` or `go.mod`. Find each marker file
by its name:

```js
return await tools.files.search({ glob: "Package.swift" });
```

The marker file tells the `language` of the project.
{% endif %}

**Read the test rules of each language.** Read the reference file for the
`language` of each project. It gives the test commands, the lint commands, how
to select integration tests, and how to find skipped tests, a test that does
not stop, and tests that share state.

| `language` | Reference |
|---|---|
| `rust` | [rust.md](references/rust.md) |
| `swift` | [swift.md](references/swift.md) |
| `python` | [python.md](references/python.md) |
| `javascript`, `typescript`, `tsx` | [typescript.md](references/typescript.md) |
| `go` | [go.md](references/go.md) |
| `java` | [java.md](references/java.md) |
| `csharp` | [csharp.md](references/csharp.md) |
| `c`, `cpp` | [c-cpp.md](references/c-cpp.md) |
| `ruby` | [ruby.md](references/ruby.md) |
| `php` | [php.md](references/php.md) |
| `elixir` | [elixir.md](references/elixir.md) |

If there is no reference file for the language, use the files of the
repository.

**Look for the command of the repository.** For each project, look in its
directory for a file that gives the real command:

- a `Makefile` or a `justfile` with a `test` target
- the `scripts.test` entry of `package.json`
- `pyproject.toml`, `tox.ini`, or `noxfile.py`
- `.config/nextest.toml`
- a test runner script, for example `tests/runtests.py` or `scripts/test.sh`
- the CI workflow, for example `.github/workflows/*.yml`
- the `README` or the `CONTRIBUTING` file

The command of the repository is more important than the default command in
the reference file. If the repository does not give a command, use the command
of the reference file.

{% if tools.codeContext.enabled %}
## Walks of the code graph

The `graphql` tool runs one document and gives `data` and `errors`. In a
`runCode` snippet, `tools.graphql(document)` gives the `data` and throws the
errors. A wrong name gives an error with the near names.

The fields of the group `code`:

- `file(path:)`, `position(path:line:column:)` and `symbol(name:)`: a place to
  start a walk.
- `search(query:filter:kind:maxResults:)`, `searchCode(query:topK:)`,
  `workspaceSymbols(query:)`, `grep(pattern:languages:glob:)`,
  `findDuplicates(path:minSimilarity:minChunkBytes:maxPerChunk:)` and
  `queryAst(language:query:path:)`: searches.
- `blastRadius(paths:symbol:scope:)`: the effect of a change.
- `projects(first:after:)`, `status` and `lspStatus`: the state of the index
  and of the servers. The mutations `startLsp` and `stopLsp` start and stop the
  servers, and `rebuildIndex(input:)` builds a layer again.

The edges of a walk:

- A `Symbol` and a `Position` have `definition`, `typeDefinition`,
  `references`, `implementations`, `callers` and `hover`. A `Symbol` also has
  `callees` and `source`.
- A `CodeFile` has `symbols` and `diagnostics`. A `Position` has
  `codeActions` and `renameEdits`.
- Each place (a location, a match, an edit) has `file` and `symbol`, so the
  walk goes on from it.

A list in pages gives `{ items nextCursor total }`. A page has 10 items, the
default of the schema, unless you give `first`. To get the next page, give the
`nextCursor` of a page as `after`. `total` is null for a ranked list
(`searchCode` and `findDuplicates`).

The examples below use a file `Sources/App/Greeter.swift`, where the method
`Greeter.greet` calls the function `helper`.

### Find a symbol and read its source

```graphql
{ code { symbol(name: "Greeter.greet") { items { qualifiedName kind file { path } startLine endLine source } } } }
```

`symbol(name:)` takes a short name or a qualified name, and gives the best
match first. To keep one kind or one path, use the standard search with a
filter. The filter keys are `name`, `qualifiedName`, `kind` and `path`:

```graphql
{ code { search(query: "greet", filter: "kind:method") { items { qualifiedName file { path } startLine } total nextCursor } } }
```

### Read the outline of a file

```graphql
{ code { file(path: "Sources/App/Greeter.swift") { language symbols { qualifiedName kind startLine endLine } } } }
```

### Find the callers before a change

Nest `callers` to see each hop:

```graphql
{ code { symbol(name: "helper") { items { qualifiedName callers { location { path line } symbol { qualifiedName callers { location { path line } symbol { qualifiedName } } } } } } } }
```

For the whole set in one call, give `depth`. The schema takes 1 to 5 hops, and
gives each symbol one time, at its first hop:

```graphql
{ code { symbol(name: "helper") { items { callers(depth: 5) { depth location { path line } symbol { qualifiedName } } } } } }
```

`callees` walks the other way, from a symbol to the symbols that it calls.

### Find all uses of a symbol

Each use, the symbol that holds it, and the callers of that symbol:

```graphql
{ code { symbol(name: "helper") { items { references { items { path line symbol { qualifiedName callers { symbol { qualifiedName } } } } nextCursor total } } } } }
```

### Go to a definition, a type, or the implementations

Start at a position. Leave out `column` to use the symbol on the line:

```graphql
{ code { position(path: "Sources/App/Greeter.swift", line: 3) { column symbol { qualifiedName } hover { text } definition { path line } typeDefinition { path line } implementations { items { path line } } callers { location { path line } symbol { qualifiedName } } } } }
```

### Find the tests of a symbol

```graphql
{ code { grep(pattern: "greet\\(", glob: "*Tests*") { items { path line text symbol { qualifiedName } } nextCursor } } }
```

`symbol` gives the test function that holds each match.

### Search the text and the structure

A regular expression, in ICU syntax, over the indexed code:

```graphql
{ code { grep(pattern: "func [a-z]+\\(\\)", languages: ["swift"]) { items { path line text symbol { qualifiedName } } nextCursor total } } }
```

The code near a free-text query, when you want to walk on from each hit:

```graphql
{ code { searchCode(query: "the text of the greeting") { items { path startLine endLine symbol { qualifiedName callers { symbol { qualifiedName } } } } nextCursor } } }
```

A tree-sitter query:

```graphql
{ code { queryAst(language: "swift", query: "(function_declaration) @function") { items { path startLine endLine symbol { qualifiedName } } nextCursor } } }
```

The chunks of code that are near copies:

```graphql
{ code { findDuplicates(path: "Sources/App/Greeter.swift") { items { similarity a { path startLine endLine } b { path startLine endLine } } nextCursor } } }
```

### Find the effect of a change

The files and the symbols that a change of one symbol can affect:

```graphql
{ code { blastRadius(paths: ["Sources/App/Greeter.swift"], symbol: "helper") { files { path hops } symbols { qualifiedName file { path } startLine } } } }
```

The effect of the changes of the working tree. For a commit or a range, give
`scope: "<commit>"` or `scope: "<from>..<to>"`:

```graphql
{ code { blastRadius(scope: "working") { files { path hops symbol { qualifiedName } } symbols { qualifiedName file { path } startLine } } } }
```

### Check the diagnostics after an edit

The errors and the warnings of each file that your change can affect:

```graphql
{ code { blastRadius(scope: "working") { files { path file { diagnostics { line column severity message symbol { qualifiedName } } } } } } }
```

### Rename a symbol, or apply a quick fix

The endpoint writes no file. Apply the edits with the file tools:

```graphql
{ code { position(path: "Sources/App/Greeter.swift", line: 7) { symbol { qualifiedName } renameEdits(newName: "makeGreeting") { path startLine startColumn endLine endColumn newText } codeActions { title kind isPreferred edits { path startLine newText } } } } }
```

### Check the index and the language servers

```graphql
{ code { status { filesWalked filesParsed filesEmbedded filesLspIndexed filesLspUnavailable isEmbeddingEnabled isDrained } lspStatus { command languages state error attempts } projects { items { language path languageServer { command state } } } } }
```

## Process

1. **Orient.** Read `status` to see which layers are complete. If
   `ARCHITECTURE.md` is at the project root, read it.
2. **Survey.** Search wide with the words of the problem: the `search symbols`
   operation. If the index is not complete, also use `grep` and the outline of
   a file.
3. **Trace.** Get the source with `symbol(name:)`. Go to definitions and types
   with `definition`, `typeDefinition` and `hover`. Get the calls in the two
   directions with `callers` and `callees`.
4. **Scope.** Measure the blast radius with `blastRadius`, and also walk
   `references`.
5. **Tests.** Find the tests of a symbol with `grep` and a glob of the test
   files.

If the blast radius is a surprise, or the call graph goes to new code, go back
to step 2 with new words. Each loop must make the area smaller. When a loop
does not make it smaller, stop. Tell the user what is not clear, and ask.

## How the results behave

- A `grep` match gives the innermost symbol that holds it in `symbol`. A match
  in one method gives that method, not the class around it. To find a method
  or a class by name, use `symbol(name:)` or the `search symbols` operation,
  not a pattern such as `def name`.
- `callers` of a `Symbol` walks the call edges of the index, and goes more
  hops. `callers` of a `Position` asks the running language server at that
  position now, and answers from the stored edges of the server when none
  runs.
- The blast radius follows call edges only. `references` also finds the uses
  of a type, the access to a field and the implementations of an interface.
- **An empty blast radius does not mean "nothing is affected".** Examine it
  with `references` of the symbol and with `grep` on its name.
- An edge that no layer has data for gives an empty list or null. That is not
  an error.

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

## Line numbers start at 1

Each line and each column in a document and in a result starts at 1, the same
as the file tools. A column counts UTF-16 code units. Give a line from a result
directly to a file read or a file edit. Do not add 1 and do not subtract 1.

The `source` of a symbol starts at its `startLine`. Line `n` of the source,
counted from 0, is line `startLine + n` of the file.
{% else %}
## Process

1. **Orient.** If `ARCHITECTURE.md` is at the project root, read it.
2. **Survey.** Search wide with the words of the problem: `tools.files.search({ pattern })`.
3. **Trace.** Read the source with `tools.files.read`. Search for each name that
   the code calls, and for each caller of a name.
4. **Scope.** Search for each use of the symbol that you change.
5. **Tests.** Find the tests of a symbol with
   `tools.files.search({ pattern: "<name>", glob: "*test*" })`.

If a search finds code that you did not expect, go back to step 2 with new
words. Each loop must make the area smaller. When a loop does not make it
smaller, stop. Tell the user what is not clear, and ask.
{% endif %}

## Report

Use this report when you answer a question about code.

Report code as `grep -n` does: the file, the line number and the text of each
line. Use the line numbers from the result. Do not count the lines yourself.

- Write a line that matches or that you discuss as `file:line:text`.
- Write a line that shows only the context as `file-line-text`.
- Write `--` between two groups of lines that are not adjacent.
- Put the lines in a fenced code block.

```text
django/contrib/auth/__init__.py:63:def authenticate(request=None, **credentials):
django/contrib/auth/__init__.py-64-    """
django/contrib/auth/__init__.py-65-    If the given credentials are valid, return a User object.
--
django/contrib/auth/views.py:88:        user = authenticate(self.request, **form.cleaned_data)
```

{% if tools.codeContext.enabled %}
For a call graph or a blast radius, give one line for each caller or each
affected symbol, at the line of the call. Each edge of `callers` has the
`location` of the call. For a symbol of a blast radius, give its `startLine`.
{% else %}
For the effect of a change, give one line for each use of the symbol, at the line
of the use.
{% endif %}

Give only the lines that answer the question. Do not give a full symbol when
two lines show the answer.

After the lines, tell these three things:

- **How it works:** what calls what, and where the data goes.
- **Where it is:** the files and the symbols.
- **What it affects:** the blast radius of a change.

If you cannot tell all three, the analysis is not complete. Go back to the
{% if tools.codeContext.enabled %}graph{% else %}files{% endif %}. Do not fill a gap with a guess.
