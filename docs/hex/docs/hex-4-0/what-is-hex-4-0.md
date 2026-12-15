On this page

# What is Hex 4.0?

info

* Hex 4.0 is available to all workspaces as a public beta. If you have not signed an order form to use Hex, a workspace **Admin** will need to email [beta@hex.tech](mailto:beta@hex.tech) to receive access.
* Some features from classic projects aren't yet supported. See [Limitations](#limitations) below.
* Users need an **Editor** role or higher to create 4.0 projects during the beta period.

Hex 4.0 is the next major version of Hex, built to embrace AI agents and code, with the context and controls necessary to make it work for your company at scale. With 4.0, it’s easier than ever to ask questions using Hex’s UI or via external agents, then publish and share your work securely. We've built a new, first-class UI purpose-built for reviewing agent-generated code, so users can understand how results were derived and know whether to trust outputs. 4.0 projects run on an all-new execution engine, so apps load and respond faster, which also lays the foundation for new exciting workflows that weren’t possible before. Read more about [the vision behind 4.0 in our blog](https://hex.tech/blog/introducing-hex-4-0/), or keep reading to see how 4.0 projects work.

Under the hood, 4.0 projects are defined entirely by code. The code lives in a file directory, which both the Hex agent and external agents read from and write to. You don't need to interface with these files of code to use 4.0 projects - we've built a beautiful UI to help you understand and update the logic the agent generates. See [Projects in Hex 4.0](/docs/hex-4-0/projects-in-hex-4-0) to learn how to build, review, and edit a 4.0 project.

## Choose who starts defaulting to 4.0 projects[​](#choose-who-starts-defaulting-to-40-projects "Direct link to Choose who starts defaulting to 4.0 projects")

info

Users need the **Admin** or **Manager** role to see and change this setting.

Choose the users whose new projects are 4.0 projects by default, so you can roll out the new experience one team at a time. Head to **Settings** -> **Hex 4.0 Rollout** and add the users or groups whose new projects should use Hex 4.0 by default, or turn on **All users** to roll out to everyone.

This is a temporary setting. It will be removed once Hex starts defaulting all users' new projects to 4.0 projects.

* **Opted-in users:** Their new projects default to Hex 4.0. They can still create and work in 3.0 projects.
* **All other users:** Their new projects continue to default to Hex 3.0. They can still create and work in 4.0 projects.
* **In Slack:** Opted-in users also get 4.0 when they @Hex.

All existing 3.0 projects are unaffected by this setting. They continue to run, render, and be editable by all users, regardless of whether those users are opted in to 4.0 as their new default.

## Work with external agents via the MCP[​](#work-with-external-agents-via-the-mcp "Direct link to Work with external agents via the MCP")

Connect your preferred external agent of choice to Hex through the [Hex MCP server](/docs/api-integrations/mcp-server#configure-the-hex-mcp-server) to create, edit, and publish 4.0 projects.

info

**What about the CLI?** 4.0 support for the CLI is in progress and coming soon! In the meantime, we encourage you to try the MCP; creating, editing, and publishing projects are all now possible via the MCP.

Using the MCP, external agents can:

* **Use your workspace context**, including workspace guides, semantic models, table schemas, and existing projects
* **Build 4.0 projects** on your workspace's [data connections](/docs/connect-to-data/data-connections/introduction)
* **Check their work** by running queries and previewing the app before it's shared
* **Publish apps** that others open in Hex, with your workspace's permissions
* **Bring existing work into Hex**, such as rebuilding a dashboard created in Claude as a 4.0 project
* **Put data behind a decision:** “Here’s our expansion plan. Use Hex to check which customer segments have the strongest growth and retention.”
* **Go from answer to app:** “Why did revenue drop last quarter? Break it down by segment, then build a Hex app so the team can explore the drivers.”
* **Give your prototype real data:** “Rebuild this customer-health dashboard in Hex using our actual usage and revenue data.”

tip

During the beta period, you will need to explicitly prompt your external agent to use “4.0 project tools” in order to have the agent create a 4.0 project.

Here are some tips for using the MCP with some popular external agents:

#### Claude[​](#claude "Direct link to Claude")

The plugin may need to be refreshed in order for it to be able to pull in the new MCP tools:

1. In the sidebar, click `Customize`
2. Go to the `Connectors` tab
3. Find and click the Hex connector
4. Use the triple dot dropdown menu in the top right to click `Refresh tools list`

#### Codex[​](#codex "Direct link to Codex")

Because Codex bundles their plugins as static snapshots of MCP tools, the best way to use the MCP with Codex is not through the plugin (or you may be using outdated tools). Instead you should instruct the agent to do the following:

`Install the Hex MCP server at this URL: https://app.hex.tech/mcp`

## Limitations[​](#limitations "Direct link to Limitations")

While 4.0 is in beta, some features from classic projects aren't available yet. The [beta roadmap](https://learn.hex.tech/docs/hex-4-0/beta-roadmap) is a preview of that parity work.

info

4.0 projects do not yet support [**App only**](/docs/collaborate/sharing-and-permissions/project-sharing#can-view-app) access. Only share projects with viewers who are permitted to access the underlying code and data, including intermediate results not shown in the app.

#### On this page

* [Choose who starts defaulting to 4.0 projects](#choose-who-starts-defaulting-to-40-projects)
* [Work with external agents via the MCP](#work-with-external-agents-via-the-mcp)
  + [Claude](#claude)
  + [Codex](#codex)
* [Limitations](#limitations)