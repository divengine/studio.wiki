# Discussions & attachments

Every record in Studio (a requirement, a diagram, a Development, a change request, a test
execution, a QA issue, a project, a task, an article…) has a **Discussion**: a place to talk about
it and to attach files. If you've used Odoo, it's the chatter.

![The discussion panel](images/screens/discussion-panel.png)

## Where it is

On wide screens, the discussion sits in a **panel on the right** of the record, and stays in view
while you scroll. On smaller screens it moves below the record.

![Discussion panel](images/screens/thread-panel.png)

## Posting

- Write a message with formatting, links and even `[[CODE]]` links to other records
  (see [Knowledge base](Knowledge-Base#link-any-record-by-its-code-code)).
- Attach files: screenshots, logs, PDFs, spreadsheets, BPMN or PlantUML files, videos…
- A post can be **just files**, no message needed.
- **Reply** to a specific message to keep conversations threaded.
- Edit or delete your own messages.

## Attachments

Above the discussion, **Attachments** lists every file posted on the record, newest first, with
its size, who posted it and when. Click to download.

Files are stored in the **private** file system: only people who can see the record can download
them. A file link shared with someone outside the Development simply won't open for them.

```mermaid
flowchart LR
    U[You] -->|message + files| D[Discussion of REQ-0001]
    D --> A[Attachments list]
    D --> M["[[CODE]] mentions<br/>→ Mentioned in"]
    A -.private download.-> V{Can see REQ-0001?}
    V -- yes --> F[📎 file]
    V -- no --> X[⛔]
```

## Who can do what

| Permission | Allows |
|---|---|
| Access comments | Read discussions (on records you can see). |
| Post comments | Write messages and attach files. |
| Edit own comments | Fix your own messages. |
| Administer comments | Moderate everyone's messages (Studio Manager). |

## Good to know

- Discussions on completed test runs stay open: you can still comment on historical evidence,
  you just can't change it.
- When a new artifact type is created, it gets its discussion automatically.
- Task comments are the same discussion, with attachments too.
