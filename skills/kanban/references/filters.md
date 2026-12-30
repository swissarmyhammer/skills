# Filters, virtual tags and pages

The examples run in order on the board of the examples of `SKILL.md`.

## Virtual tags

The tool calculates these tags. A filter uses them as `#READY`, `#DONE`, and so on. A real tag cannot have one of these names.

| Tag | The task |
|---|---|
| `READY` | is live and not done, and no dependency blocks it. |
| `BLOCKED` | is live, and a dependency that is not in the Trash is not done or leads back to the task. |
| `CONFLICT` | has a conflict block in its body, from a merge of two body changes. |
| `TRASHED` | is in the Trash. A list shows a task in the Trash only with `is:trashed` in the filter. |
| `DONE` | is live, and it is in the terminal column: the last column. |
| `HIGH` | is in the first third of the open tasks, in board order. |
| `MEDIUM` | is in the second third of the open tasks. |
| `LOW` | is in the last third of the open tasks. |

BLOCKING is not a virtual tag: `#BLOCKING` is an ordinary tag filter. To find the work that blocks a task, read its `blockedBy`.

## Pages

`list`, `search`, `boards`, `checkLinks`, and the `tasks`, `history`, `columns`, `actors`, `tags`, and `virtualTags` of a board, the `tasks` of a column, an actor, or a tag, and `Task.timeline` give a page of 10 items: `items`, `nextCursor` while more items follow, and `total`, the count of the items of the whole list that match the filter (for `search`, the query and the filter). The lists of a task are plain lists, for example `comments`, `tags`, `dependsOn`, and `blockedBy`. Give `first` for another page size; there is no maximum. A `first` larger than the list gives the whole list in one call, for example `{ kanban { board { columns(first: 100) { items { name } nextCursor } } } }`; a `nextCursor` that is not null tells that more items follow. Give the `nextCursor` of a page as `after` to get the next page. A cursor that is not a cursor of the list, also a cursor of another list, of another filter, or of another board, gives `INVALID_CURSOR`, and a `first` below 1 gives `INVALID_PAGE_SIZE`.

## Filters

`list`, the `tasks`, `nextTask`, and `history` of a board, and the `tasks` field of a column, an actor, or a tag take one `filter`. `search` takes the same syntax in `query`. There is no `column`, `tag`, or `assignee` argument: write the term.

The terms of a query:
- `word`: A plain word. It goes into the ranking. Inside an "or" or a "not", it is also a test of the text.
- `"two words"`: A phrase. The text of a match must have these words one after the other. It also goes into the ranking.
- `#<tag>`: The items with this tag. The same as `tags:<tag>`. Letter case does not count, and a space, a `-` and a `_` are the same: `#bug-fix` finds `Bug Fix`.
- `^<id>`: The item with this id. The same as `id:<id>`.
- `@<moniker or id>`: A cross reference. The items that refer to the item with this moniker or this id. The other item can be of any noun.
- `<key>:<value>`: The items whose metadata `key` has this value.
- `after:<date>`, `before:<date>`: A range on `updated`. `after:` includes its day, and `before:` does not.
- `created:<date>`, `updated:<date>`: A date, or a range with `..`. The two days are in the range. One of them can be absent: `updated:2026-12-01..`.
- `is:<key>`: The key is true. The same as `<key>:true`.
- `not:<key>`: The key is false, or the item does not have the key.

The operators of a query:
- `a b`: And. A space between two terms is "and".
- `a && b`: And.
- `a || b`: Or.
- `!a`, `-a`: Not.
- `( a b )`: A group.

The rules of a query:
- "Not" binds before "and", and "and" binds before "or": `a b || !c` is `(a b) || (!c)`.
- A `-` must touch its term. A `-` alone is ignored, and `follow-up` is one word.
- A value can be in quotes, directly after its sigil or its `:`. Example: `@"Fix login"`, `#"two words"`, `folder:"/Users/me/my app"`.
- A term with a sigil (`#x`, `^x`, `@x`) is never a plain word, and its meaning does not depend on the items of the catalog. When no item has the tag, the id or the cross reference, the term matches no item, and its exclusion excludes no item. To search for the word, write it in quotes: `"@Test"`, `"#include"`.
- The date form is `YYYY-MM-DD`. A day starts at midnight of the time zone of the caller.
- Two tags are the same when they differ only in letter case and in their separators. A space, a `-`, a `_` and each other white space are one separator, a run of separators is one, and a separator at the start or at the end does not count. Each other character stays: `Bug Fix`, `bug-fix` and `bug_fix` are one tag, and `c++`, `c#` and `c` are three tags. The rule is `TagKey` of FoundationModelsExtras, and it is the rule of each noun.

