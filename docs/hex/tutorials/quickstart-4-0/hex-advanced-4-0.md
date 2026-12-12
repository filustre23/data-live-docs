On this page

# Hex Advanced for Hex 4.0

info

* This tutorial applies to **Hex 4.0 projects only**.
* This tutorial is intended for users with an **Editor**, **Manager**, or **Admin** role.

This tutorial covers more advanced functionality for new Editors in Hex. If you are brand new to Hex, start with [**Hex 101**](https://learn.hex.tech/tutorials/quickstart-4-0/hex-basics-4-0).

## 1. 🛢️ SQL in Hex projects 🛢️[​](#1-️-sql-in-hex-projects-️ "Direct link to 1. 🛢️ SQL in Hex projects 🛢️")

In Hex, each SQL cell becomes an artifact, as a `.sql` file, in the project's dataflow that other cells and your app can use.

* **Warehouse SQL:** Use the cell's data connection picker to choose where the query runs. With a warehouse connection, the query runs in your warehouse using that connection's SQL dialect. With the local “Dataframes” option, it runs inside Hex instead.
* **Reuse upstream data:** In a SQL cell, read another cell's table output with `{{ artifact_name | table }}`. Autocomplete will insert it for you.
* **Parameters and values:** References like `{{ region }}` are passed to the query as bound parameters, not pasted in as raw text. This is safer and lets Hex track dependencies.
* **Caching and freshness:** Hex reuses a cell's cached result until its code, its upstream cells, or the parameters it uses change. There's no timeout.

info

Changes in warehouse data alone don't trigger a rerun, so run the cell or use **Run** (located at the top of the notebook view to run all cells) when you need fresh data. Anything downstream reruns with it.

## 2. 🐍 Python in Hex projects 🐍[​](#2--python-in-hex-projects- "Direct link to 2. 🐍 Python in Hex projects 🐍")

Hex lets you use Python for API calls, model training, custom analysis, and more. Python lives in your project’s dataflow, where its outputs can feed other artifacts and your app.

* **Python cells:** Add a Python cell from the add-cell bar and write your code; Hex saves it as an artifact in your project's `dataflow/` folder. A cell can return a table (a DataFrame), a single value, or a JSON object (a dict), and other cells and your app can use the result.
* **Dependencies and execution:** To use another cell's output or a parameter, reference it by name, and Hex builds the dependency graph from those references. Open the **Outline** or **Graph** view to see how cells connect.

  + Running a cell reruns it and everything downstream, reusing cached results for anything upstream. Cells that need a rerun are marked stale. Use **Run** (located at the top of the notebook view) to refresh the whole project.
* **Python packages:** To add a package, ask the Hex agent, for example "install scikit-learn." It adds the package to the project's `dataflow/pyproject.toml` and restarts Python so your cells can use it. `!pip install` or `!uv pip install` commands don't work in notebook cells.
* **Editor shortcuts:** In the Notebook view, click into a cell's code and press `Cmd/Ctrl+Enter` to run it (unsaved edits are saved first). Press `Cmd/Ctrl+F` to search the project outline and jump to a cell.

## 3. 🎛️ Parameters and interactivity 🎛️[​](#3-️-parameters-and-interactivity️ "Direct link to 3. 🎛️ Parameters and interactivity 🎛️")

In Hex, interactivity runs on project parameters: named, typed values that your SQL and Python cells can reference and your app's inputs can change.

* **Parameters:** Each parameter appears as its own cell in the Notebook. Change its value there to test how downstream cells respond, and click **Reset** to go back to the default. Reference it in SQL with `{{ parameter_name }}` or in Python by name, and Hex tracks it as a dependency. To add a parameter, ask the Hex agent (for example, "add a `region` parameter with a default of `global`").
* **Inputs:** Dropdowns, multi-selects, switches, date pickers and date ranges are app cells that set a parameter's value. When a viewer changes an input, Hex reruns only the cells that depend on that parameter. Ask the agent to create one, for example "add a region dropdown that filters the orders table."

  info

  Hex only reruns affected cells and caches results for each parameter value, so switching back to a previous selection is instant.
* **Table interactivity:** App tables support column sorting, and can have search and pagination turned on. For drill-downs or filters that work across several charts, describe what you want to the agent.

## 4. ⚡ Building performant apps ⚡[​](#4-building-performant-apps- "Direct link to 4. ⚡ Building performant apps ⚡")

Fast apps start with how you build in the Notebook. Before you publish, think about how fresh the data needs to be. Do you need data from the top of the hour, or is a daily refresh enough?

* **Build for speed in the Notebook:** Do heavy filtering and aggregation in warehouse SQL cells, and let the app read small, summarized results. Charts and tables have row limits, so aggregate large data upstream. Only reference parameters in the cells that actually need them. A cell that doesn't use a parameter stays cached when an input changes.
* **Shared, cached results:** Results are cached by query and inputs, so repeat loads are fast. For OAuth connections, the cache is per viewer unless the app is published with shared publisher credentials.

  info

  Cached results have no time-based expiry. They're replaced when a cell changes, when someone clicks Refresh, or when a scheduled task runs.

  A refresh invalidates every viewer's results for every filter combination, then pre-loads only the default view.
* **Refresh and schedules:** Anyone viewing the app can click **Refresh** in the header to rerun everything against current data. To keep the default view fresh automatically, create a **Task** from the app header with a "Run project" step on a daily, weekly or monthly schedule. You can add a Slack or email notification, with a screenshot if you like. Scheduled refreshes run with the default input values.

## 5. 🧭 Navigating your workspace 🧭[​](#5-navigating-your-workspace- "Direct link to 5. 🧭 Navigating your workspace 🧭")

Now that you know the ins and outs of building and publishing a project, we’re wrapping up with some pointers for finding your way around your Hex workspace.

* **[Home page](https://learn.hex.tech/docs/explore-data/projects/create-and-manage-projects#projects-home)**: Your Hex Home page displays your recent projects, apps popular in your workspace and a number of places to start a new analysis.

tip

Use [workspace search](https://learn.hex.tech/docs/organize-content/workspace-search) to locate existing projects, with the ability to search down to the contents of your code!

* **[Folders](https://learn.hex.tech/docs/organize-content/folders):** Organize and share your projects with folders. Open Folders from the left side of your Hex home screen.
* **[User settings](https://learn.hex.tech/docs/administration/user-settings)**: Configure user-level settings per your personal preference such as dark mode. While you’re there, pop over to the [Notifications](https://learn.hex.tech/docs/administration/user-settings#notifications) tab and configure how you’d like to receive updates about different content.

tip

Favorite projects and tables via the ⭐ icon for easy access on the left pane of your Home screen.

🎉 You made it! You're on your way to becoming a Hexpert!

#### On this page

* [1. 🛢️ SQL in Hex projects 🛢️](#1-️-sql-in-hex-projects-️)
* [2. 🐍 Python in Hex projects 🐍](#2--python-in-hex-projects-)
* [3. 🎛️ Parameters and interactivity 🎛️](#3-️-parameters-and-interactivity️)
* [4. ⚡ Building performant apps ⚡](#4-building-performant-apps-)
* [5. 🧭 Navigating your workspace 🧭](#5-navigating-your-workspace-)