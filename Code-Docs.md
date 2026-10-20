# Code docs

Keep the technical documentation extracted from your code alongside the Development
it describes. **Code docs** uses one common model for packages, modules, files,
classes, functions, members, parameters, documentation tags and references across
programming languages.

Java and TypeScript extractor output is supported through adapters. PHP, C#,
C++, JavaScript and other extractors can send the same common JSON contract.
There is no separate Drupal module for each language. OpenAPI specifications are
a separate concern; this feature documents declarations and relationships in code.

![PHP, TypeScript and Java documentation sets in a Development](images/screens/codedocs.png)

## How it works

```mermaid
flowchart LR
    C[Source code] --> E[Local extractor]
    E --> J[JSON documentation]
    J --> A[Adapter and common contract]
    A --> S[Immutable snapshot]
    S --> B[Browse symbols and references]
    S --> D[Compare snapshots]
    S --> M[Read through MCP]
```

1. Register a **documentation set** in the Development's **Code docs** tab.
2. Give it a stable identifier, such as `shop-backend`. The extractor sends that
   identifier as its JSON `project`.
3. Run an extractor locally or in CI and publish its JSON through the HTTP API,
   or import a small file from the set's **Import** tab.
4. Studio resolves references inside the snapshot, computes its content hash and
   coverage, and makes the completed snapshot available to people and agents.

Each set represents one codebase and language. It receives a code such as
`DOC-0001`, usable in `[[DOC-0001]]` links and traces. Its identifier and Development
stay fixed after the first snapshot.

## Browsing documentation

The documentation set shows its history, branches, commits and documentation
coverage. Open a snapshot to browse it like an API reference: the units on the left
(packages and their files, or folders and their modules), the open unit on the right.

![A documentation set with two captured versions](images/screens/codedocs-history.png)

![A Java snapshot: the unit tree, coverage by unit and changes since the previous capture](images/screens/codedocs-snapshot.png)

Without a unit open, the snapshot page summarizes:

- what is documented: classes, interfaces, methods, components, hooks… by kind;
- **documentation coverage** per unit, least documented first, and the list of
  undocumented public symbols;
- routes and HTTP calls discovered by the extractor;
- added, removed and changed declarations compared with the preceding capture.

Open a unit to read its documentation and its declarations, each with its
signature, summary and members.

![A Java class with its fields, constructor and methods](images/screens/codedocs-unit.png)

Search finds symbols by name, qualified name or stable key, across all units.

Coverage counts public or exported handwritten API declarations. Generated symbols
and overrides that inherit documentation are excluded. Moving a declaration to
another line does not make it a documentation change.

## Symbol pages and source links

Open a symbol to read its signature, documentation, parameters, documentation tags,
members, what it uses and what uses it. Only the sections that have something to say
are shown.

An override without its own documentation shows the documentation it inherits, with
a link to the declaration it comes from, and its parameters take their descriptions
from there.

![A Java method that inherits its documentation from the interface it implements](images/screens/codedocs-symbol.png)

Link the set to a [Code Source](Code-Source) repository and, when needed, a folder
inside it. **View source** appears when an indexed repository ref matches the documented
commit; it opens the file at the declaration's line.

Language-specific facts remain available in **Extractor details**. Imported
documentation is displayed as text.

## Publishing from scripts or CI

The existing CodeIntel Javadoc and TypeScript extractors can keep producing their
current JSON. Replace the Odoo publishing step with Studio's Python publisher:

```bash
export STUDIO_URL=https://studio.example.com
export STUDIO_USER=docs_publisher
export STUDIO_PASSWORD=...  # inject this from your CI secret store
python3 web/modules/custom/divengine_codedocs/tools/publish.py extracted.json
```

Give the account the **Code docs publisher** role and membership in the Development
it feeds. This role can publish documentation without receiving read or management
access. Remote publishing requires HTTPS.

