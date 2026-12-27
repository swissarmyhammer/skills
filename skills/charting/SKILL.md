---
name: charting
description: Use to show data as a chart in the answer. Use when the user asks for a chart, graph, plot, histogram or heatmap, or asks how numbers change over time, compare or spread.
user-invocable: false
license: MIT OR Apache-2.0
---

# Charting

To show a chart, write a fenced block with the language `vega-lite` in your answer. The app draws it in place of the block. Do not run code to make a picture, and do not write a chart to a file.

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

## When to make a chart

- Make a chart when the user asks for one, or when the shape of the numbers is the answer.
- If the user did not ask for a chart and there are three numbers or fewer, write a sentence. For exact values, write a table.
- Make one chart for one question.
- Tell the result in one sentence before the chart. Do not list the numbers of the chart again.

## Data

- **Few rows:** write them in `data.values`. Use only numbers that you got from the user, a file or a tool. Do not make up numbers.
- **A file:** give its path, and do not copy its rows: `"data": {"url": "sales.csv"}`. The app reads CSV, TSV and JSON files. A JSON file is a list of objects.
- Read the first lines of a file before you chart it. Use the exact names of its columns.
- Write a date as `2026-01-31`, and a time as `2026-01-31T14:30`.

## Choose the chart

| To show | Mark | Encoding |
| --- | --- | --- |
| A change over time | `line` | x: the date, y: the number |
| Parts of a total over time | `area` | x: the date, y: the number, color: the part |
| A comparison | `bar` | x: the category, y: the number |
| Long names, or a ranking | `bar` | y: the category with `"sort": "-x"`, x: the number |
| Groups side by side | `bar` | x: the category, y: the number, xOffset and color: the group |
| How values spread | `bar` | x: the number with `"bin": true`, y: `{"aggregate": "count"}` |
| Two numbers together | `point` | x and y: the numbers |
| Two categories and a number | `rect` | x and y: the categories, color: the number |
| Parts of one total, five or fewer | `arc` | theta: the number, color: the part |
| A limit or a target | `rule` in a `layer` | y: `{"datum": 200}` |

## The app does the arithmetic

Do not add up or group rows yourself.

- **Total or average of each group:** `"aggregate"` with `sum`, `mean`, `median`, `min`, `max` or `count`.
- **Group dates:** `"timeUnit"` with `year`, `yearquarter`, `yearmonth`, `yearweek` or `yearmonthdate`. For a part that comes again, use `month`, `day` (the day of the week) or `hours`.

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
- `transform`, `facet`, `row`, `column`, `repeat`, `concat`, `params`, maps and box plots are not drawn. To filter or join rows, write a small CSV file first, then chart that file.
- Write valid JSON with no comments. Put one chart in one block.
- Do not use Mermaid for a chart of numbers.
