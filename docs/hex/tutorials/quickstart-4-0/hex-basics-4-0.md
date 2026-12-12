On this page

# Hex 101 for Hex 4.0

info

* This tutorial applies to **Hex 4.0 projects only**.
* This tutorial is intended for users with an **Editor**, **Manager**, or **Admin** role.

Hex 101 is a practical guide to the core workflows you can use in Hex every day. Once you’ve reviewed this tutorial, check out [Hex Advanced for Hex 4.0](https://learn.hex.tech/tutorials/quickstart-4-0/hex-advanced-4-0) to level up.

## What you can do in Hex[​](#what-you-can-do-in-hex "Direct link to What you can do in Hex")

* Move faster with **AI agents** that understand your data context.
* Explore and analyze data end-to-end in one workspace.
* Build in **notebooks** for SQL, Python, and no-code workflows that stay in sync.
* Share results through interactive **apps** your internal stakeholders can use.

## 1. 📒 Intro to projects 📒[​](#1--intro-to-projects- "Direct link to 1. 📒 Intro to projects 📒")

A **[project](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#projects-in-hex-40)** is the core unit of work in Hex. It is where you explore data, build analyses, and publish work that others can use. Every Hex project starts as a thread and can be published into an app.

Create a project from your Home screen with the top left **Project** button.

You can also create projects from an external agent, such as Claude, Codex, and Cursor, connected through the Hex MCP server. See [Work with external agents (MCP)](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#work-with-external-agents-via-the-mcp).

* [Notebook view](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#notebook-view): You can access your data and do exploratory analysis in this view. The Notebook view contains the SQL, Python, and Typescript code that underlies a project. These cells can be created and edited by an agent, or manually added and edited by a Hex user.
* [Generative apps](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#generative-apps): Projects create fully customizable generative apps that are built on top of the logic in the Notebook. This allows you to create flexible, web-style apps with custom layout and styling that are rooted in your workspace’s context and easy to inspect and verify. Prompt the agent to make sweeping style changes and use chart controls and direct text editing for last mile tweaks.

tip

Don't want to start from scratch? Try out a template! Gallery found underneath the prompt bar.

[](/assets/medias/get-started-templates-06c7595e58cfdf05a55b43365b1d91d2.mp4)

## 2. 🛢️ How to go from data connection → answering a question 🛢️[​](#2-️-how-to-go-from-data-connection--answering-a-question-️ "Direct link to 2. 🛢️ How to go from data connection → answering a question 🛢️")

**Work with the Hex agent.** Use the Hex agent to answer quick questions, run deep analysis and generate polished data apps. You can also edit and add project logic yourself in the Notebook view.

Every Hex project has a Notebook view that shows the logic behind it. That includes the cells the agent generated and any you add yourself:

* **SQL cells:** Query your data connections directly. Add a SQL cell and write a query against a data connection you have access to. The result comes back as a table that any other cell can use (in Python cells, it arrives as a pandas DataFrame). SQL cells can also query the outputs of other cells, which is useful for joining results.
* **Python cells:** Call APIs, load data programmatically, and run transforms, statistics or models.
* **TypeScript cells:** Use TypeScript for data logic such as transforms, calculations and reshaping results. TypeScript cells sit in the same [graph](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#inspect-agent-outputs) as SQL and Python cells, so each can use the others' outputs. Mixing languages needs no extra setup. Editors can add one from the **Add Cell** bar, and the agent sometimes writes them too.

tip

* Unsure where to start? Ask the Hex agent, "What data is available to me?" or "I want to measure weekly retention. Which tables are relevant?"
* You can build and edit projects in Hex with the Hex agent, or with an external agent like Claude, Codex, or Cursor connected through the [Hex MCP server](https://learn.hex.tech/docs/api-integrations/mcp-server). Both use your workspace's context, such as [semantic models](https://learn.hex.tech/docs/connect-to-data/semantic-models/intro-to-semantic-models), [endorsed data](https://learn.hex.tech/docs/agent-management/context-management/endorsements-in-context-studio), and [workspace guides](https://learn.hex.tech/docs/agent-management/context-management/guides).

## 3. 🤖 The quickest way to go from question → insight with the Hex agent 🤖[​](#3--the-quickest-way-to-go-from-question--insight-with-the-hex-agent- "Direct link to 3. 🤖 The quickest way to go from question → insight with the Hex agent 🤖")

Hex has one agent you can use wherever you work: in Threads, inside a project, in Slack, or from tools like Claude and Cursor.

* **Quick question?** Start in Threads. Ask in plain English and get an answer, a chart, or a full app you can share.
* **Deeper analysis or debugging?** Ask the agent inside the project. It sees all of the project's logic and data, and you can inspect and review every change.

  + **[Inspect agent outputs](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#inspect-agent-outputs).** The new Inspect view shows you the work the agent did to arrive at a result. In **Edit** mode, select any element in a generative app and open the **Inspect** view. You'll get a high-level summary of the underlying logic, all underlying data sources, and a summarized view of the upstream lineage. One click shows the exact code used. For the most detail, click through to the Notebook view for a full-screen UI with all the inputs and outputs.
  + **Use the Graph and Outline views.** From the Notebook view, the **Graph** view shows how the cells in a project relate to one another. The **Outline** view lists them in order for quick navigation and organization. Use the **Lineage** view to focus on a specific set of related cells.
* **Building something to share?** Every project produces a generative app: a custom, story-first presentation where any number can be traced back to its source.

  warning

  **Before you share:** projects don't support app-only ("Can View App") access yet, so anyone you share the app with can also see the code and data behind it.

info

For workflows outside Hex, ask a workspace Admin about [Hex Agent in Slack](https://learn.hex.tech/docs/share-insights/hex-agent-in-slack), [MCP server](https://learn.hex.tech/docs/api-integrations/mcp-server), and the [CLI](https://learn.hex.tech/docs/api-integrations/cli) (the CLI and MCP server need API access enabled by an Admin).

## 4. 📊 Collaborate and share results 📊[​](#4--collaborate-and-share-results- "Direct link to 4. 📊 Collaborate and share results 📊")

Hex is designed so teams, and their agents, can work together in one place.

* **[App building](https://learn.hex.tech/docs/hex-4-0/what-is-hex-4-0#generative-apps):** You don't need a separate builder. Every project comes with a generative app built on the logic in the notebook. Describe what you want ("a dashboard with a KPI row, a revenue trend, and a region filter") and the agent builds it. Refine it by prompting again, by using quick edits, or by changing a chart directly in the **Style** pane. Use **Preview** to try out the app's interactivity before publishing. Collaborators editing the project can select any element and open **Inspect** to see how it was built. To start faster, pick a template: dashboard, data story, data explorer, what-if, or slides.
* **Publishing:** When the app looks right, click **Publish** in the upper right. Teammates open the published app in Hex with your workspace's permissions. You can also start the work in Claude, Cursor, or Codex through the Hex MCP server and publish it to Hex.
* **Sharing:** Share projects and Threads with teammates from the **Share** button, and choose an access level for each person or group:

  + **Full access:** edit, share, rename and delete the project.
  + **Can edit:** edit the project, work with the agent, and share it.
  + **Can explore:** view the published app and the project's logic in the Notebook view, without editing.

  A person's workspace role also limits what they can do. Editors and above can open the Notebook view and edit the logic directly. Explorers who are given edit access get **Can explore** instead. To share with everyone at once, share the project with your workspace. External agents connected through the Hex MCP server work with the permissions of the person who connected them.

## 5. ⚡ Ready to build fast, reliable apps for stakeholders? ⚡[​](#5--ready-to-build-fast-reliable-apps-for-stakeholders- "Direct link to 5. ⚡ Ready to build fast, reliable apps for stakeholders? ⚡")

Before you build, think about how fresh the data needs to be. Do you need data from the top of the hour, or is a weekly pull enough? Does anyone need results delivered to them, or will they open the app when they need it?

* **Speed and freshness:** Generative apps run on an all-new execution engine, so they load and respond faster than ever before. When a viewer changes a filter, only the logic that depends on it reruns.
* **Scheduled tasks:** Once your project is published, add a task from the published app's Tasks panel or the publish dialog to run the app on a schedule and send notifications. Create a task to:

  + refresh the published app's data (using default parameter values) daily, on weekdays, weekly, or monthly.
  + notify people by email or Slack when it runs, optionally with a screenshot of the app.

  info

  Only people who "Can edit" the project can create tasks.
* **Share options:** To share a one-off snapshot from an app, export it as a PDF.

🎉 You made it through Hex 101! Continue with [Hex Advanced for Hex 4.0](https://learn.hex.tech/tutorials/quickstart-4-0/hex-advanced-4-0) for deeper workflows.

#### On this page

* [What you can do in Hex](#what-you-can-do-in-hex)
* [1. 📒 Intro to projects 📒](#1--intro-to-projects-)
* [2. 🛢️ How to go from data connection → answering a question 🛢️](#2-️-how-to-go-from-data-connection--answering-a-question-️)
* [3. 🤖 The quickest way to go from question → insight with the Hex agent 🤖](#3--the-quickest-way-to-go-from-question--insight-with-the-hex-agent-)
* [4. 📊 Collaborate and share results 📊](#4--collaborate-and-share-results-)
* [5. ⚡ Ready to build fast, reliable apps for stakeholders? ⚡](#5--ready-to-build-fast-reliable-apps-for-stakeholders-)