On this page

# Tasks

info

* Tasks are part of the [Hex 4.0](/docs/hex-4-0/what-is-hex-4-0) public beta.
* Users need **Can Edit** or higher [project permissions](/docs/collaborate/sharing-and-permissions/project-sharing#project-permissions) to create a Task for a project.

Tasks are how you schedule work in Hex 4.0. A Task runs on a schedule or on demand, and can send a notification with the result.

Tasks can be used to:

* **Refresh a project:** Rerun the published version of a [4.0 project's](/docs/hex-4-0/projects-in-hex-4-0) app and refresh the data. This replaces [scheduled runs in classic projects](/docs/share-insights/scheduled-runs).
* **Run a prompt:** Run a new Hex agent thread for your prompt and send out the results.

Both kinds of Task can [send a notification](#send-notifications) when they finish.

You can ask the Hex agent to create a Task for you from anywhere you chat with it, such as "Refresh this app every Monday at 9am and email me the results." The agent creates the Task and replies with a link to edit it. Inside a project, the agent can only create scheduled runs for that project.

## Refresh a project[​](#refresh-a-project "Direct link to Refresh a project")

A scheduled run reruns your project's published app on a schedule and updates the published results. Scheduled runs always use the published version of the app, not the draft in the underlying Notebook. When you publish a new version of the app, later runs use it automatically.

### Create a scheduled run[​](#create-a-scheduled-run "Direct link to Create a scheduled run")

Scheduled runs can only be set up on published apps. You can create a scheduled run from four places:

* **The Tasks panel in the project:** Open the **Tasks** panel from the upper right of the project view.
* **The Tasks panel in the published app:** Open the **Tasks** panel from the upper right of the published app.
* **While you publish:** Hex offers to create Tasks as part of publishing the app.
* **In an agent conversation:** Ask the agent to create a scheduled run Task for you.

[](/assets/medias/tasks-panel-from-published-app-d7e449561fb606a502a03d239cc49f6a.mp4)

From a project, you can only create scheduled runs for that project. To create a scheduled prompt, use the [Tasks page](#tasks-page).

To finalize the Task, choose a [schedule](#schedule-a-task), then choose whether and how to [send a notification](#send-notifications).

## Run a prompt[​](#run-a-prompt "Direct link to Run a prompt")

A scheduled prompt starts a new Hex agent thread for your prompt on every run, then sends a notification with the result. Each run gets its own thread, so recipients always get a full, explorable analysis that the Task creator can continue to converse with. Scheduled prompts can be configured to use specific context that helps the agent answer the prompt, and will make use of your workspace's existing context.

### Create a scheduled prompt[​](#create-a-scheduled-prompt "Direct link to Create a scheduled prompt")

Scheduled prompts are created from the [Tasks page](#tasks-page), not from inside a project.

When you write the prompt, you can `@`-mention data and projects to give the agent context. You can also choose:

* **Model** and **effort level** for the agent
* **Data sources** the agent can use
* **Default profile tier**, which balances cost against intelligence

Then choose a [schedule](#schedule-a-task) and whether to [send a notification](#send-notifications).

## Schedule a Task[​](#schedule-a-task "Direct link to Schedule a Task")

Tasks run on a fixed schedule — daily, on weekdays, weekly, or monthly — with a 1-hour delivery window you select at setup. Hex uses these windows to distribute load across the platform and keep Task runs reliable as adoption grows. Tasks don't support custom cron expressions.

Pick a cadence in the schedule selector, choose the day and time the Task should run, and save. 4.0 Tasks don't expire unless you set an end date.

You can also:

* **Pause and resume** a Task without losing its configuration.
* **Run now** to start a real run immediately. For a scheduled run, this refreshes the published app.
* **Test** a Task to check its setup and notification. For a scheduled run, a test doesn't refresh the app. You can test a draft Task before you save it.

## Send notifications[​](#send-notifications "Direct link to Send notifications")

A Task can notify one or more destinations when it finishes:

* **A Slack channel:** Requires the [Hex integration for Slack](/docs/api-integrations/slack).
* **Hex users or groups:** Each person gets the notification by email.

Notifications send after every run. You can also choose not to send a notification.

The subject line and message body can be customized. If you leave them blank, Hex will create a subject line on your behalf.

For scheduled runs, you can attach a screenshot of the whole app as a PNG or PDF. Some plans and data connections don't allow screenshot attachments.

caution

If a Task uses a data connection [marked as sensitive](/docs/api-integrations/hex-agent-data-connection-access), it can't send notifications to a Slack channel.

## Manage Tasks[​](#manage-tasks "Direct link to Manage Tasks")

### In a project[​](#in-a-project "Direct link to In a project")

The **Tasks** panel in the project view and in the published app lists the Tasks for that specific project. Use it to create, edit, pause, and delete scheduled runs for the project.

### Tasks page[​](#tasks-page "Direct link to Tasks page")

Open **Tasks** from the left sidebar on your workspace home page to see every Task you own. From the Tasks page, you can:

* Create scheduled runs and scheduled prompts
* Filter Tasks, including by notification type, with a **No notification** option for Tasks that don't notify anyone
* Sort Tasks
* Select a Task to open its detail panel, which shows the Task's project and the published version it runs

tip

Workspace **Admins** can see, edit, and delete every Task in the workspace from the Tasks page.

#### On this page

* [Refresh a project](#refresh-a-project)
  + [Create a scheduled run](#create-a-scheduled-run)
* [Run a prompt](#run-a-prompt)
  + [Create a scheduled prompt](#create-a-scheduled-prompt)
* [Schedule a Task](#schedule-a-task)
* [Send notifications](#send-notifications)
* [Manage Tasks](#manage-tasks)
  + [In a project](#in-a-project)
  + [Tasks page](#tasks-page)