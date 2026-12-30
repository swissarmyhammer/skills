---
name: kanban
description: Do the next task of the kanban board. Use when the user says "kanban", "/kanban", "next task", "what's the next task", or "pick up work". Gets the next ready task from the board, moves it to doing, does the work, and moves it to review.
license: MIT OR Apache-2.0
compatibility: Requires the `graphql` tool of a host such as FoundationModelsMultitool, with the group `kanban` of FoundationModelsKanban.
metadata:
  author: swissarmyhammer
  version: "1.0.0"
---

# Kanban

Do the tasks of the kanban board.

- The board is your todo list. Do not use TodoWrite, TaskCreate, or a different task tool. The board is the one record for all agent sessions.
- The board is in the `.kanban/` folder at the top folder of the git worktree. Commit `.kanban/` with the code. The first change makes the board, with the columns `todo`, `doing`, `review`, and `done`.

## Call the tool

The board is the group `kanban` of the `graphql` tool. Send one GraphQL document in `query`:

- A query: `{ kanban { <field>(<arguments>) { <fields> } } }`.
- A mutation: `mutation { kanban { <field>(input: { ... }) { <fields> } } }`.

```graphql
{ kanban { board { name summary { total ready done } } } }
```

```json
{"data":{"kanban":{"board":{"name":"my-project","summary":{"done":0,"ready":0,"total":0}}}}}
```

The block after each document shows a part of the response. The fields that you use most:

| Field | What it does |
|---|---|
| `list(filter:)`, `show(id:)`, `search(query:)` | Reads a page of tasks, one task, or the tasks that match words. |
| `add` | Makes a task. Input: `title`, `body`, `tags`, `dependsOn`, `assignees`, `column`. |
| `update` | Changes the given fields of a task. Input: `id`, `title`, `body`, `addTags`, `removeTags`, `dependsOn`, `column`. |
| `move`, `complete` | Moves a task to a column, or to the last column. |
| `addComment` | Adds a comment. Input: `task`, `body`. |
| `updateChecklistItem`, `addChecklistItem`, `removeChecklistItem` | Changes one subtask. |

- Use only these names. A wrong name, for example `description` for `body` or `status` for `column`, gives `GRAPHQL_VALIDATION_FAILED`, and nothing runs. The error lists the real names: take one, and send the document again.
- Read `extensions.warnings` after each call. The call is done, but in a different way than you asked.
- All mutation fields of one document are one transaction.

## Name a task

Use the `shortId` of the response, for example `rc9rb4g`, or the slug of the title, for example `fix-the-login-bug`. In text, write `^` before the `shortId`: `^rc9rb4g`. Do not make a short form of the ULID yourself.

## Add tasks

`add` puts a task at the end of the first column. A subtask is one line of a checklist (`- [ ]`) in the `body`. The examples of this skill run in order on one board, so the later examples use these tasks.

```graphql
mutation {
  kanban {
    login: add(input: { title: "Fix the login bug", tags: ["bug"], body: "- [ ] Find the cause\n- [ ] Add a test" }) {
      title column { name } tags { name } progress { completed total }
    }
    docs: add(input: { title: "Write the docs", tags: ["docs"] }) { title column { name } }
  }
}
```

```json
{"data":{"kanban":{"docs":{"column":{"name":"To Do"},"title":"Write the docs"},"login":{"column":{"name":"To Do"},"progress":{"completed":0,"total":2},"tags":[{"name":"bug"}],"title":"Fix the login bug"}}}}
```

## List tasks

A list gives 10 items and a `nextCursor`. Give `first` for more. The terms of a `filter`:

| Filter | The tasks |
|---|---|
| `#bug` | with the tag `bug` |
| `#READY` | that are open, and that no dependency blocks |
| `#BLOCKED` | that a dependency blocks |
| `!#DONE` | that are open |
| `column:doing` | in a column |
| `@agent` | of an actor |

A space between two terms is "and", `||` is "or", and `!` is "not".

