---
name: monitor
description: Use to monitor, watch, poll, or check back on anything that changes over time, to wait until something happens, or to remind the user. Tells how to do it with a schedule.
user-invocable: false
license: MIT OR Apache-2.0
compatibility: Requires the group `schedules` of FoundationModelsAgents in the GraphQL schema of the session. The model calls it with the `graphql` tool, or with `tools.graphql` in the `runCode` tool.
---

# Monitor

A schedule is how you monitor. A schedule runs an agent with your prompt at the times you give, and the result of each run comes back to you as mail.

## When to use

Use a schedule to watch anything that changes over time: a long command or test run, CI, a file or a folder, the status of another session, a deploy, or a pull request.

"Monitor", "watch", "poll", "check back", "wait until", and "remind me" all mean a schedule.

## Do not wait yourself

- Do not wait in a loop or with a sleep, and do not read the same status again and again in your own session.
- Add a schedule, and go on with other work. The result of each run comes back to you as mail.

## Call the group

The schedules are the group `schedules` of the `graphql` tool. A document selects the group, and then a field of the group:

```graphql
{ schedules { list { items { id title state nextFiring } nextCursor } } }
```

In a `runCode` snippet, `tools.graphql(query, variables)` gives the `data` of the response, and throws the errors of a response with an error.

- Queries: `list`, `show`, `search`, `machines`, `diagnostics`, and `cursor`.
- Mutations: `add`, `update`, `trash`, `restore`, `emptyTrash`, and `start`. Each mutation takes one `input` argument.

## Add a schedule

```graphql
mutation {
  schedules {
    add(input: {
      id: "ci-pr-42"
      title: "CI of pull request 42"
      schedule: "every 10 minutes"
      prompt: "Read the CI status of pull request 42. When the run is finished, report DONE and the result. Otherwise, report the current state in one line."
      until: "2027-01-10T09:00:00Z"
    }) { id schedule timeZone nextFiring state }
  }
}
```

The fields of `input`:

- `id`: Required. The name of the schedule, 1 to 64 characters of a-z, 0-9, and hyphen. The other mutations take this `id`.
- `schedule`: Required. When the schedule fires: a 5-field cron expression (`0 9 * * 1-5`), one ISO date and time (`2027-01-10T09:00:00Z`), or an interval (`every 10 minutes`). The shortest interval is 1 minute. Put the words of the person, for example "weekdays at 9", in `scheduleText`.
- `prompt`: Required. The full task of each run. The agent sees only this text.
- `agent`: The agent of each run. The default is the default agent. Give `tester` to run the tests again, for example.
- `count` or `until`: When the schedule ends. `count` is the most runs, 1 or more. `until` is an ISO date and time with a time zone. Give one when you know the end. With neither, an interval or a cron schedule fires until you trash it.
- `title`: A short name to show, so that you can find the schedule later.
- `timeZone`: An IANA time zone, for example `Europe/Paris`. The default is the local time zone.
- `notify`: The id of a session that gets the result of each run as mail. When you add a schedule, the default is your session.
- `folder`: The absolute path of the folder that each run starts in. Give your working folder when the check reads its files. With no `folder`, each run starts in an empty folder that the host makes for the schedule.
- `layer`: `user` (for all projects) or `project` (the `.agents` folder of this project). The default is `user`. A schedule of the project layer starts in its project folder, and it takes no `folder`.

The answer is the new schedule. Read `schedule`, the normal form of the schedule, and `nextFiring`. A refused add gives the error `SCHEDULE_EXISTS` or `INVALID_SCHEDULE`.

## Write the prompt

Each run is a new agent run, and its result comes back to you. So put the check and the condition in the prompt:

- The check to do, for example "Read the CI status of pull request 42."
- What to report: "When the run is finished, report DONE and the result. Otherwise, report the current state in one line."

No person watches a run, and a run cannot ask a question. Write the prompt so that the agent can finish with no answer from a person.

## Choose the interval

- Fit the interval to how fast the thing changes. For a nightly job, fire daily.
- The shortest interval is 1 minute.
- A firing that is due while the previous run still works is skipped. The firings that are missed while the host is not running or the Mac sleeps run one time.

## Manage the schedules

- Trash the schedule as soon as the condition that you wait for is met:

  ```graphql
  mutation { schedules { trash(input: { id: "ci-pr-42" }) { id trashID } } }
  ```

- `restore(input: { id })` puts a schedule from the Trash back. Its firings of the time in the Trash do not run.
- `list` gives one page of the schedules, 10 by default. Give `first` for the size of the page, and give the `nextCursor` of a page as `after` to get the next page. `filter: "is:trashed"` lists the Trash.
- `show(id:)` gives one schedule: its `state`, `nextFiring`, `lastFiring`, `lastResult`, `runCount`, `skippedCount`, and `missedCount`.
- To pause a schedule, give `update(input: { id: "ci-pr-42", enabled: false }) { id enabled }`. Give `enabled: true` to let it fire again. An ended schedule cannot be enabled: change its `until`, `count`, or `schedule`.
- `start(input: { id: "ci-pr-42" }) { id liveRunId lastResult }` runs a schedule one time now, also when it is paused. The schedule does not move. A schedule that ended, a schedule whose run still works, and a schedule of another Mac start nothing.

The `state` of a schedule on this Mac is `ACTIVE`, `PAUSED`, `ENDED`, `UNASSIGNED`, or `OTHER_MACHINE`. A schedule ends when its `until`, its `count`, or its one date and time is past.

## Where a schedule lives

A schedule is a file in the user layer or the project layer, not a part of your session. This Mac fires it, also after a restart. Trash it when you are done.
