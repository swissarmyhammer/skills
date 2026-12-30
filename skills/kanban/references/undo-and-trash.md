# Undo, redo and the Trash

The examples run in order on the board of the examples of `SKILL.md`.

## Undo and redo

- `undoChange(input: {})` with no `txn` reverses your newest transaction that is not undone. Your actor is the actor of your session, so `undoChange` does not reverse the work of a different session.
- `redoChange(input: {})` reverses your newest `undoChange`.
- `history` of the board lists the transactions, newest first. To reverse a given transaction, give its `txn`: `undoChange(input: { txn: "<txn>" })`.
- A later change to the same data gives `UNDO_CONFLICT`. Read the later transactions in the message before you use `force: true`.
- `emptyTrash` cannot be undone. `undoChange` with its `txn` gives `NOTHING_TO_UNDO`, and `undoChange(input: {})` never reverses a transaction before it.

```graphql
mutation { kanban { add(input: { title: "A wrong task" }) { title } } }
```

```json
{"data":{"kanban":{"add":{"title":"A wrong task"}}}}
```

```graphql
mutation { kanban { undoChange(input: {}) { ops } } }
```

```json
{"data":{"kanban":{"undoChange":{"ops":["undoChange"]}}}}
```

```graphql
{
  kanban {
    board { history(first: 2) { items { ops undone } } }
    list(filter: "is:trashed") { items { title } }
  }
}
```

```json
{"data":{"kanban":{"board":{"history":{"items":[{"ops":["undoChange"],"undone":false},{"ops":["addTask"],"undone":true}]}},"list":{"items":[{"title":"A wrong task"}]}}}}
```

```graphql
mutation { kanban { redoChange(input: {}) { ops } } }
```

```json
{"data":{"kanban":{"redoChange":{"ops":["redoChange"]}}}}
```

```graphql
{ kanban { show(id: "a-wrong-task") { title } } }
```

```json
{"data":{"kanban":{"show":{"title":"A wrong task"}}}}
```

## The Trash

`trash(input: { id })` moves a task to the Trash, and `trashTasks(input: { ids })` moves a list of tasks in one transaction. `restore` and `restoreTasks` put them back. A column, a comment, a tag, and an actor have `trash<Noun>` and `restore<Noun>` too; only an empty column can go to the Trash. `emptyTrash` removes the tasks and the comments in the Trash of one board for good, and it cannot be undone: with `input: {}`, each task in the Trash with its comments, and each comment in the Trash; with `input: { board }`, the same in the Trash of that board; with `ids`, only those tasks with their comments, and each one must be in the Trash, else it gives `NOT_IN_TRASH` and writes nothing. It never removes a column, a tag, or an actor: they stay in the Trash, and `restoreColumn`, `restoreTag`, and `restoreActor` put them back. Such an id in `ids` gives `NOT_PURGEABLE`, and the call writes nothing. Its input type is `EmptyTrashTasksInput`. It gives `{ count ids }` with only the removed tasks and comments, and the `removed` of its change lists the removed ids.
