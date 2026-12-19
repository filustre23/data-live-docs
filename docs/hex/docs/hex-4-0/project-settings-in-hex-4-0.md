On this page

# Project settings

info

* Project settings are part of the [Hex 4.0](/docs/hex-4-0/what-is-hex-4-0) public beta.
* Users need an **Editor** [role](/docs/collaborate/sharing-and-permissions/roles) or higher to add and manage secrets in a project.
* Users need **Can Edit** or **Full Access** [project permissions](/docs/collaborate/sharing-and-permissions/project-sharing#project-permissions) to add and manage secrets in a project.

Use the project menu to manage a [4.0 project's](/docs/hex-4-0/projects-in-hex-4-0) secrets, set its status and categories, move it to a folder, review its version history, and see app view stats.

## Open the project menu[​](#open-the-project-menu "Direct link to Open the project menu")

Select the project title at the top of the project to open the project menu. From the project menu, you can:

* Set the project's [status and categories](#status-and-categories)
* Move the project to a [folder](#move-to-a-folder)
* View and restore the project's [version history](#version-history)
* See [view stats](#app-view-stats) for the published app
* Open the **Settings** dialog, where you can manage the project's [secrets](#secrets) and data connections

## Secrets[​](#secrets "Direct link to Secrets")

Store sensitive values, such as API tokens or passwords, as secrets instead of writing them into your project. Cells read a secret by its name, and Hex supplies the value when the cell runs. Hex stores secret values separately from project files, so the project's files contain secret names and never values.

To manage a project's secrets, open the project menu, select **Project settings**, then select the **Secrets** tab. The tab lists every secret in the project, along with its name and who linked it.

### Project secrets[​](#project-secrets "Direct link to Project secrets")

Project secrets belong to a single project and can't be used anywhere else. Any user with an **Editor** role or higher and **Can Edit** permissions on the project can create one by selecting **Add secret** → **Create project secret** from the **Secrets** tab. The secret's value is managed from the project's **Secrets** tab, where any user with an **Editor** role or higher and **Can Edit** permissions can edit the secret or reveal its value.

tip

A project can have up to 40 secrets. Secret names can be up to 64 characters long, must start with a letter, and can only contain letters, numbers, and underscores. A secret can't share a name with a cell or parameter.

### Workspace secrets[​](#workspace-secrets "Direct link to Workspace secrets")

Workspace secrets are created once by an Admin in the workspace's settings and can be imported into any project. To use one, select **Add secret** → **Import workspace secret** and choose the secret. You can give it a project-specific name, or leave the name empty to use the secret's pre-existing name. The value stays in workspace settings, so an Admin can rotate a shared credential in one place instead of updating every project that uses it.

Admins can also limit which [groups can use](/docs/administration/workspace_settings/workspace-assets#understand-shared-asset-permissions) a workspace secret. Users who do not have access to a workspace secret cannot import it, and they cannot be granted **Can Edit** permissions on a project that imports it. See [shared secrets](/docs/administration/workspace_settings/workspace-assets#shared-secrets) to learn how to create a workspace secret.

### Use secrets in a project[​](#use-secrets-in-a-project "Direct link to Use secrets in a project")

To use a secret, reference its name in place of where you would hard-code your credentials. Python and TypeScript cells can read secrets and SQL cells cannot. In a cell, use the secret's name and call `.unwrap()` where you need the value:

```
import requests



response = requests.get(



"https://api.example.com/v1/charges",



headers={"Authorization": f"Bearer {stripe_key.unwrap()}"},



)
```

Without `.unwrap()`, the name gives you a `Secret` object, not the value. A cell can't return a `Secret` or pass one to another cell, so read the secret in each cell that needs it.

You can ask the Hex agent to use a secret by its name. The agent sees the names of a project's secrets but can't add, change, or remove secrets, so add the secret manually first.

### Remove a secret[​](#remove-a-secret "Direct link to Remove a secret")

To remove a secret from a project, select **Unlink** from the secret's menu. Cells that read it will fail. Unlinking a project secret permanently deletes it, unless it is still used in a version of the project or its published app.

### How Hex protects secret values[​](#how-hex-protects-secret-values "Direct link to How Hex protects secret values")

* If a cell's result contains a secret's exact value, the cell fails and the result isn't saved or shown. The error names the cell and the secret.
* Hex replaces a secret's exact value with `[SECRET VALUE]` in cell error messages.
* Hex masks a secret's exact value in the project files and command output that the Hex agent reads.

caution

Because any person or agent editing a project can write any Python or TypeScript code, these protections are a safeguard, not a guarantee. They only catch a secret's exact value, so they miss values an editor's code has changed (such as one field of a JSON credential, part of a value, or an encoded copy) and values shorter than 8 characters. Only add secrets to projects whose editors you trust, and don't return or display values built from a secret.

## Status and categories[​](#status-and-categories "Direct link to Status and categories")

Set a project's status and categories from the top of the project menu. Statuses indicate a project's quality or intended usage, and categories group projects so they're easier to find. Users need **Can Edit** permissions or higher to apply a status or category to a project.

See [statuses and categories](/docs/organize-content/statuses-categories) to learn how to customize them and how endorsed statuses work.

## Move to a folder[​](#move-to-a-folder "Direct link to Move to a folder")

Select **Move to folder** from the project menu to move the project into a [folder](/docs/organize-content/folders). The project inherits the destination folder's permissions.

Moving a project requires **Full Access** to the project and **Can Edit** on both its current folder and the destination folder. Admins can move any project.

See [move an item to a folder](/docs/organize-content/folders#move-an-item-to-a-folder) for more details.

## Version history[​](#version-history "Direct link to Version history")

Select **Version history** from the project menu to see how the project has changed over time and restore an earlier version. New versions are created upon publish or can be manually created from the dropdown next to the **Publish** button. Users need **Can Edit** permission or higher to view and restore previous versions.

## App view stats[​](#app-view-stats "Direct link to App view stats")

Select **App view stats** from the project menu to see how often the project's published app has been viewed and by whom. Views of the Notebook view and App builder don't count toward view stats, and stats are only stored for up to 30 days.

#### On this page

* [Open the project menu](#open-the-project-menu)
* [Secrets](#secrets)
  + [Project secrets](#project-secrets)
  + [Workspace secrets](#workspace-secrets)
  + [Use secrets in a project](#use-secrets-in-a-project)
  + [Remove a secret](#remove-a-secret)
  + [How Hex protects secret values](#how-hex-protects-secret-values)
* [Status and categories](#status-and-categories)
* [Move to a folder](#move-to-a-folder)
* [Version history](#version-history)
* [App view stats](#app-view-stats)