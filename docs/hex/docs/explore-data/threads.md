On this page

# Threads

With Threads, users can ask natural language questions and get AI-powered insights based on semantic models and warehouse tables, all in a conversational interface.

The Threads agent heavily prioritizes semantic models and [endorsed](/docs/organize-content/statuses-categories#endorsed-statuses) data sources in order to provide high quality answers.

[](/assets/medias/threads-preview-bee1820de1759cfdd8e4d93e134c806c.mp4)

info

* Threads is available on all [plans](https://hex.tech/pricing/), which include monthly per-seat [credit grants](/docs/administration/credits) that can be used towards Hex AI features.
* Users require an [Explorer role](/docs/collaborate/sharing-and-permissions/roles) or higher to use Threads.
* Users with any role except [Guest](/docs/collaborate/sharing-and-permissions/roles) can view Threads shared with them.

## Threads quickstart guide[​](#threads-quickstart-guide "Direct link to Threads quickstart guide")

Threads allow users with the [Explorer role](/docs/collaborate/sharing-and-permissions/roles) or higher to interact with your data conversationally without thinking about code. Here’s a quick checklist for how to get things set up and ensure Threads generate high quality responses:

1. **[Endorse workspace assets with statuses](/docs/organize-content/statuses-categories#using-statuses-and-categories):** Endorsed data and projects are prioritized by agents, steering it towards assets your team has reviewed to improve response quality. [Governed mode](/docs/agent-management/governed-mode) restricts the agent to the sources Admins choose, such as only endorsed data, [semantic models only](/docs/agent-management/governed-mode#semantic-models-only), or a custom policy. When Governed mode is off, the agent can access all data the user has permission to use, with endorsed assets still prioritized. Admins can require Explorers to stay in Governed mode and set it as the default for new conversations. Start endorsing data and projects to make it easier for agents to know which data is prioritized when answering questions.
2. **[Contribute to Agent Workspace Rules](/docs/agent-management/context-management/guides):** If you want to guide agents with information about your organization or other high-level context about when to use which data, you can add to the Agent Workspace Rules.
3. **[Curate context to improve AI results](/tutorials/ai-best-practices/setup-for-ai-agents):** Provide Hex agents with a focused view on relevant information, leading to more accurate suggestions. Limiting, excluding, or endorsing data helps agents more precisely find what they're looking for.

## Where to find Threads[​](#where-to-find-threads "Direct link to Where to find Threads")

### Within Hex[​](#within-hex "Direct link to Within Hex")

If creating Threads is enabled for a given user, they will see a prompt bar on the homepage. Entering a prompt from the homepage will create a new Thread.

All users will have access to a Threads page on the left side of their homepage. Users without the ability to create threads will see threads that have been [shared](#sharing) with them in this page. Users with the ability to create threads will also see threads they've created in this list and can use a **New thread** button.

All users will see recently created threads that they have access to in the "Jump Back In" section of their homepage.

### Slack[​](#slack "Direct link to Slack")

Hex’s [Slack integration](/docs/share-insights/hex-agent-in-slack) enables you to interact with Hex Threads directly in your Slack workspace. As part of the agent's response in public and private Slack channels, the Hex Agent will return a Threads link.

### MCP Server[​](#mcp-server "Direct link to MCP Server")

The Hex Model Context Protocol ([MCP server](/docs/api-integrations/mcp-server)) enables AI assistants like Claude and Cursor to kick off Threads within your Hex workspace.

### CLI[​](#cli "Direct link to CLI")

Hex's Command Line Interface ([CLI](/docs/api-integrations/cli)) can be used directly or via a local AI agent to automate Hex workflows, including creating and returning Threads.

## Data sources[​](#data-sources "Direct link to Data sources")

To answer a user's question, the agent searches across all connections, databases, schemas, and tables that the user has access to and are [included for AI](/docs/explore-data/data-browser#exclusion-and-endorsement). It uses connection names, descriptions, and schema metadata to determine which connection contains the relevant data, and can query multiple connections within a single conversation if needed. If your workspace has a default data connection, the agent will search it first before looking at other available connections.

Users can steer the agent toward a particular connection by selecting one via the + menu in the prompt bar. The agent will prioritize that connection first, but can switch to or add other connections in the same conversation when useful.

To understand how to optimize your data connections for the agent, check out our [Optimizing your data connections for the Hex Agent](/tutorials/ai-best-practices/optimizing-data-connections-for-agents) tutorial.

### Governed mode[​](#governed-mode "Direct link to Governed mode")

When [Governed mode](/docs/agent-management/governed-mode) is on, Threads works from the sources your Admins have configured: endorsed data, [semantic models only](/docs/agent-management/governed-mode#semantic-models-only), or a custom set of warehouse data, semantic models, and projects. When it's off, Threads can access available assets, and still prioritizes endorsed data when relevant. Threads also uses metadata like column and table descriptions and [data endorsements](/docs/organize-content/statuses-categories#endorsed-statuses) as context.

You can turn Governed mode on or off for a single conversation from the prompt bar, unless your Admin requires Governed mode for your Explorer role.

## Threads behavior and exploring[​](#threads-behavior-and-exploring "Direct link to Threads behavior and exploring")

To use Threads, it's as simple as asking a question in the prompt bar. After you hit enter on your question, Threads will display the agent's thinking text and show you the tools the agent is calling, as well as the results of those tool calls, in real time.

[](/assets/medias/threads-demo-e5fc8a68045eb8c0aca1991deda7389a.mp4)

The agent has a search tool to find existing published apps in the workspace that may answer the user's question. The tool call searches the workspace for published apps, prioritizing [endorsed](/docs/organize-content/statuses-categories#endorsed-statuses) projects, and the agent judges whether the projects are relevant enough to the user's question. If the agent deems any published apps to be useful, the agent will return the published apps to the user as part of its response. The agent will not look at any unpublished projects.

Other examples of tools include searching for semantic columns, creating visualizations, generating and executing SQL, and looking at visualization results.

When the agent returns a response, the tool calls and thinking text will be collapsed automatically. You can always expand the tool calls and thinking text to understand how the agent arrived at a particular result.

In the agent response, the agent will typically explain the logic it used to arrive at the returned insight, and share results in the form of tables, pivots, and visualizations. Users can interact with results in similar ways that they'd interact with a published app; they can hover over visualizations for tooltips, and explore from cells to make tweaks to visualizations the agent produces. For example, if the agent produces a stacked bar chart to visualize a result, a user could continue analysis manually by exploring from the chart to change the field that is colored by, and change the visualization type.

Of course, users can also ask follow up questions in their threads to tweak results.

If there is a particular data source you want the agent to use when answering your question, you can tag data sources with `@` in your prompt.

### Viewing the project behind a Thread[​](#viewing-the-project-behind-a-thread "Direct link to Viewing the project behind a Thread")

Every Thread is backed by an [unlisted project](#unlisted-projects) that the agent uses to answer questions. **Editors** and above can navigate between the Thread, Notebook, and App view from the top of the page:

* **Agent** — the conversation itself. This is the default view when you start a new thread.
* **Notebook** — the Notebook the agent has been building in, where you can see the underlying logic.
* **App** — a preview of the app, if one has been made.

You can open the Notebook or App view side-by-side with the conversation, or return to a fullscreen view of the conversation. Selecting a cell reference in one of the agent's responses will take you directly to that cell in the Notebook.

[](/assets/medias/clicking-a-cell-in-threads-e07a11e5ed4ad6045374178697dcb64d.mp4)

### Web search[​](#web-search "Direct link to Web search")

The Threads Agent can search the web and extract content from URLs—pulling in real-time information beyond what's available in your workspace. Ask a question and it searches on its own when needed, or drop in a URL to pull the page contents directly into context. Admins can enable/disable this feature in [workspace settings](/docs/administration/workspace_settings/enable-ai-and-agents#allow-agent-web-search).

### Projects as context[​](#projects-as-context "Direct link to Projects as context")

When answering questions, the agent will search across the workspace for relevant projects on its own, prioritizing [Endorsed](/docs/organize-content/statuses-categories#endorsed-statuses) projects. When [Governed mode](/docs/agent-management/governed-mode) is on, it surfaces only the projects included in your workspace's Governed mode configuration. When the Agent uses a project, it will cite what it used (e.g. links to the project or specific cells) so you can see where the answer came from. Users can also @-mention or paste a URL from a specific project into their prompt to focus the agent's work.

To influence which projects the agent surfaces, optimize the following metadata on your projects:

* **Title** — use clear, descriptive names that reflect the project's content
* **Description** — summarize what the project covers and when it's useful
* [**Category**](/docs/organize-content/statuses-categories#categories) — tag it appropriately so the agent can match it to relevant questions
* [**Endorsed status**](/docs/organize-content/statuses-categories#endorsed-statuses) — mark high-quality projects as Endorsed to ensure the agent prioritizes them. This also makes them available when Governed mode uses [**Endorsed data**](/docs/agent-management/governed-mode).

info

The agent can surface all projects that you have [Can view app](/docs/collaborate/sharing-and-permissions/project-sharing#can-view-app) or higher access to, but can only view the source code and outputs for projects you have [Can explore](/docs/collaborate/sharing-and-permissions/project-sharing#can-explore) or higher access to.

In order to view a Thread that has been shared with you, you must have at least [Can view results](/docs/connect-to-data/data-connections/introduction#can-view-results) access on all data connections that were used in the Thread, including data connections used in the projects the agent used as context.

## Choosing a model and effort[​](#choosing-a-model-and-effort "Direct link to Choosing a model and effort")

The **Model & Effort Picker** is an optional control in the Threads prompt bar that lets you choose which underlying model powers your thread and how much reasoning depth it applies.

info

* **Auto** (currently in **Beta**) and **Recommended** models are available in Hex 4.0 Threads as part of the [Hex 4.0](/docs/hex-4-0/what-is-hex-4-0) public beta.
* Hex selects **Auto** and **Recommended** models based on [DataBench](https://hex.tech/blog/databench-agentic-analytics-benchmark/), our benchmark for realistic analytical work with agents.

### Auto[​](#auto "Direct link to Auto")

**Auto** is Hex's auto router that selects the best model to use for each prompt submitted to the agent. Simple tasks are routed to low cost models, while complex tasks are routed to high intelligence models.

Hex chooses the best model on every turn of the conversation, so you get the best answers on hard questions and use fewer credits on easy ones.

### Recommended models[​](#recommended-models "Direct link to Recommended models")

Hex recommends specific models to optimize for intelligence or cost based on their performance in our latest evaluations, as published on [DataBench](https://hex.tech/blog/databench-agentic-analytics-benchmark/).

### Default model[​](#default-model "Direct link to Default model")

Admins can set a default model for the whole workspace from **Settings > AI & Agents**. This default model will apply across all agent surfaces (including Threads, Notebook Agent, Chat with App) and entrypoints (including Slack, MCP, CLI).

### Model selection[​](#model-selection "Direct link to Model selection")

If you need a smarter or cheaper model for a task, select it from the model picker. Your model selection is stored per thread, so reopening a thread restores your last-used model and effort. New threads always start from the default model in your workspace.

If you specify a model, that model will only be applied to the main agent. Model selection does not apply to subagents that are built for purpose specific tasks such as visualizations.

### Effort levels[​](#effort-levels "Direct link to Effort levels")

Effort is only available when you've selected a specific model (not on Auto). The effort levels available in Hex map directly to the effort levels exposed by the underlying AI provider for that model. For guidance on how each level behaves and when to use it, refer to the provider's documentation: [Anthropic effort levels](https://platform.claude.com/docs/en/build-with-claude/effort#effort-levels) and [OpenAI reasoning effort](https://developers.openai.com/api/docs/guides/reasoning#reasoning-effort).

tip

* For information on how model and effort choices affect credit consumption, see [Credits](/docs/administration/credits).
* Check out our [Model picker best practices](/tutorials/ai-best-practices/model-picker-best-practices) for more on making the most of the Model & Effort Picker.

## Uploading files[​](#uploading-files "Direct link to Uploading files")

info

File uploads in Threads requires the [allow file uploads setting](/docs/administration/workspace_settings/workspace-security#allow-file-uploads) to be turned on.

Upload files to bring external context into Hex quickly. Add a file or image, and the agent can reference it for analysis, summaries, and answers.

### CSV[​](#csv "Direct link to CSV")

Upload and analyze CSV data with Threads. Users can upload CSVs and the agent can craft queries based on the file provided. The agent is also capable of joining the CSV data with existing warehouse data, enabling cross-source insights through a simple file upload.

### Images[​](#images "Direct link to Images")

Upload an image to be used in analysis. Agents can use it to answer questions, extract details, and incorporate the asset into the analysis.

## Sharing[​](#sharing "Direct link to Sharing")

To share, open the **Share** modal in the upper right.

In the modal, choose to share the thread with individual users, groups of users, or with the entire workspace, and choose a permission level:

* **Full access** — full permissions to edit, share, rename, and delete the underlying project.
* **Can edit** — can edit the underlying project's contents directly in the Notebook.
* **Can view** — can view the agent conversation.
* **Can view app** — can view and comment on the published app, if one exists.

Regardless of permission level, only the thread's creator can send new messages in the original agent conversation. Anyone with **Can edit** access or higher can still make changes directly in the unlisted project.

A recipient will only be able to view a thread that has been shared with them if they have [Can view results](/docs/connect-to-data/data-connections/introduction#can-view-results) access on all data connections that were used in the Thread, including data connections used in the projects the agent used as context.

If further prompts are sent and analysis is performed in a Thread that has been shared with users, recipients will be able to see the Thread update in real time.

## Unlisted projects[​](#unlisted-projects "Direct link to Unlisted projects")

Every Thread is backed by a project. To keep your workspace's project list focused on finished work, that project starts out **unlisted** — hidden from your workspace's project list, search, and the public API until you save it.

You can tell a thread's project is unlisted by the **Unlisted** label at the top of the Notebook or App view. Unlisted projects still follow the same sharing and data connection permissions as any other project, but are excluded from broader discovery until you decide to save them.

## Saving your Thread as a project[​](#saving-your-thread-as-a-project "Direct link to Saving your Thread as a project")

Users with **Editor** roles or higher can save an unlisted project to make it visible in the workspace's project list. Hover on the **Unlisted** label, then select **Save as project**.

Saving a project won't create a copy of your Thread's work — it's the same project your Thread has been using all along, made visible to the rest of your workspace. The Thread stays attached to the project, so you can keep chatting with the agent. Others with **Can edit** permissions can edit the Notebook or start their own agent conversations on the project, but can't continue your original Thread.

## Sensitive Threads[​](#sensitive-threads "Direct link to Sensitive Threads")

Sensitive threads allow users to ask sensitive questions while reducing their visibility to workspace admins. When a thread is marked as sensitive, its contents are hidden in Context Studio - admins can see that the thread exists, along with the creator and timestamp, but not the messages themselves. Sensitive threads otherwise behave like regular threads. Workspace admins can still access the full contents if they have a direct link to the thread, so sensitive mode does not guarantee absolute privacy.

To mark a thread as sensitive, click the `+` button in the message box and turn on the **Sensitive mode** toggle.

We recommend that users only use sensitive threads when necessary, because it makes it more difficult for your admins to monitor and improve agent behavior for your workspace.

## OAuth and Threads[​](#oauth-and-threads "Direct link to OAuth and Threads")

When using Threads with an OAuth data connection, query credentials follow the connection's [authoring queries](/docs/connect-to-data/data-connections/oauth-data-connections#notebook-view) setting.

If the connection **requires personal credentials** and [**Sharing results**](/docs/connect-to-data/data-connections/oauth-data-connections#sharing-results) is **Keep private to each user** or **Keep private, allow admin access**, users cannot [share](#sharing) Threads with other users in the workspace. With **Keep private, allow admin access**, workspace Admins can still view these Threads, including in Context Studio.

If personal credentials are required but **Sharing results** is **Shared across users**, Threads can be shared as usual. Recipients see outputs created with the credentials that ran those queries.

## Scheduling Threads with Tasks[​](#scheduling-threads-with-tasks "Direct link to Scheduling Threads with Tasks")

To run an agent analysis on a recurring schedule and deliver the result to Slack or email, create a [Task](/docs/explore-data/tasks). Each Task run kicks off a brand-new Thread that you can reply to and explore from.

## Improving Threads results[​](#improving-threads-results "Direct link to Improving Threads results")

Workspace Managers and Admins can curate context in the workspace to continually improve Threads results. Workspace Managers and Admins can add context in the form of [semantic projects](/docs/connect-to-data/semantic-models/semantic-authoring/semantic-authoring-overview), [project and data endorsements](/docs/agent-management/context-management/guides), [data metadata](/docs/explore-data/data-browser#schema-metadata), and the [agent rules file](/docs/agent-management/context-management/guides). Read more about curating context to improve AI results in Hex [here](/tutorials/ai-best-practices/setup-for-ai-agents).

#### On this page

* [Threads quickstart guide](#threads-quickstart-guide)
* [Where to find Threads](#where-to-find-threads)
  + [Within Hex](#within-hex)
  + [Slack](#slack)
  + [MCP Server](#mcp-server)
  + [CLI](#cli)
* [Data sources](#data-sources)
  + [Governed mode](#governed-mode)
* [Threads behavior and exploring](#threads-behavior-and-exploring)
  + [Viewing the project behind a Thread](#viewing-the-project-behind-a-thread)
  + [Web search](#web-search)
  + [Projects as context](#projects-as-context)
* [Choosing a model and effort](#choosing-a-model-and-effort)
  + [Auto](#auto)
  + [Recommended models](#recommended-models)
  + [Default model](#default-model)
  + [Model selection](#model-selection)
  + [Effort levels](#effort-levels)
* [Uploading files](#uploading-files)
  + [CSV](#csv)
  + [Images](#images)
* [Sharing](#sharing)
* [Unlisted projects](#unlisted-projects)
* [Saving your Thread as a project](#saving-your-thread-as-a-project)
* [Sensitive Threads](#sensitive-threads)
* [OAuth and Threads](#oauth-and-threads)
* [Scheduling Threads with Tasks](#scheduling-threads-with-tasks)
* [Improving Threads results](#improving-threads-results)