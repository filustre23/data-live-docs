On this page

# Statuses and Categories

Use statuses and categories to organize and add governance to projects, components, and data objects.

## Statuses[​](#statuses "Direct link to Statuses")

Manage and organize your workspace with statuses. Statuses can be applied to projects, components, and data objects.

Statuses can be used to indicate quality or intended usage to other members of your workspace. Only one status can be applied per object. A workspace can have up to 15 statuses.

By default, Hex workspaces include three statuses: **In development**, **Completed** and **Certified**. The **Certified** status is an [Endorsed status](#endorsed-statuses).

## Categories[​](#categories "Direct link to Categories")

Categories can used to group and find projects, components, and data objects within your workspace. Multiple categories can be applied per object. A workspace can have up to 30 categories.

By default, Hex workspaces include categories that represent team names (e.g. **Product**, **Marketing**, and **Ops**) as well as project types (e.g. **Dashboard**, **Deep dive**, and **Feature engineering**).

## Customizing statuses and categories[​](#customizing-statuses-and-categories "Direct link to Customizing statuses and categories")

Admins can add new statuses and categories, or edit existing ones, in **Settings** → **Organization**.

Any changes to a status or category will automatically be reflected on all assets it has been applied to.

caution

Deleting a status or category will remove it from all projects it is currently assigned to, and cannot be undone. You can re-create the category with the same name, but it will have to be manually re-assigned to projects.

## Configuring a default status[​](#configuring-a-default-status "Direct link to Configuring a default status")

Admins can also configure a default status that will be applied to new projects and components when they are created.

[Endorsed statuses](#endorsed-statuses) cannot be set as the default status as they can only be applied to a project by users with the Admin or Manager role.

## Using statuses and categories[​](#using-statuses-and-categories "Direct link to Using statuses and categories")

### Applying to projects and components[​](#applying-to-projects-and-components "Direct link to Applying to projects and components")

To update the status or category of a project or component, head to the **Notebook** view of a project or component, and edit it in the top left-hand corner, above the project title.

Additionally, you can bulk apply statuses and categories to projects and components by multi-selecting in the project or component list views, and using the multi-select action bar at the bottom of the view.

Users with Admin and Manager roles can update categories and statuses of any project or component they have **Can explore** access to, without granting themselves additional access (for Admins, this means all projects and components). Users with the Editor role require **Can edit** or **Full access** to a project to apply a status or category.

Once applied to an asset, users can filter by categories and statuses in the [Projects view](/docs/explore-data/projects/create-and-manage-projects#projects-home).

### Applying to data objects[​](#applying-to-data-objects "Direct link to Applying to data objects")

info

* Users will need the Admin or Manager workspace [role](/docs/collaborate/sharing-and-permissions/roles) to apply statuses and categories to data objects.

Statuses and categories can be applied to databases, schemas, and tables within data connections, as well as models within [semantic projects](/docs/connect-to-data/semantic-models/viewing-and-using-semantic-models).

To configure, open the data browser (either via **Data** from the homepage, or within a project). Click on the desired data connection, and toggle on “Manage properties” to open the editor view. From here, it's possible to add statuses and categories to databases, schemas, and tables.

[](/assets/medias/add-status-to-data-929e07f3d91eebc6c0536bd96273f228.mp4)

## Endorsed statuses[​](#endorsed-statuses "Direct link to Endorsed statuses")

info

* Endorsed statuses are available on the Team and Enterprise [plans](https://hex.tech/pricing/).
* Users will need the Admin [role](/docs/collaborate/sharing-and-permissions/roles) to configure a status as an endorsed status.
* Users will need the Admin or Manager workspace [role](/docs/collaborate/sharing-and-permissions/roles) to apply an endorsed status to a project or data object.

Endorsed statuses indicate that a project, component, or data object has been endorsed for wider use. They aim to provide a visual indication of what content and data are considered trusted. To configure an endorsed status, head to **Settings** → **Organization**.

An Admin or Manager [role](/docs/collaborate/sharing-and-permissions/roles) is required to apply endorsed statuses. This requirement adds an element of governance to endorsed data and assets in the workspace.

Endorsed statuses are visually distinct from regular statuses — they have a customizable icon, and a filled-in background, to make them more prominent for consumers of projects.

Endorsing projects prioritizes them in [Threads](/docs/explore-data/threads) results.

Endorsed statuses can also optionally enforce [reviews](/docs/collaborate/reviews) on a project or component. Once an Admin or Manager has applied a status that enforces reviews, all subsequent publishes on assets that use this status will require a review.

Projects that have been published and have an Endorsed status will also appear in the [Library](#library).

## Endorsed statuses in Governed mode[​](#endorsed-mode "Direct link to Endorsed statuses in Governed mode")

Endorsed statuses power the **Endorsed data** option in [Governed mode](/docs/agent-management/governed-mode), which replaces Endorsed Mode. When Governed mode is on with **Endorsed data** selected, Hex agents only use warehouse data, semantic models, and projects that have an endorsed status.

Because the Endorsed data option relies on statuses, keep endorsements up to date on your important tables, semantic models, and projects. To configure Governed mode or set your default, see [Governed mode](/docs/agent-management/governed-mode).

## Library[​](#library "Direct link to Library")

info

The Library is not yet available in [Hex 4.0](/docs/hex-4-0/what-is-hex-4-0), so it isn't available in workspaces created on or after December 15, 2026.

The Library is a homepage view that organizes the knowledge created by your team for wider consumption.

It only displays published apps with an Endorsed status, ensuring that only content vetted by Admins or Managers is rendered in this view.

All users of a Hex workspace can access the Library. Like the home and projects pages, only projects that users have permission to view will be listed in the Library.

### Legacy Library configuration[​](#legacy-library-configuration "Direct link to Legacy Library configuration")

Workspaces that configured Library statuses prior to May 2024 may have an additional **In library** toggle.

If this is configured, both **Library statuses** and any **Endorsed statuses** will be used to populate the Library.

tip

If your workspace is using Library statuses, consider converting them to Endorsed statuses. Any Editor can add a Library status to a project they have **Can Edit** access to, whereas only Admins and Managers can add Endorsed statuses, creating a higher signal collection of projects in the Library.

#### On this page

* [Statuses](#statuses)
* [Categories](#categories)
* [Customizing statuses and categories](#customizing-statuses-and-categories)
* [Configuring a default status](#configuring-a-default-status)
* [Using statuses and categories](#using-statuses-and-categories)
  + [Applying to projects and components](#applying-to-projects-and-components)
  + [Applying to data objects](#applying-to-data-objects)
* [Endorsed statuses](#endorsed-statuses)
* [Endorsed statuses in Governed mode](#endorsed-mode)
* [Library](#library)
  + [Legacy Library configuration](#legacy-library-configuration)