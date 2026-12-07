# Connecting AI assistants (MCP)

Wouldn't it be nice to ask your AI assistant *"which approved requirements of the Billing platform
have no use case yet?"* and get an answer straight from Studio? That's what the optional **MCP**
integration does.

[MCP (Model Context Protocol)](https://modelcontextprotocol.io) is an open standard that lets AI
clients such as Claude Code, Claude Desktop or Cursor talk to external tools. Studio can expose its
artifacts, diagrams and traces through MCP. By default a client only **reads**. A person an
administrator has made an **MCP writer** can also let their client draft records, but no
client ever approves anything: approval stays with people, in Studio.

```mermaid
sequenceDiagram
    actor You
    participant AI as AI client<br/>(Claude Code)
    participant MCP as Studio /mcp/post
    participant API as Studio records
    You->>AI: "List the requirements not yet approved"
    AI->>MCP: tool call + OAuth token (or the bot's token)
    MCP->>API: read as you (or as the mcp_bot account)
    API-->>MCP: records that account may see
    MCP-->>AI: results
    AI-->>You: a friendly answer
```

## Setting it up

1. **Install the MCP recipe** (adds the contributed `mcp`, JSON:API and OAuth modules):

   ```bash
   vendor/bin/drush recipe $PWD/recipes/divengine_studio_mcp
   vendor/bin/drush divengine:mcp-oauth-setup --uri=https://studio.example.com
   ```

   With **OAuth 2.1** (any client, and the only option for claude.ai and ChatGPT) you add
   the server by its URL, `https://studio.example.com/mcp/post`, with no headers. The
   client opens Studio's login and consent page and then acts **as you**, seeing exactly
   what you see. People need the **MCP user** role. That's it: steps 2 and 3 are only
   for the token option.

   > 💡 Because the client acts as whoever authorizes it, authorize it with a personal,
   > everyday account rather than the site administrator. An administrator sees (and, as an
   > MCP writer, could draft) far more than an assistant usually needs.

2. **Optional: a service account with a token**, for clients that accept headers and for
   scripts:

   ```bash
   vendor/bin/drush divengine:mcp-setup --uri=https://studio.example.com
   ```

   This creates the `mcp_bot` user with the `mcp_agent` role, writes a random token to
   `private/divengine-mcp.token` (outside the web root, never stored in configuration), and
   prints the command to register Studio in your client.

3. **Add Studio to your AI client**, e.g. Claude Code:

   ```bash
   claude mcp add --transport http divengine-studio https://studio.example.com/mcp/post \
     --header "Authorization: Basic $(base64 -w0 < private/divengine-mcp.token)"
   ```

## What agents can read

- Artifacts, diagrams and traces through JSON:API.
- **The code** of the Developments the bot belongs to, with the `code_*` tools
  (`code_repositories`, `code_tree`, `code_find_files`, `code_read`, `code_search`). See
  [Code Source](Code-Source#for-ai-agents-mcp).
- **Technical documentation extracted from code**, with the `codedocs_*` tools:
  symbols, parameters, references, HTTP endpoints and snapshot comparisons. See
  [Code docs](Code-Docs#for-ai-agents-mcp).
- **The database schemas** of those Developments, with the `database_*` tools
  (`database_databases`, `database_tables`, `database_table`, `database_findings`,
  `database_changes`). See [Database schemas](Database-Schemas#for-ai-agents-mcp).

## What MCP writers can do

People with the **MCP writer** role, connected with OAuth and the `mcp_write` scope, can
let their client:

- **draft engineering records:** create and revise requirements, decisions and evidence
  with the `engineering_*` tools;
- **register external work:** GitHub issues, pull requests and commits, and link records
  with typed traces;
- **work with content an administrator enabled:** at **Configuration › Web services › MCP
  content**, for example Knowledge Articles, with the `records-write_*` tools. New
  content is created unpublished.

Every write is a revision by that person, with a log line. Clients set **Draft**,
**Proposed** or **Review** at most: approving is a workflow action that people take in
Studio, and MCP never offers it. Nobody is an MCP writer after installing or updating,
and no content type is exposed until an administrator adds it. The details are in
`web/modules/custom/divengine_mcp_write/README.md`.

## Good to know

### Code documentation

Agents can also read extracted technical documentation through the `codedocs_*`
tools: list documentation sets and snapshots, browse units, search symbols, read
parameters and references, list extracted endpoints and compare captures. See
[Code docs](Code-Docs#for-ai-agents-mcp) for the tool names and examples.

Enable the `codedocs` plugin in MCP settings, grant the agent role **Read code docs**
(`use code docs`), and add the bot to the relevant Developments. The current MCP
recipe, Code Docs installation/update and `divengine:mcp-setup` configure the
plugin and role; Development membership remains explicit.

The [PHP/TypeScript example scripts](https://github.com/divengine/studio/tree/main/scripts/codedocs-demo)
populate a neutral shop Development and include `read-mcp.py`, which reads its
documentation through the actual MCP endpoint using the existing private token.

### Access and authentication

- **Reading is the default.** The `mcp_bot` token and ordinary OAuth connections only read.
  Writing needs the MCP writer role *and* a connection made with the write scope.
- **Approvals stay in human hands.** No MCP tool approves, publishes or baselines.
- **It sees what its account sees.** With OAuth, that's you. With the token, add the bot as
  a member of the Developments you want to expose, nothing more.
- **Rotate the token** whenever you like: `drush divengine:mcp-setup --regenerate`.
- **Don't want it at all?** Skip the recipe, and remove the libraries with
  `composer remove drupal/mcp drupal/jsonapi_schema drupal/simple_oauth`.
