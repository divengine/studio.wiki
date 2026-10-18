# A tour of the workspace

Let's take a walk around. Studio has two faces:

- **The workspace**: the blue sidebar you see after logging in. This is where people do their
  daily work: requirements, diagrams, developments, tests.
- **Configuration**: Drupal's admin area (the *Manage* toolbar at the top and the
  **Configuration** link in the sidebar). This is where administrators tune lifecycles, roles,
  process definitions and so on. Most people never need to go there.

![My work](images/screens/my-work.png)

## The sidebar

| Link | What you'll find |
|---|---|
| **My work** | Your open activities, the iterations in progress and the change requests waiting for a decision. Your daily home page. |
| **My tasks** | The open tasks assigned to you, overdue ones first, and the ones you reported. |
| **My timesheets** | Your week of time, task by task, in a grid. |
| **My test runs** | The test runs assigned to you, and the QA issues assigned to you. Testers live here. |
| **Developments** | The projects (we call them *Developments*) you're part of. |
| **Code** | The Git repositories of your Developments: browse branches and files. |
| **Databases** | The database schemas of your Developments: explorer, tables, evolution. |
| **Knowledge** | Articles: general knowledge and the documentation of each Development. |
| **Projects** | Your projects and subprojects, as a tree, each with its board. |
| **Timesheet report** | Time over a period, by person, project or task. |
| **QA dashboard** | Numbers, charts and gaps across all test activity (QA Leads and Managers). |
| **Quality** | Every test plan you can see. |
| **QA issues** | Bugs found by testing, open ones first. |
| **Artifacts** | All requirements, use cases, rules, decisions… filterable by type. |
| **Diagrams** | Your BPMN and UML diagrams. |
| **Traceability** | Every trace between records, with filters. |
| **Configuration** | Settings for administrators. |

You only see what your role allows. A tester, for example, won't see the QA dashboard, and nobody
sees the records of a Development they're not a member of.

Each entry has its own icon, so the sidebar is easy to scan.

## Anatomy of a record page

Almost every page in Studio follows the same layout, so once you've read one, you've read them
all:

![A Development overview](images/screens/development-overview.png)

```mermaid
flowchart TB
    T["<b>Title</b> and tabs<br/>(View, Edit, Revisions, sections…)"]
    S["<b>Status bar</b><br/>code · state badge · key facts · action buttons"]
    C["<b>Cards</b><br/>the numbers that matter right now"]
    X["<b>Sections</b><br/>tables of related records, each with its own actions"]
    R["<b>Traces</b> and <b>Activity</b><br/>connections and history"]
    T --> S --> C --> X --> R
```

1. **The status bar** shows the record's code (like `DEV-0001` or `TC-0007`), its current state as a
   coloured badge, a few key facts, and the buttons for what you can do *now*. Buttons appear only
   when the action makes sense: you won't see *Close* on something that's still a draft.
2. **Cards** summarise the situation: readiness, next milestone, pass rate…
3. **Sections** list related records with their own actions (*Add suite*, *Report QA issue*…).
4. **Traces** show how the record connects to everything else, and **Mentioned in** lists the texts
   that link to it.
5. **Discussion** (on the right, on wide screens): messages and attachments. See
   [Discussions & attachments](Discussions-and-Attachments).

## Codes everywhere

Records get short, human-friendly codes automatically, so you can mention them in a meeting or a
chat without ambiguity:

| Prefix | Record |
|---|---|
| `DEV-` | Development |
| `REQ-`, `UC-`, `BR-`… | Artifacts (per type) |
| `CR-` | Change request |
| `BILL-0001`… | Tasks, prefixed with their project's key |
| `TP-`, `TS-`, `TC-` | Test plan, suite, case |
| `RUN-` | Test run |
| `QI-` | QA issue |

## A typical week in Studio

```mermaid
journey
    title A week on the "Billing platform" Development
    section Monday
      Check My work: 5: Analyst
      Approve two requirements: 4: Analyst
    section Tuesday
      Draw the claim intake process: 5: Designer
      Trace use case to requirement: 4: Designer
    section Wednesday
      Create a test run for the iteration: 4: QA Lead
      Execute the run, attach evidence: 3: Tester
    section Thursday
      Report a QA issue from a failed step: 4: Tester
      Submit a change request: 3: Analyst
    section Friday
      Check readiness for the milestone: 5: Project manager
      Record a baseline: 5: Project manager
```

Now that you know your way around, let's look at the building blocks, starting with
**[Artifacts](Artifacts)**.
