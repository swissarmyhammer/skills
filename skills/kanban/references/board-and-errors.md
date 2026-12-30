# The fields, the errors and the folder of the board

## The fields

The fields of the group:

| Field | What it does |
|---|---|
| `list` | Reads a page of tasks, in board order. Arguments: `filter`, `first`, `after`, `board`. |
| `show` | Reads one task: its fields, body, dependencies, and comments. Arguments: `id`, `board`. |
| `search` | Ranks the tasks for a query. Arguments: `query`, `filter`, `first`, `after`, `board`. |
| `board`, `boards` | Reads a board, or a page of the boards: for example its columns, `nextTask`, and `history`. |
| `node`, `nodes`, `checkLinks`, `viewer`, `cursor` | Reads a node by its URI, the broken links, the caller, or the cursor of the newest change. |
| `add` | Makes a task. Input: `title`, `body`, `column`, `ordinal`, `assignees`, `tags`, `dependsOn`, `board`, `priority`. |
| `update` | Changes the given fields of one task. A `column` moves the task to the end of that column. Input: `id`, `title`, `body`, `assignees`, `addTags`, `removeTags`, `dependsOn`, `column`, `priority`, `ifVersion`. |
| `move`, `complete` | Moves a task to a column, or to the last column. |
| `assign`, `unassign`, `tag`, `untag` | Adds or removes assignees or tags. |
| `copy`, `reject` | Copies a task, or sends it back with a comment. |
| `trash`, `restore`, `trashTasks`, `restoreTasks`, `moveTasks` | Moves one task or a list of tasks to the Trash, back, or to a column. |
| `emptyTrash` | Removes the tasks and the comments in the Trash for good. |
| `addComment`, `addChecklistItem`, `updateChecklistItem`, `removeChecklistItem` | Changes the comments and the checklist of a task. |
| `undoChange`, `redoChange` | Reverses a transaction, or an undo. |

The columns, the actors, the tags, the comments, and the board have fields with their full names, for example `addColumn`, `updateTag`, and `trashComment`.

## Errors and warnings

- An error has `message` and `extensions.code`, for example `NOT_FOUND`. When an error has `extensions.correction`, the `message` is for a person, and the correction tells you how to correct the call. `INVALID_PAGE_SIZE`, `INVALID_CURSOR`, and `INVALID_QUERY` can have a correction. When an error has no correction, the `message` tells you how to correct the call.
- Use the names that the group gives. Each field, argument, and input field has one name. A wrong name, for example `description` for `body`, `labels` for `tags`, `status` for `column`, or `Title` for `title`, gives `GRAPHQL_VALIDATION_FAILED`, and nothing runs. The error has `extensions.correction`: it names the wrong name, asks "Did you mean …?" with the real name when one is near or when the group knows the wrong name (for example `description` → `body`, `done` → `complete`), and then lists all the names of that position. Take the real name from it, and send the document again.
- Read the warnings in `extensions.warnings` after each call. A warning tells you that the call did the work in a different way than you asked. Each warning has a `message` and a `code`. The call is done, and its changes are written.
- Each mutation takes one `input` argument, and `input` is required. A mutation with no field to give takes `input: {}`, for example `mutation { kanban { undoChange(input: {}) { ops } } }`.
- All mutation fields of one document are one transaction. `undoChange` reverses all of the transaction.
- To learn the fields of the group, send the introspection query that the description of the `graphql` tool gives.
- A query reads. A mutation changes the board, and only `emptyTrash` and `collectBoards` delete data for good. No field uses the network or sends a message.

## The board

- The board is in the `.kanban/` folder at the top folder of the git worktree (`git rev-parse --show-toplevel`). Each worktree has its own board. Commit `.kanban/` with the code. Thus the task changes go on the branch of the code, and git merges the boards when it merges the branches.
- A query on a repo that has no board gives an empty board, and it writes no file. The first mutation makes the board, with the columns `todo`, `doing`, `review`, and `done`. The board name is the name of the folder.
- Outside git, the board is in the nearest folder, from the working directory up, that has a `.kanban/` folder. When no folder has one, the first mutation makes `.kanban/` in the working directory. The key of that board is its board ID (a ULID).
- The warning `BOARD_IN_SUBFOLDER` tells you that a `.kanban/` in a subfolder of the repo is not used. Tell the user to run `collectBoards`. The warning `BOARD_ID_SHARED` tells you that two folders have the same board ID, for example a copied folder. Tell the user.
- A `.kanban/` folder of the old Rust kanban gives `INCOMPATIBLE_BOARD`. Do not change that folder. Tell the user to remove it. Remove it only when the user tells you to remove it.
- `boards` does not show a related repo with a Rust `.kanban/` folder. The call continues, and the warning `INCOMPATIBLE_BOARD` names that repo. Only a call that names that board stops with the error `INCOMPATIBLE_BOARD`.
- A call names the current board, unless an input `board` field or a full `kanban://` URI names a different board.
- Each session has its own actor. Your changes have your actor, so `undoChange` with no `txn` reverses only your work.

## Wrong names

Use the names of the fields of this skill. A wrong name gives `GRAPHQL_VALIDATION_FAILED` with the near names and the names of the fields, and the call does no work:

```graphql
mutation { kanban { createTask(input: { title: "Fix the typo" }) { title } } }
```

```json
{"errors":[{"extensions":{"code":"GRAPHQL_VALIDATION_FAILED"}}]}
```

A removed parameter of the old Rust kanban, for example `project` or `due`, gives the same error with the fields of the input:

```graphql
mutation { kanban { add(input: { title: "Fix the typo", project: "docs" }) { title } } }
```

```json
{"errors":[{"extensions":{"code":"GRAPHQL_VALIDATION_FAILED"}}]}
```
