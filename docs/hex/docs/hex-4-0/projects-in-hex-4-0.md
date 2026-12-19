On this page

# Projects in Hex 4.0

info

* 4.0 projects are part of the [Hex 4.0](/docs/hex-4-0/what-is-hex-4-0) public beta. Users need an **Editor** role or higher to create 4.0 projects during the beta period.

A 4.0 project is defined entirely by code, which both the Hex agent and external agents can read and write, so you can build in Hex or with the agent of your choice. You don't need to read the code yourself: Hex's UI is purpose-built for reviewing agent-generated logic, so you can see how every result was derived and decide whether to trust it.

## How to create a 4.0 project[​](#how-to-create-a-40-project "Direct link to How to create a 4.0 project")

To create a new 4.0 project, select **New 4.0 project** from the **+** menu on the home page. While in the beta stage, users with Editor roles or higher can create 4.0 projects.

Prompt the Hex agent to ask a data question or build an app. You can also start from one of our pre-built templates, such as a dashboard, data story, data explorer, what-if analysis, or slides.

tip

4.0 projects can also be created using an external agent, such as Claude, Codex, and Cursor, connected through the [Hex MCP server](/docs/api-integrations/mcp-server). See [Work with external agents via the MCP](/docs/hex-4-0/what-is-hex-4-0#work-with-external-agents-via-the-mcp).

## Work with the Hex agent[​](#work-with-the-hex-agent "Direct link to Work with the Hex agent")

Use the Hex agent to answer quick questions, perform deep analysis, and create beautiful data apps.

Projects can be edited within Hex's UI using the Hex agent, or via an external agent of choice connected through the Hex MCP server. Both approaches use your workspace's context, including [semantic models](/docs/connect-to-data/semantic-models/intro-to-semantic-models), [endorsed data](/docs/agent-management/context-management/endorsements-in-context-studio), and [workspace guides](/docs/agent-management/context-management/guides).

[](/assets/medias/prompt-in-action-d3132c5ddcd893a570b63fb07de1af0b.mp4)

## Notebook view[​](#notebook-view "Direct link to Notebook view")

The project's Notebook view displays the SQL, Python, and TypeScript logic that underlies a 4.0 project. Users can [manually edit and add cells](#edit-manually) in this view.

[](/assets/medias/4-0-notebook-cells-6281668db7e87df64a2be4d76a40f244.mp4)

## Query semantic models[​](#query-semantic-models "Direct link to Query semantic models")

In Hex 4.0, you can query [semantic models](/docs/connect-to-data/semantic-models/intro-to-semantic-models) using YAML-based semantic queries instead of Explore cells. When you ask the Hex agent a question that your semantic models can answer, it generates a semantic query, which Hex translates into SQL and runs against your data warehouse.

Semantic queries are saved as `.query.yml` files and return tables you can use throughout your project. You can inspect and edit the YAML directly, or let the agent handle it for you.

For example, this query uses the `pizza_bytes` semantic project to calculate total revenue by pizza type, using a measure and dimension defined in the semantic model.

For configuration options and supported syntax, see the [Semantic query reference](/docs/hex-4-0/semantic-models-in-hex-4-0).

## Generative apps[​](#generative-apps "Direct link to Generative apps")

Generative apps in 4.0 Projects give you full control over presentation and styling, while also providing workflows to inspect and understand the logic behind every element.

As with our existing generative apps, you can prompt the main agent for sweeping style changes, use [quick edits](/docs/share-insights/apps/generative-apps#quick-edits) for targeted quick changes, use [chart controls](#edit-manually) for last-mile manual tweaks, and edit text in-place.

Use **Preview** mode to preview any interactivity you've built into your app before publishing.

Prompt the Hex agent to make charts, tables, and anything else visible in the published app downloadable in any file format you specify. Workspace admins can disable this capability via the [Download and copy CSVs from tables](/docs/administration/workspace_settings/workspace-security#download-and-copy-csvs-from-tables) setting.

Once your app is published, use [Tasks](/docs/hex-4-0/tasks-in-hex-4-0) to refresh it on a schedule and notify your team.

## Inspect agent outputs[​](#inspect-agent-outputs "Direct link to Inspect agent outputs")

The **Inspect** view gives you a way to immediately understand the work an agent did to arrive at a given result. Using **Edit** mode, select any element in a generative app and click **Inspect** to get a high-level text summary of the underlying logic, all underlying data sources, and a summarized view of the upstream lineage. Use one click to dig deeper and reveal the exact code used. For the highest level of detail, click through to the Notebook view for a full-screen UI with all the inputs and outputs.

[](/assets/medias/inspect-agent-outputs-aba5ba0482934552431a0ae6c6b17bd3.mp4)

### Use the Graph and Outline views[​](#use-the-graph-and-outline-views "Direct link to Use the Graph and Outline views")

The **Graph** view is accessible from the Notebook in a 4.0 Project. It shows how the cells in a project relate to one another, and offers an easy way to understand the how specific pieces of logic interact and build off of each other. Use the **Lineage** view to focus on a specific subset of related cells.

[](/assets/medias/use-the-graph-view-5c91b24f0012b0f0365e13906de725b9.mp4)

The **Outline** view lists the cells in the Notebook and can be used for quick navigation and organization. Click on a specific cell to focus on it in the UI, and use the **Lineage** view to understand how it interacts with upstream and downstream cells.

[](/assets/medias/use-the-outline-view-a79449b6e2e8eeee749a6982b97757ae.mp4)

## Edit manually[​](#edit-manually "Direct link to Edit manually")

You can make direct edits to the app without prompting the agent with point-and-click chart controls. From the **App** view, select a chart and then select **Style** to open up the style pane. Any chart styling options that are missing can be added by prompting the agent.

[](/assets/medias/manual-chart-controls-27fd58d071cc953afd6c68c9accdc717.mp4)

It's also possible to edit logic directly and add cells manually in the **Notebook** view. Hover over the **Add Cell** bar in between any two cells and select from SQL, Python, or Typescript cells.

[](/assets/medias/add-and-edit-cells-manually-f74a005f773b8a4c976a9748afbb7810.mp4)

### View and edit the underlying code files[​](#view-and-edit-the-underlying-code-files "Direct link to View and edit the underlying code files")

4.0 Projects are defined entirely by files of code, which is the format agents work with best when reading and editing Hex projects. We believe interacting with raw code files isn’t the most efficient way for humans to work, which is why we built the Notebook UI and Inspect workflows to help you review agent-generated logic and develop it yourself. If you'd like to view and edit the underlying files directly, you can do so by opening the dropdown menu next to the project title and selecting "View project files".

[](/assets/medias/inspect-project-files-9b3ffae8016ac6dc8e9560dce7459554.mp4)

## Project settings[​](#project-settings "Direct link to Project settings")

Select the project title to open the project menu, where you can manage secrets, set a status and categories, and move the project to a folder. See [Project settings in Hex 4.0](/docs/hex-4-0/project-settings-in-hex-4-0).

#### On this page

* [How to create a 4.0 project](#how-to-create-a-40-project)
* [Work with the Hex agent](#work-with-the-hex-agent)
* [Notebook view](#notebook-view)
* [Query semantic models](#query-semantic-models)
* [Generative apps](#generative-apps)
* [Inspect agent outputs](#inspect-agent-outputs)
  + [Use the Graph and Outline views](#use-the-graph-and-outline-views)
* [Edit manually](#edit-manually)
  + [View and edit the underlying code files](#view-and-edit-the-underlying-code-files)
* [Project settings](#project-settings)