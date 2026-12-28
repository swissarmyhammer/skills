---
name: charting
description: Use FIRST, before you look for or open the data file, when the user says "chart", "plot", "graph", "draw", "trend", "distribution", "ranking" or "share", or compares groups side by side. The app reads the file and does the sums, so you write no code.
user-invocable: false
license: MIT OR Apache-2.0
compatibility: Requires a host that draws `vega-lite` blocks, such as Testudo. The read of a file uses the group `files` of the `graphql` tool.
---

# Charting

To show a chart, write a fenced block with the language `vega-lite` in your answer. The app draws it in place of the block. Write the block yourself: do not run code to make a picture, and do not write the chart to a file. A chart is one small step. It needs no plan, no task on a board and no agent.

```vega-lite
{
  "title": "Sales by month",
  "data": {"values": [
    {"month": "Jan", "sales": 28},
    {"month": "Feb", "sales": 55},
    {"month": "Mar", "sales": 43},
    {"month": "Apr", "sales": 91}
  ]},
  "mark": "bar",
  "encoding": {
    "x": {"field": "month"},
    "y": {"field": "sales", "type": "quantitative"}
  }
}
```

{% if tools.chart.enabled %}
## The `chart` tool or a block

- **The rows are in a file, or in the result of a tool:** call the `chart` tool with the same spec. For a file, write `"data": {"url": "sales.csv"}`. For the last tool result, write `"data": {"name": "result"}`. The tool shows the chart. If the chart has a problem, the answer tells what to write.
- **The user gave you a few numbers:** write a block.

Show each chart one time. Do not write a block for a chart that the tool shows.
{% endif %}

## When to make a chart

- Make a chart when the user asks for one, or when the shape of the numbers is the answer.
- If the user did not ask for a chart and there are three numbers or fewer, write a sentence. For exact values, write a table.
- Make one chart for one question.
- Write one sentence before the chart that tells what it shows: "This is the revenue of each month."
- The chart is the answer, also to a question such as "Which day has the most?" or "Is there a relation?". Give a number or a winner in words only when you saw it in a result. Do not calculate it.

## Numbers from the user

Write the rows in `data.values`. Use only numbers that you got from the user or a tool. Do not make up numbers.

## Numbers in a file

The app reads the whole file, groups the rows and adds them up. You need only the names of the columns.

1. Read the first lines with the `graphql` tool. The path is relative to the session folder:

```graphql
{ files { show(path: "sales.csv") { text(start: 1, end: 8) } } }
```

2. Write the chart with the path of the file, `"data": {"url": "sales.csv"}`, and the exact names of the columns.

Do not read the rest of the file. Do not group or add up its rows with code. Do not copy its rows into the chart, and do not write a new file. The app does this work faster, and with no wrong sums.

The app reads CSV, TSV and JSON files. A JSON file is a list of objects.

## Choose the chart

| To show | Mark | Encoding |
| --- | --- | --- |
| A change over time | `line` | x: the date, y: the number |
| Parts of a total over time | `area` | x: the date, y: the number, color: the part |
| Shares of a total over time | `area` | the same, and `"stack": "normalize"` in y |
| A comparison | `bar` | x: the category, y: the number |
| A ranking, a top 5, or long names | `bar` | y: the category with `"sort": "-x"`, x: the number |
| Groups side by side | `bar` | x: the category, y: the number, xOffset and color: the group |
| How values spread | `bar` | x: the number with `"bin": true`, y: `{"aggregate": "count"}` |
| Two numbers together | `point` | x and y: the numbers |
| Two categories and a number | `rect` | x and y: the categories, color: the number |
| Parts of one total, five or fewer | `arc` | theta: the number, color: the part |
| Two columns of numbers as two lines | `layer` | one `line` for each column |
| A limit or a target | `rule` in a `layer` | y: `{"datum": 200}` |

## Sums and dates

- **Total or average of each group:** `"aggregate"` with `sum`, `mean`, `median`, `min`, `max` or `count`.
- **Group dates:** `"timeUnit"` with `year`, `yearquarter`, `yearmonth`, `yearweek` or `yearmonthdate`. For a part that comes again, use `month`, `day` (the day of the week) or `hours`.
- Write a date as `2026-01-31`, and a time as `2026-01-31T14:30`.

Minutes for each month and package, from a file:

```vega-lite
{
  "data": {"url": "builds.csv"},
  "mark": "area",
  "encoding": {
    "x": {"field": "date", "timeUnit": "yearmonth"},
    "y": {"field": "minutes", "aggregate": "sum"},
    "color": {"field": "package"}
  }
}
```

A line with a limit:

```vega-lite
{
  "data": {"url": "latency.csv"},
  "layer": [
    {"mark": "line", "encoding": {"x": {"field": "time", "type": "temporal"}, "y": {"field": "ms", "type": "quantitative"}}},
    {"mark": "rule", "encoding": {"y": {"datum": 200}}}
  ]
}
```

## Limits

- Leave out colors, fonts, `width`, `height` and `config`. The app decides them.
- `transform`, `facet`, `row`, `column`, `repeat`, `concat`, `params`, maps and box plots are not drawn.
- If some rows must go away, get the rows that stay with one `runCode`, and write them in `data.values`. A top 5 does not need this: show all categories with `"sort": "-x"`, and the first five bars are the top 5.
- Write valid JSON with no comments. Put one chart in one block.
- Do not use Mermaid for a chart of numbers.