```graphql
{ kanban { list(filter: "#bug && !#DONE") { items { title column { name } } nextCursor } } }
```

```json
{"data":{"kanban":{"list":{"items":[{"column":{"name":"To Do"},"title":"Fix the login bug"}]}}}}
```

## Process

### 1. Get the next task

`nextTask` gives the first ready task in board order.

```graphql
{ kanban { board { nextTask(filter: "#bug") { id title ready } } } }
```

```json
{"data":{"kanban":{"board":{"nextTask":{"ready":true,"title":"Fix the login bug"}}}}}
```

### 2. Take the task

Two agents can get the same task, so take it immediately: assign yourself, and move it to `doing`. A comment has your actor as its `author`, so the first comment also gives you your actor.

```graphql
mutation { kanban { addComment(input: { task: "fix-the-login-bug", body: "Picked up." }) { author { name } } } }
```

```json
{"data":{"kanban":{"addComment":{"author":{"name":"agent"}}}}}
```

Your actor in these examples is `agent`. Use the name of your own actor.

```graphql
mutation {
  kanban {
    assign(input: { id: "fix-the-login-bug", actor: "agent" }) { title }
    move(input: { id: "fix-the-login-bug", column: "doing" }) { column { name } assignees { name } }
  }
}
```

```json
{"data":{"kanban":{"assign":{"title":"Fix the login bug"},"move":{"assignees":[{"name":"agent"}],"column":{"name":"Doing"}}}}}
```

### 3. Read the task

The comments record the work of the agents before you. Do not repeat an approach that a comment says did not work.

```graphql
{ kanban { show(id: "fix-the-login-bug") { title body column { name } comments { body } } } }
```

```json
{"data":{"kanban":{"show":{"body":"- [ ] Find the cause\n- [ ] Add a test","column":{"name":"Doing"},"comments":[{"body":"Picked up."}],"title":"Fix the login bug"}}}}
```

### 4. Do each subtask, and check it off immediately

`item` is the index of the subtask (`0` is the first) or its text. Do not wait to check off many subtasks together.

```graphql
mutation {
  kanban {
    updateChecklistItem(input: { id: "fix-the-login-bug", item: "Find the cause", checked: true }) {
      progress { completed total }
    }
  }
}
```

```json
{"data":{"kanban":{"updateChecklistItem":{"progress":{"completed":1,"total":2}}}}}
```

- When you find more work in the task, add a subtask: `addChecklistItem(input: { id: "fix-the-login-bug", text: "Add a regression test" })`. For other work, add a new task.
- When a subtask is not necessary, remove it: `removeChecklistItem(input: { id: "fix-the-login-bug", item: "Add a test" })`. Do not remove a subtask to hide work that is not done.

### 5. Record the progress

Add a comment for each milestone, each approach that did not work and why, and each blocker. The next agent reads them.

### 6. Move the task to review

Move the task to `review` when each subtask is `- [x]` and the tests pass. Then stop, and tell the user that the task is ready for `/review`.

```graphql
mutation { kanban { move(input: { id: "fix-the-login-bug", column: "review" }) { column { name } } } }
```

```json
{"data":{"kanban":{"move":{"column":{"name":"Review"}}}}}
```

`complete(input: { id: "fix-the-login-bug" })` moves a task to `done` and skips the review. Use it only when the work had its review, or when the workflow that you follow tells you to.

## More

Read one of these files only when you need it:

| When | Read |
|---|---|
| One task must wait for another, or a ref names no task or more than one | [refs-and-dependencies.md](references/refs-and-dependencies.md) |
| The filters above are not enough, or you read more than one page | [filters.md](references/filters.md) |
| You change the order of tasks, change tags, or attach a file | [priority-and-tags.md](references/priority-and-tags.md) |
| You reverse a change, or delete or restore a task | [undo-and-trash.md](references/undo-and-trash.md) |
| You need another field, an error is not clear, or the board is not in the usual folder | [board-and-errors.md](references/board-and-errors.md) |
