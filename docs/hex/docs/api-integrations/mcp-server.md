On this page

# Hex MCP Server

Connect AI assistants to Hex through the Model Context Protocol (MCP).

info

* Hex MCP server works with Claude (Desktop, Code), Cursor, ChatGPT, Codex, and Glean, as well as most standard MCP clients.
* Users with the Viewer [workspace role](/docs/collaborate/sharing-and-permissions/roles) or higher can connect to the Hex MCP server. User [roles](#capability-by-role) determine what an agent can do on their behalf via the Hex MCP server.
* The Hex MCP server is a core part of [Hex 4.0](/docs/hex-4-0) (beta), and most of this page describes working with 4.0 projects. See [Classic Hex projects](#classic-hex-projects) for information on the Hex MCP server for classic projects.
* Hex MCP actions that use the Hex agent or other credit-consuming AI features are subject to the same [credit usage](/docs/administration/credits) as in Hex.

## Overview[​](#overview "Direct link to Overview")

The Model Context Protocol (MCP) allows AI applications to securely connect to external data sources and tools. The Hex MCP server enables AI agents to interact directly with your Hex workspace. Through the MCP server, AI agents can search existing work, access your Hex context and Knowledge, run full analyses, and build Hex apps without leaving the agent you already use.

Using the MCP, external agents can:

* **Use your [workspace context](/docs/agent-management/context-management)**, including workspace guides, semantic models, table schemas, and existing projects
* **Find existing work** by searching the projects and apps in your workspace
* **Ask the Hex agent** questions about your data, or have your agent run its own analyses
* **Build projects** on your workspace's [data connections](/docs/connect-to-data/data-connections/introduction)
* **Inspect the results** by tracing a chart or metric back to the underlying queries, calculations, and data sources, directly in supported MCP clients
* **Check their work** by running queries and previewing the app before it's shared
* **Publish apps** that others open in Hex, with your workspace's permissions

Example prompts:

* **Bring existing work into Hex**, such as rebuilding a dashboard created in Claude as a Hex project
* **Put data behind a decision:** “Here’s our expansion plan. Use Hex to check which customer segments have the strongest growth and retention.”
* **Go from answer to app:** “Why did revenue drop last quarter? Break it down by segment, then build a Hex app so the team can explore the drivers.”
* **Give your prototype real data:** “Rebuild this customer-health dashboard in Hex using our actual usage and revenue data.”

## Capability by role[​](#capability-by-role "Direct link to Capability by role")

A user's workspace role determines what an agent can do on their behalf through the Hex MCP server.

| Role | Supported capabilities |
| --- | --- |
| Admin, Manager, Editor | Search projects and workspace context, ask the Hex agent questions or have your agent run its own analyses. Create, edit, run, and publish projects. See interactive app previews in supported clients. |
| Explorer | Search projects and workspace context, ask the Hex agent questions or have your agent run its own analyses, and edit 4.0 projects where you have **Can Edit** or **Full Access**. Workspace admins can also allow Explorers to create apps and choose whether they need approval to publish. |
| Viewer | View published apps shared with you, with the same data and project permissions you have in Hex. Viewers can't search the workspace, ask the Hex agent, or create/edit projects. |

tip

MCP access is not governed by the workspace [API access](/docs/administration/workspace_settings/workspace-security#enable-api-access) setting, which only affects personal access tokens. Turning off API access for the workspace, or revoking it for an individual user, does not disable MCP access. To revoke all of a user's access, [deactivate the user](/docs/administration/workspace_settings/overview#deactivate-users).

## Project permissions[​](#project-permissions "Direct link to Project permissions")

Workspace roles determine the overall actions a user can take in Hex. Individual [project permissions](/docs/collaborate/sharing-and-permissions/project-sharing#project-permissions) determine the specific actions they can take on a given project. The Hex MCP server enforces both.

An agent can read a published project's data or underlying code depending on the user's access. Editing a project requires **Can Edit** or **Full Access** on that project.

info

This applies to workspace Admins as well. The Admin role does not grant edit access to every project in the workspace, so an agent connected as an Admin can still be refused an edit on a project that has not been shared with them.

## Data connection access[​](#data-connection-access "Direct link to Data connection access")

When you ask the Hex agent a question through the MCP server, it behaves the same as [asking in Hex](/docs/explore-data/threads#data-sources): the agent automatically selects among the data connections the user has access to. If your workspace has a [default data connection](/tutorials/ai-best-practices/setup-for-ai-agents#setup-the-default-data-connection), the agent searches that connection first.

Admins can mark data connections as **Sensitive** so the Hex agent treats them carefully in work started from external integrations, including the Hex MCP server and [Hex Agent in Slack](/docs/share-insights/hex-agent-in-slack). Mark connections under **Settings** → **Integrations** → **Configure sensitive data connections for external integrations**, or on each connection's **Access** tab under **Settings** → **Data sources**.

The MCP server does not query sensitive connections by default, and cannot read cell outputs from projects that use them. Admins can allow that access with **Allow sensitive data connections in MCP, API, and CLI**. For more information, see [Sensitive data connections for external integrations](/docs/api-integrations/hex-agent-data-connection-access#mcp-api-cli).

For best practices on descriptions, exclusions, and permissions, see [Optimizing your data connections for the Hex Agent](/tutorials/ai-best-practices/optimizing-data-connections-for-agents).

## Classic Hex projects[​](#classic-hex-projects "Direct link to Classic Hex projects")

If Hex 4.0 is your default, external agents can still edit and run existing classic projects, but new projects created through the MCP will use 4.0. Classic notebook tools are unavailable in workspaces that have disabled classic Hex.

### Capabilities by role[​](#capabilities-by-role "Direct link to Capabilities by role")

| Role | Supported capabilities |
| --- | --- |
| Admin, Manager, Editor | Search projects and ask the Hex agent questions in Threads. Create classic projects, add and edit SQL, Python, and Markdown cells, run cells or the whole notebook, and read SQL results and chart images. Publishing Hex apps isn't supported — this must be done via the Hex UI. |
| Explorer | Search projects and ask the Hex agent questions in Threads. Explorers can't create or edit classic projects. |
| Viewer | No classic project access through the Hex MCP server. |

### Limitations in classic Hex[​](#limitations-in-classic-hex "Direct link to Limitations in classic Hex")

* **Publishing:** agents can't publish classic apps. Agent edits apply to the project's draft notebook and don't change the published app. Publish the project via the Hex UI.
* **Supported cell types:** agents can create and edit SQL, Python, and Markdown cells. They can see other cell types, such as charts and inputs, but can't read or change their configuration.
* **Sections:** agents can add a cell to a section, but can't tell which existing cells are inside which section.
* **Cell labels:** a cell's label can't be changed after the cell is created.
* **Results:** agents read a preview of a SQL cell's results, limited to a set number of rows. Chart images are only available for chart cells that have run without errors.

### Ask the Hex agent from Claude (classic Hex)[​](#ask-the-hex-agent-from-claude-classic-hex "Direct link to Ask the Hex agent from Claude (classic Hex)")

In classic Hex, you can ask open-ended data questions in Claude, and the Hex Connector kicks off a Thread to answer. An interactive widget shows the Thread's "thinking" steps so you can follow along in real time without leaving Claude.

tip

You can select each "thinking" block in the widget to understand what specific actions the Threads agent took to answer your question.

The Hex Connector continually checks Thread progress and keeps you updated. If the Threads agent creates charts or tables, the Hex Connector surfaces these as a carousel in an interactive widget.

Once the Thread finishes, Claude summarizes key findings and provides a link to the Thread in your Hex workspace.

info

Interactive widgets created by the Hex Connector in a Claude chat, including thinking blocks and chart carousels, expire after 24 hours. These widgets apply to classic Threads and aren't rendered for 4.0 agent work today.

## Configure the Hex MCP Server[​](#configure-the-hex-mcp-server "Direct link to Configure the Hex MCP Server")

### Connect Hex to Claude[​](#connect-hex-to-claude "Direct link to Connect Hex to Claude")

info

Claude owners (on Claude Teams or Enterprise plans) or users (on a Claude Individual plan) can configure the [Hex Connector](https://claude.com/connectors/hex) for their workspace.

#### Add the Hex Connector in Claude[​](#add-the-hex-connector-in-claude "Direct link to Add the Hex Connector in Claude")

1. In Claude, go to **Settings → Connectors → Browse Connectors** and search for "Hex".

2. Add the connector to your team.

3. Set the server URL to `https://app.hex.tech/mcp` and click "Continue".

tip

For single-tenant, EU multi-tenant, or HIPAA multi-tenant customers, replace `app.hex.tech` with your custom Hex URL (e.g., `your-company.hex.tech`, `eu.hex.tech`, `hc.hex.tech`).

info

If you want to connect to multiple workspaces that have different URLs (e.g., `app.hex.tech` vs. `eu.hex.tech`), you can configure additional [custom Claude connectors](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

#### Use Hex in Claude[​](#use-hex-in-claude "Direct link to Use Hex in Claude")

Once the Hex Connector is [added](#connect-hex-to-claude) by a Claude workspace owner, users can enable it by navigating to **Settings → Connectors** and clicking **Connect** next to the Hex Connector.

Once you open a new chat, ensure that the Hex Connector is toggled on via the **+** icon in the bottom left:

#### Search for projects in Claude[​](#search-for-projects-in-claude "Direct link to Search for projects in Claude")

You can use the Hex Connector to search for relevant projects in your Hex workspace. Claude will return visual project cards that display the project title, description, and other information, including a link to the project in your Hex workspace.

#### Build and preview a 4.0 app in Claude[​](#build-and-preview-a-40-app-in-claude "Direct link to Build and preview a 4.0 app in Claude")

Ask Claude to build a Hex app on your workspace data — for example, “Build a Hex app that tracks weekly active users by plan tier.” Claude uses the Hex MCP tools to create a 4.0 project, run queries, and show an interactive preview in the chat so you can explore charts and filters without leaving Claude. When you're ready, ask Claude to publish the app so others can open it in Hex.

To edit an existing project, share its link and ask for changes. For classic Thread thinking widgets and chart carousels in Claude, see [Ask the Hex agent from Claude (classic Hex)](#ask-the-hex-agent-from-claude-classic-hex).

### Connect Hex to Cursor[​](#connect-hex-to-cursor "Direct link to Connect Hex to Cursor")

Cursor supports Hex through the official [Hex plugin](https://cursor.com/marketplace/hex) in the Cursor Marketplace. The Hex plugin connects to `https://app.hex.tech/mcp` by default. If your workspace uses a custom URL, open **Plugins** in the Cursor dashboard, find **Hex**, and select **Configure**. Set **Hex MCP URL** to your workspace's MCP endpoint (for example, `https://eu.hex.tech/mcp`) before connecting.

#### Install the Hex plugin in Cursor[​](#install-the-hex-plugin-in-cursor "Direct link to Install the Hex plugin in Cursor")

1. In Cursor chat, run `/add-plugin hex`, or install from the [Cursor Marketplace](https://cursor.com/marketplace/hex).
2. If your workspace uses a custom Hex URL, configure **Hex MCP URL** as described above before connecting.
3. Complete the OAuth flow to authorize access to your Hex workspace (and specify a workspace if you have access to multiple).

#### Connect via remote MCP[​](#connect-via-remote-mcp "Direct link to Connect via remote MCP")

You can also add Hex as a remote MCP server under **Settings → Cursor Settings → Tools & MCP**, or edit your `~/.cursor/mcp.json` file:

```
{



"mcpServers": {



"hex": {



"url": "https://app.hex.tech/mcp"



}



}



}
```

tip

Replace `app.hex.tech` with your custom Hex URL (e.g., `your-company.hex.tech`, `eu.hex.tech`, `hc.hex.tech`).

After adding the MCP server, go back to the **Settings** page and select **Connect** to start the OAuth flow. You will be redirected back to our external authentication provider to approve the connection (and specify a workspace if you have access to multiple).

When successfully connected, you should see the connected Hex MCP server and can configure tool permissions under **Tools & MCP**.

#### Use Hex in Cursor[​](#use-hex-in-cursor "Direct link to Use Hex in Cursor")

After installation, start a new chat and ask Cursor to analyze data in Hex, or type `@` to invoke the Hex plugin or one of its bundled skills. You can search for projects, ask the Hex agent questions, run analyses, and [build and publish projects](#building-and-publishing-a-project). Users with the Editor role or above can also work through the bundled [Hex CLI](/docs/api-integrations/cli) integration.

### Connect Hex to ChatGPT[​](#connect-hex-to-chatgpt "Direct link to Connect Hex to ChatGPT")

info

On ChatGPT Business and Enterprise workspaces, admins may need to enable the Hex app under **Workspace settings → Apps** before users can connect it.

ChatGPT supports Hex through the official [Hex app](https://chatgpt.com/apps) in the ChatGPT Apps directory. The official app connects to `app.hex.tech` and does not let you specify a custom Hex URL (for example, `eu.hex.tech` or a single-tenant domain).

tip

If your Hex workspace uses a custom URL, connect through a custom MCP connector in [ChatGPT Developer Mode](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta/) instead of the official app listing. A workspace admin must enable Developer Mode, then create an app with your Hex MCP server URL (for example, `https://eu.hex.tech/mcp`). Developer Mode is available on Business and Enterprise plans with full MCP support; Plus and Pro users can connect read-only MCP tools.

#### Add the Hex app in ChatGPT[​](#add-the-hex-app-in-chatgpt "Direct link to Add the Hex app in ChatGPT")

1. In ChatGPT, open **Apps** from the sidebar or go to [chatgpt.com/apps](https://chatgpt.com/apps).
2. Search for "Hex" and select the Hex app.
3. Click **Connect** and complete the OAuth flow to authorize access to your Hex workspace (and specify a workspace if you have access to multiple).

#### Use Hex in ChatGPT[​](#use-hex-in-chatgpt "Direct link to Use Hex in ChatGPT")

Once connected, start a new chat and enable the Hex app from the **+** (Tools) menu, or mention `@Hex` in your prompt to invoke it. You can search for projects, ask the Hex agent questions, run analyses, and [build and publish projects](#building-and-publishing-a-project) from your ChatGPT conversation.

### Connect Hex to Codex[​](#connect-hex-to-codex "Direct link to Connect Hex to Codex")

info

On ChatGPT Business and Enterprise workspaces, admins may need to enable the Hex app under **Workspace settings → Apps** before users can install the [Hex plugin](https://developers.openai.com/codex/plugins) in Codex. See [Plugins in Codex](https://help.openai.com/en/articles/20001256-plugins-in-codex) for admin setup details.

#### Install the Hex plugin in Codex[​](#install-the-hex-plugin-in-codex "Direct link to Install the Hex plugin in Codex")

1. In the Codex app, open **Plugins** and search for "Hex".
2. Next to the Hex plugin, select **Connect**.
3. When prompted, connect the bundled Hex app and complete the OAuth flow to authorize access to your Hex workspace.

#### Use Hex in Codex[​](#use-hex-in-codex "Direct link to Use Hex in Codex")

After installation, start a new chat and ask Codex to analyze data in Hex, or type `@` to invoke the Hex plugin or one of its bundled skills. You can search for projects, ask the Hex agent questions, run analyses, and [build and publish projects](#building-and-publishing-a-project). Users with the Editor role or above can also work through the bundled [Hex CLI](/docs/api-integrations/cli) integration.

### Connect Hex to Glean[​](#connect-hex-to-glean "Direct link to Connect Hex to Glean")

info

A Glean admin must configure the Hex MCP server in the [Glean Admin Console](https://docs.glean.com/administration/actions/connect-remote-mcp-servers-to-glean) before users can access Hex from Glean Assistant or Glean Agents.

[Glean](https://docs.glean.com/administration/actions/connect-remote-mcp-servers-to-glean) acts as an MCP host, letting admins connect remote MCP servers so users can invoke Hex tools from Glean Assistant and Glean Agents.

#### Add the Hex MCP server in Glean[​](#add-the-hex-mcp-server-in-glean "Direct link to Add the Hex MCP server in Glean")

1. In Glean, open the **Admin Console** and go to **Platform → Actions**.
2. Click **Add**, then either select Hex from the **MCP servers** templates under **Add pre-set actions**, or choose **Import tools from MCP server** to configure it manually:
   * **MCP server URL**: `https://app.hex.tech/mcp`
   * **Transport type**: Streaming HTTP
   * **Authentication method**: OAuth User
3. Click **Connect to server** and complete the OAuth flow.
4. Click **Edit settings** to enable the Hex tools you want to expose in **Glean Assistant** and/or **Agents**, then click **Save**.

tip

For single-tenant, EU multi-tenant, or HIPAA multi-tenant customers, replace `app.hex.tech` with your custom Hex URL (e.g., `your-company.hex.tech`, `eu.hex.tech`, `hc.hex.tech`).

#### Use Hex in Glean[​](#use-hex-in-glean "Direct link to Use Hex in Glean")

Once the MCP action pack is published, users can ask data questions or search for projects in Glean Assistant, or add Hex tools to agent workflows in Agent Builder. On first use, each user completes the OAuth flow to connect their Hex workspace.

### Connect Hex to Figma[​](#connect-hex-to-figma "Direct link to Connect Hex to Figma")

#### Add the Hex Connector in Figma[​](#add-the-hex-connector-in-figma "Direct link to Add the Hex Connector in Figma")

When using the Figma Design Agent, add Hex as a connector — this will prompt you to authenticate. More details can be found in Figma's docs [here](https://help.figma.com/hc/en-us/articles/35440096186007-Use-verified-partner-MCP-connectors-with-the-Figma-agent-and-Figma-Make#h_01KAC4Y0E71YB3NMHJJ9HH4PZ8).

tip

The Hex connector currently only connects to `app.hex.tech`. For single-tenant, EU multi-tenant, or HIPAA multi-tenant customers, ask a Figma Admin to create a custom MCP connector using the URL for your MCP server, e.g. `https://eu.hex.tech/mcp`.

#### Use Hex in Figma[​](#use-hex-in-figma "Direct link to Use Hex in Figma")

To use the connector in chat, call it by @ mentioning Hex, as shown below.

### Connect Hex to other MCP clients[​](#connect-hex-to-other-mcp-clients "Direct link to Connect Hex to other MCP clients")

The Hex MCP server can be used in any MCP client that supports custom connectors, including internal tools or other tools for which a native integration is not yet available.

To connect to another MCP client, open your configuration file and add the Hex MCP server configuration:

```
{



"mcpServers": {



"hex": {



"url": "https://app.hex.tech/mcp"



}



}



}
```

tip

For single-tenant, EU multi-tenant, or HIPAA multi-tenant customers, replace `app.hex.tech` with your custom Hex URL (e.g., `your-company.hex.tech`, `eu.hex.tech`, `hc.hex.tech`).

After you've added the MCP server to your application, restart the application to apply the configuration. Then, when you first interact with Hex through the MCP, you'll be prompted to authenticate through our external authentication provider.

## Example workflows[​](#example-workflows "Direct link to Example workflows")

### Asking a data question[​](#asking-a-data-question "Direct link to Asking a data question")

```
What were our top-selling products last quarter?
```

1. The agent gathers context. It uses the Hex MCP tools to search your workspace for relevant guides, semantic models, tables, and existing projects, so it can use your team's definition of "top-selling."
2. The agent runs its own analysis. It queries the data connections you have access to and reviews the results.
3. You get an answer. The agent summarizes the findings in your chat, including how it defined "top-selling" and which data it used.
4. Ask a follow-up. Ask something like "Can you break that down by sales channel?" and the agent runs further queries, building on the conversation so far. To share the analysis with your team, ask the agent to [build it into a Hex project](#building-and-publishing-a-project).

tip

To have the Hex agent do the analysis instead, ask for it by name: "Ask the Hex agent what our top-selling products were last quarter." Your agent passes the question to the Hex agent, then returns its findings.

### Finding and exploring projects[​](#finding-and-exploring-projects "Direct link to Finding and exploring projects")

```
Do we have any projects about customer segmentation?
```

1. The agent searches your workspace for projects and apps that match your request. Results only include projects you have access to.
2. You get a list of matches with titles, descriptions, and links to open each project in Hex.
3. Go deeper. Ask a question about what you found, and the agent will run [additional analysis](#asking-a-data-question) to answer it.

### Building and publishing a project[​](#building-and-publishing-a-project "Direct link to Building and publishing a project")

```
Build me a Hex 4.0 project that tracks weekly active users by plan tier.
```

tip

During the Hex 4.0 beta period, you will need to explicitly prompt your external agent to use “4.0 project tools” in order to have the agent create a 4.0 project.

1. The agent gathers context. It looks for relevant workspace guides, semantic models, tables, and existing projects, so it builds on your team's definitions instead of guessing.
2. The agent builds a 4.0 project. It writes the queries and logic on your workspace's data connections, then lays out the app with charts, tables, and filters.
3. The agent checks its work. It runs the queries, reviews the results, and previews the app, fixing any errors it finds before showing you anything.
4. You review the app. Supported clients, like Claude, show an interactive preview in the chat. Every client gets a link to open the project in Hex, where you can see how each number was calculated.
5. Iterate. Ask for changes, like "Add a filter for region" or "Shorten the product names." The agent updates the same project.
6. Publish. When you're ready, ask the agent to publish the app. Others open it in Hex, with your workspace's permissions.

tip

To edit an existing 4.0 project, share its link with the agent. The agent reads the project's current state before making changes.

### Bring existing work into Hex[​](#bring-existing-work-into-hex "Direct link to Bring existing work into Hex")

```
Rebuild this customer-health dashboard in Hex using our actual usage and revenue data.
```

1. Share what you've already built, such as a dashboard you prototyped in Claude.
2. The agent maps it to your data. It finds the tables, semantic models, and definitions in your workspace that match the prototype's metrics.
3. The agent rebuilds it as a Hex project, then checks and previews it, as in [Building and publishing a project](#building-and-publishing-a-project).
4. Review and publish the app so your team works from the same governed data.

## Limitations[​](#limitations "Direct link to Limitations")

* **File uploads:** you can't upload files to your MCP conversation and pass them along to Hex.
* **Thread timing:** note that Threads usually take a few minutes to finish. You can only continue a Thread via Hex MCP after an in-progress run completes.

#### On this page

* [Overview](#overview)
* [Capability by role](#capability-by-role)
* [Project permissions](#project-permissions)
* [Data connection access](#data-connection-access)
* [Classic Hex projects](#classic-hex-projects)
  + [Capabilities by role](#capabilities-by-role)
  + [Limitations in classic Hex](#limitations-in-classic-hex)
  + [Ask the Hex agent from Claude (classic Hex)](#ask-the-hex-agent-from-claude-classic-hex)
* [Configure the Hex MCP Server](#configure-the-hex-mcp-server)
  + [Connect Hex to Claude](#connect-hex-to-claude)
  + [Connect Hex to Cursor](#connect-hex-to-cursor)
  + [Connect Hex to ChatGPT](#connect-hex-to-chatgpt)
  + [Connect Hex to Codex](#connect-hex-to-codex)
  + [Connect Hex to Glean](#connect-hex-to-glean)
  + [Connect Hex to Figma](#connect-hex-to-figma)
  + [Connect Hex to other MCP clients](#connect-hex-to-other-mcp-clients)
* [Example workflows](#example-workflows)
  + [Asking a data question](#asking-a-data-question)
  + [Finding and exploring projects](#finding-and-exploring-projects)
  + [Building and publishing a project](#building-and-publishing-a-project)
  + [Bring existing work into Hex](#bring-existing-work-into-hex)
* [Limitations](#limitations)