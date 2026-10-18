# Dashboard & reports

QA Leads and Managers get a **QA dashboard** that answers "how is testing going?" in one screen.

![QA dashboard](images/screens/qa-dashboard.png)

## Filters

Pick a **Development** and/or an **Environment** at the top, or leave both on *All*. Everything on
the page follows the filter, and only counts what you're allowed to see.

## What's on it

| Block | Shows | Click to… |
|---|---|---|
| **KPI cards** | Test plans, suites, cases, steps, runs, executions, pass rate, QA issues | open the matching list |
| **Execution Results** | Doughnut of passed / failed / blocked / skipped / pending, with the pass rate badge | list the executions of that result |
| **Test Stages** | How plans are spread across stages | list those plans |
| **Test Environments** | How plans are spread across environments | list those plans |
| **Test Plans Performance** | Each plan's suites, cases, runs and a pass-rate bar | open the plan |
| **QA Quality & Gaps** | Active plans, runs in progress, cases without steps, untested cases, failed and blocked executions, open issues | list them |
| **Case Priorities** | How many cases per priority | — |
| **Recent Test Executions** | The latest results with tester notes | open the execution |

### How the numbers are computed

```mermaid
flowchart LR
    E[Executions of<br/>non-cancelled runs] --> P["Pass rate =<br/>passed ÷ (passed + failed)"]
    E --> G["Progress =<br/>executed ÷ total"]
```

- **Pass rate** ignores blocked, skipped and pending executions. An in-progress run can show 100%
  while half its cases are still pending, so always look at **progress** too.
- **Cancelled runs** don't count in the metrics (but they do count as runs).

## Reporting

The tabs next to *Dashboard* give you three more views:

- **Execution Reporting**: executions by suite and result, as a bar graph and a pivot table.
  Every number in the pivot is clickable.
- **Test Case Reporting**: cases by suite and status, plus status by priority.
- **Result Corrections**: the audit trail of every corrected result: when, who, which run,
  execution and step, old and new result, and why.

## Printable documents

- **Test Plan Specification** (*Print* on a plan): the plan, its suites, every case with its
  details and steps.
- **Test Run Execution Report** (*Print* on a run): the summary, every execution with its steps
  and results; failures highlighted in red.

Open them and use your browser's **Print → Save as PDF**.