On a board:

- A task refers to its column, its assignees, its tags, its comments, and the tasks that it depends on. `column:todo` or `@todo` gives the tasks of a column, `@alice` the tasks of an actor, and `@fix-the-login-bug` the tasks that depend on that task.
- An id is a URI, a ULID, a short id, or a slug. The slug of a task title is also an id, for example `^fix-the-login-bug`. A shared short id or title slug matches each task that has it.
- A virtual tag is a tag: `#READY`.
- A tag matches by its key: letter case does not count, and a space, `-` and `_` are the same, so `#needs_review` and `#Needs-Review` find one tag. Each other character stays: `#c++`, `#c#` and `#c` are three tags.
- `type` is the node type: `type:task`, `type:column`, `type:tag`, `type:actor`, `type:comment`, or `type:board`. Use it with `history`.
- `search` ranks, and a plain word of its `query` only ranks there. A `filter` tests each item, so the text must have each plain word; this is also true for the `filter` of `search`. Thus `list` and `search` can give different tasks for the same words.
- A filter matches as you type: when its last term is a plain word with no "not", that word also matches the start of a word, so `tes` finds a task with the word `tests`. Each other plain word must be a whole word.
- A list with no filter gives each task that is not in the Trash, also the done tasks, in board order. Use `!#DONE` for the open tasks. `is:trashed` lists the Trash. Each list has one order: the tasks in the Trash that the filter keeps come first, the newest trash id first; then the live tasks in board order. The cursor keeps this order across the pages. A task in the Trash has `trashedAt` and `trashID`.
- A filter that is empty or only white space is no filter.
- A page of `search` also gives `rows`: one row for each item, in the same order, with `id`, `noun` (`task`), `title`, `snippet`, and `matchedKeys`. The `snippet` of a task is always null.
- `search` never gives a task in the Trash. A query or a filter of `search` that names `trashed` gives `INVALID_QUERY`: "The Trash is a list: use list(filter: \"is:trashed\") in the group `kanban`, through the `graphql` tool."
- The column, the assignees, and the tags of a task also give `<noun>.id` (the full id) and `<noun>.name` (the name), for example `column.name:"In Progress"` and `tag.name:bug`.
- A query or a filter that does not parse gives `INVALID_QUERY`, with the place of the problem in `start` and `end`.
- A person can still be typing the end of a query, so at the end only, the query ignores these:
  - An operator with no term after it: `#bug &&`, `#bug ||` and `#bug !` are `#bug`.
  - The word `and`, `or` or `not` after a term with a sigil or a key, or after a group: `#bug or` is `#bug`. After a plain word it is a plain word: `login or` has two words.
  - A key of the syntax with no value (`after:`, `before:`, `created:`, `updated:`, `is:`, `not:`): `#bug after:` is `#bug`.
  - A `(` with nothing after it: `#bug (` is `#bug`.
- Then each `(` that is still open at the end closes: `(#bug` is `(#bug)`.
- Each other problem at the end is still an error: a `)` with no `(` (`#bug )`), a wrong date (`#bug after:soon`), a range that ends before it starts, and a query of which nothing is left (`||`).
- In the middle of a query, an operator `&&`, `||` or `!` with no term after it, an empty group, and a key of the syntax with no value are errors: `(#bug &&)`, `() #bug`, `after: #bug`.

```graphql
{
  kanban {
    ready: list(filter: "#READY") { items { title } }
    done: list(filter: "#DONE") { items { title } }
    bugsInReview: list(filter: "#bug && column:review") { items { title } }
    afterDocs: list(filter: "@write-the-docs && !#DONE") { items { title } }
    high: list(filter: "#HIGH") { items { title } }
    mine: list(filter: "@agent") { items { title } }
  }
}
```

```json
{"data":{"kanban":{"afterDocs":{"items":[{"title":"Ship the release"},{"title":"Announce the release"}]},"bugsInReview":{"items":[{"title":"Fix the login bug"}]},"done":{"items":[{"title":"Write the docs"}]},"high":{"items":[{"title":"Ship the release"}]},"mine":{"items":[{"title":"Ship the release"},{"title":"Announce the release"},{"title":"Fix the login bug"}]},"ready":{"items":[{"title":"Ship the release"},{"title":"Announce the release"},{"title":"Fix the login bug"}]}}}}
```