Large files are uploaded in chunks. Incomplete uploads remain hidden; finalization
requires every declared chunk. Retrying the same chunk with identical content
does not duplicate it. Ready snapshots are immutable.

The result is `imported`, `idempotent` or `unchanged`. Reusing a revision with
different content is refused. Use `--force` to keep unchanged documentation under
a new revision; `--dry-run` only describes the upload.

Custom extractors can emit the [common JSON contract and API](https://github.com/divengine/studio/blob/main/web/modules/custom/divengine_codedocs/README.md).

## Runnable PHP, TypeScript and Java examples

The repository contains a small shop backend and frontend, and scripts that
create real projects in the server workspace:

```bash
cd /path/to/studio
bash scripts/codedocs-demo/refresh.sh
```

The script creates `~/workspace/codedocs-demo/php-shop`, `ts-shop` and `java-shop`,
registers their Git repositories and documentation sets, and imports real extractor
output into **Code Docs Demo - Shop**. Existing workspace projects are preserved.
The PHP example uses reflection over its three trusted classes; the TS example uses
the existing CodeIntel extractor and its own TypeScript compiler; the Java example
(orders, a repository, a service and its implementation) uses CodeIntel's JSON
doclet, so it shows exactly what the Java pipeline publishes.

To capture a second version with documented checkout discounts:

```bash
python3 scripts/codedocs-demo/evolve.py
bash scripts/codedocs-demo/refresh.sh
```

For subsequent changes, edit the workspace projects, commit them, and run
`refresh.sh` again. The script refuses uncommitted changes so documentation
corresponds to the recorded Git revision.

Paths are configurable with `CODEDOCS_DEMO_ROOT`, `CODEINTEL_TS_EXTRACTOR` and
`CODEINTEL_JAVADOC_DOCLET`.
See the [demo instructions](https://github.com/divengine/studio/tree/main/scripts/codedocs-demo)
for requirements, generated files, MCP reads and screenshot capture.

## For AI agents (MCP)

The optional [MCP integration](Connecting-AI-Assistants) exposes seven tools:

| Tool | Purpose |
| --- | --- |
| `codedocs_sets` | List visible documentation sets and latest snapshot IDs. Start here. |
| `codedocs_snapshots` | List ready snapshots of a `project`. |
| `codedocs_units` | Read packages, modules and files. |
| `codedocs_symbols` | Search declarations with `project` and optional `q`. |
| `codedocs_symbol` | Read a symbol by numeric `symbol` ID, including parameters and references. |
| `codedocs_endpoints` | Read routes and HTTP calls found in source. |
| `codedocs_diff` | Compare a `from` snapshot with another snapshot of the same project. |

All tools except `codedocs_sets` take the documentation set identifier as
`project`. Omit `snapshot` to use the latest ready capture. Lists support
`offset`; symbols return 100 records per page and units/endpoints 200.

For example, an assistant can use:

```text
codedocs_sets({})
codedocs_symbols({"project":"demo-shop-php","q":"::total"})
codedocs_symbols({"project":"demo-shop-ts","q":"cartTotal"})
codedocs_endpoints({"project":"demo-shop-ts"})
```

The MCP recipe grants **Read code docs** to the MCP agent role and enables the
plugin. Installing Code Docs into an existing MCP site also adds this integration;
existing authentication and explicit plugin settings are preserved. Add the bot
to each Development it should read. The example script adds it only to the demo
Development. Agents cannot read incomplete uploads or publish through these tools.

## Who can do what

| Permission | Allows |
| --- | --- |
| Read code docs | Browse documentation in visible Developments. |
| Manage code docs | Register documentation sets and import snapshots. |
| Publish code docs | Send snapshots into a Development where the account is a member, owner or responsible. |
| Administer code docs | Delete ready history in visible Developments. |

The Studio recipe grants read access to Content editors and Project Managers,
management access to Studio Managers, and creates the publisher role for CI.
