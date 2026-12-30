# Priority, tags and attachments

The examples run in order on the board of the examples of `SKILL.md`.

## Priority

A task has no priority field. The place of the task in its column is its priority. `HIGH`, `MEDIUM`, and `LOW` come from that place. To change the priority, move the task with `move` and `before` or `after` a different task. Give only one of `before`, `after`, and `ordinal`: two of them give `CONFLICTING_PLACEMENT`.

A `priority` input also moves the task in its column, and gives the warning `PRIORITY_IS_POSITION`:

| `priority` value | Move |
|---|---|
| `urgent`, `critical`, `high`, `P0`, `P1`, `true` | to the top of the column |
| `low`, `P3`, `P4` | to the end of the column |
| `medium`, `normal`, `P2`, and each other value | no move |

```graphql
mutation {
  kanban {
    move(input: { id: "announce-the-release", column: "todo", before: "ship-the-release" }) { title }
    add(input: { title: "Fix the crash", tags: ["bug"], priority: "urgent" }) { title }
  }
}
```

```json
{"data":{"kanban":{"add":{"title":"Fix the crash"},"move":{"title":"Announce the release"}}},"extensions":{"warnings":[{"code":"PRIORITY_IS_POSITION"}]}}
```

```graphql
{ kanban { list(filter: "column:todo") { items { title virtualTags } } } }
```

```json
{"data":{"kanban":{"list":{"items":[{"title":"Fix the crash","virtualTags":["READY","HIGH"]},{"title":"Announce the release","virtualTags":["READY","HIGH"]},{"title":"Ship the release","virtualTags":["READY","MEDIUM"]}]}}}}
```

## Tags

- `tag` and `untag` add and remove tags. `add` takes the first `tags` of a new task. `update` takes `addTags` and `removeTags`, and changes only the tags that it names. A tag that the board does not have is made.
- To attach a file, an image or a web page to a task, add a Markdown link to its `body`, for example `[Plan](docs/plan.md)`. Put `<` and `>` around a path with a space: `[shot](<Screenshot 1.png>)`. `attachments { name url path isShownAsLink }` of a task gives the links of its body. `isShownAsLink` is false when the rendered body does not show the target as a link. `path` is the path of the file to read, or null for a web page.
- A `#tag` in the body is also a tag. `untag` also removes it from the body.
- A `#tag` marker starts at the start of a line, or after a space, an opening bracket or a quote. It ends at the next space, and the characters `. , ; : ! ? ) ] } " '` at its end are not part of the tag. So `#bug,` and `(#bug)` are the tag `bug`, `#done.` is the tag `done`, and `#c++` is `c++`. The key of a tag name keeps a mark at its end, so the tag `done.` is not the tag `done`, and no marker names it: use `tag`.
- `updateTag` with a `name` of a new key renames a tag. The old name then points to the new tag. A name with the same key changes only the display name.

```graphql
mutation {
  kanban {
    tag(input: { id: "fix-the-crash", tags: ["release"] }) { tags { name } }
    untag(input: { id: "fix-the-crash", tags: ["bug"] }) { tags { name } }
  }
}
```

```json
{"data":{"kanban":{"tag":{"tags":[{"name":"bug"},{"name":"release"}]},"untag":{"tags":[{"name":"release"}]}}}}
```
