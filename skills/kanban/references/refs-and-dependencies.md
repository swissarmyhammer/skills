# Task refs and dependencies

The examples run in order on the board of the examples of `SKILL.md`.

## Task refs

An input or an argument that takes a task accepts each of these refs:

| Ref | Example |
|---|---|
| The full URI | `kanban://github.com/owner/repo/task/01KT6SA4911JQPK09YQRC9RB4G` |
| The full ULID | `01KT6SA4911JQPK09YQRC9RB4G` |
| The short id: the last 7 characters of the ULID, in lowercase | `rc9rb4g` |
| The short id with `^` | `^rc9rb4g` |
| The stored form `<type>/<id>` | `task/rc9rb4g` |
| The slug of the title | `fix-the-login-bug` |
| A ULID prefix that only one task has | `01KT6SA49` |

```graphql
{ kanban { show(id: "fix-the-login-bug") { title } } }
```

```json
{"data":{"kanban":{"show":{"title":"Fix the login bug"}}}}
```

All the ULIDs of the board start with `01`, so the prefix `01` names more than one task:

```graphql
{ kanban { show(id: "01") { title } } }
```

```json
{"errors":[{"extensions":{"code":"AMBIGUOUS_ID"}}]}
```

- Only the full URI can name a task on a different board. Each other ref names a task of the current board, or of the board that the `board` field names. A short ref never names a task on a different board.
- A ULID or a short id wins over a title slug.
- Two tasks can have the same short id or the same title slug. Then the ref names the first match: a live task before a task in the Trash, then the lowest ULID. The response gives a warning.
- A ULID prefix that two or more tasks have gives `AMBIGUOUS_ID`. The message lists the matching ids. Send the full id.
- A column or an actor ref is its slug or its name, for example `doing` or `Doing`.
- A tag ref is its name, `tag/<id>`, or its URI. The id of a tag is the key of its name, percent-encoded: the tag `C#` has the id `c%23`. A name finds a tag by its key only, so `c%23` is a name, never the id of `C#`. To give an id, write `tag/<id>`: `tag/c%23` names the tag `C#`. Two names with the same key are one tag: `Bug Fix`, `bug_fix` and `bug-fix` name one tag, and `c++`, `c#` and `c` are three tags.

## Dependencies

A dependency blocks a task when it is not done, or when it leads back to the task through dependencies. A dependency on a task in the Trash never blocks: `dependsOn` lists it, with `trashedAt` set, and `blockedBy` does not. A task is done when it is in the last column (the column with the highest `order`).

- Put the dependencies in `dependsOn`. `blockedBy` is an output field only.
- A dependency on a task of the same board can be each ref of the table above. A dependency on a task of a different repo must be the full `kanban://<board-key>/task/<ULID>` URI.
- `blockedBy` in a response lists the dependencies that block the task. A dependency that does not resolve is not in it.
- A dependency that no loaded board has blocks the task, and `unresolvedDependsOn` shows its URI. The write gives a warning: `DEPENDENCY_BOARD_NOT_FOUND` for a board that the tool cannot find, or `DEPENDENCY_TASK_NOT_FOUND` for a task that a found board does not have.
- A dependency on a task that `emptyTrash` removed for good is in `unresolvedDependsOn`, and it does not block the task.
- A dependency that makes a cycle gives `DEPENDENCY_CYCLE`.
- A full task URL in the body is also a dependency. A task URL in a code block, in inline code, or in a heading is not a dependency.

```graphql
mutation {
  kanban {
    ship: add(input: {
      title: "Ship the release",
      dependsOn: ["write-the-docs", "kanban://github.com/example/other/task/01J00000000000000000000000"]
    }) { ready virtualTags blockedBy { title } unresolvedDependsOn }
    announce: add(input: { title: "Announce the release", dependsOn: ["write-the-docs"] }) { dependsOn { title } }
  }
}
```

```json
{"data":{"kanban":{"announce":{"dependsOn":[{"title":"Write the docs"}]},"ship":{"blockedBy":[{"title":"Write the docs"}],"ready":false,"unresolvedDependsOn":["kanban://github.com/example/other/task/01J00000000000000000000000"],"virtualTags":["BLOCKED","MEDIUM"]}}},"extensions":{"warnings":[{"code":"DEPENDENCY_BOARD_NOT_FOUND"}]}}
```

When the docs task is done, the announce task is ready. The ship task stays blocked, because its other dependency does not resolve. `blockedBy` is empty, so read `unresolvedDependsOn`.

```graphql
mutation { kanban { move(input: { id: "write-the-docs", column: "done" }) { title } } }
```

```json
{"data":{"kanban":{"move":{"title":"Write the docs"}}}}
```

```graphql
{
  kanban {
    announce: show(id: "announce-the-release") { ready }
    ship: show(id: "ship-the-release") { ready blockedBy { title } unresolvedDependsOn }
  }
}
```

```json
{"data":{"kanban":{"announce":{"ready":true},"ship":{"blockedBy":[],"ready":false,"unresolvedDependsOn":["kanban://github.com/example/other/task/01J00000000000000000000000"]}}}}
```

`update` with `dependsOn` replaces the list. A dependency that the new list does not have is removed, also its URL in the body.

```graphql
mutation {
  kanban {
    update(input: { id: "ship-the-release", dependsOn: ["write-the-docs"] }) { ready dependsOn { title } unresolvedDependsOn }
  }
}
```

```json
{"data":{"kanban":{"update":{"dependsOn":[{"title":"Write the docs"}],"ready":true,"unresolvedDependsOn":[]}}}}
```
