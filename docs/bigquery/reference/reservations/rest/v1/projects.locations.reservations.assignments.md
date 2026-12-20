* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback

# REST Resource: projects.locations.reservations.assignments Stay organized with collections Save and categorize content based on your preferences.

* [Resource: Assignment](#Assignment)
  + [JSON representation](#Assignment.SCHEMA_REPRESENTATION)
* [JobType](#JobType)
* [State](#State)
* [Expr](#Expr)
  + [JSON representation](#Expr.SCHEMA_REPRESENTATION)
* [Methods](#METHODS_SUMMARY)

## Resource: Assignment

An assignment allows a project to submit jobs of a certain type using slots from the specified reservation.

| JSON representation |
| --- |
| ``` {   "name": string,   "assignee": string,   "jobType": enum (JobType),   "state": enum (State),   "schedulingPolicy": {     object (SchedulingPolicy)   },   "principal": string,   "precedence": string,   "condition": {     object (Expr)   } } ``` |

| Fields | |
| --- | --- |
| `name` | `string`  Output only. Name of the resource. E.g.: `projects/myproject/locations/US/reservations/team1-prod/assignments/123`. The assignmentId must only contain lower case alphanumeric characters or dashes and the max length is 64 characters. |
| `assignee` | `string`  Optional. The resource which will use the reservation. E.g. `projects/myproject`, `folders/123`, or `organizations/456`. |
| `jobType` | `enum (JobType)`  Optional. Which type of jobs will use the reservation. |
| `state` | `enum (State)`  Output only. State of the assignment. |
| `schedulingPolicy` | `object (SchedulingPolicy)`  Optional. The scheduling policy to use for jobs and queries of this assignee when running under the associated reservation. The scheduling policy controls how the reservation's resources are distributed. This overrides the default scheduling policy specified on the reservation.  This feature is not yet generally available. |
| `principal` | `string`  Optional. Represents the principal for this assignment. If not empty, jobs run by this principal utilize the associated reservation. Otherwise, jobs fall back to using the reservation assigned to the project, folder, or organization, in that order. If no reservation is assigned at any of these levels, on-demand capacity is used.  The supported formats are:   * `principal://goog/subject/USER_EMAIL_ADDRESS` for users, * `principal://iam.googleapis.com/projects/-/serviceAccounts/SA_EMAIL_ADDRESS` for service accounts, * `principal://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/POOL_ID/subject/SUBJECT_ID` for workload identity pool identities. * The special value `unknown_or_deleted_user` represents principals which cannot be read from the user info service, for example, deleted users. |
| `precedence` | `string (int64 format)`  Optional. Specifies the precedence for this assignment. BigQuery uses this value to determine which assignment applies when multiple assignments match a single job. Higher numerical values represent higher priority (for example, 20 is higher than 10), and negative values are supported. If unspecified, it defaults to 0. When multiple matching assignments share the same precedence, BigQuery breaks ties by resource hierarchy (project, folder, then organization), specificity (conditional before unconditional, and `principal`-specific before generic), and then assignment name. To avoid relying on tie-breaking, use unique precedence values.  This feature is in Preview. |
| `condition` | `object (Expr)`  Optional. Common Expression Language (CEL) condition that defines the matching criteria for this assignment. The condition must resolve to a boolean value.  Supported variables:   * `job.labels`: Key-value labels attached to the BigQuery job (for example, `job.labels['env'] == 'prod'`). * `job.id`: The short BigQuery job ID without the project or location prefix. For example, for a full job ID of `myproject:US.airflow_123`, `job.id` is `airflow_123` (matching `job.id.startsWith('airflow_')`).   Note: Missing label keys evaluate to `false` even when using `!=`. For supported operators and examples, see [Conditional assignments and precedence](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#conditional-assignments).  This feature is in Preview. |

## JobType

Types of job, which could be specified when using the reservation.

| Enums | |
| --- | --- |
| `JOB_TYPE_UNSPECIFIED` | Invalid type. Requests with this value will be rejected with error code `google.rpc.Code.INVALID_ARGUMENT`. |
| `PIPELINE` | Pipeline (load/export) jobs from the project will use the reservation. |
| `QUERY` | Query jobs from the project will use the reservation. |
| `ML_EXTERNAL` | BigQuery ML jobs that use services external to BigQuery for model training. These jobs will not utilize idle slots from other reservations. |
| `BACKGROUND` | Background jobs that BigQuery runs for the customers in the background. |
| `CONTINUOUS` | Continuous SQL jobs will use this reservation. Reservations with continuous assignments cannot be mixed with non-continuous assignments. |
| `BACKGROUND_CHANGE_DATA_CAPTURE` | Finer granularity background jobs for capturing changes in a source database and streaming them into BigQuery. Reservations with this job type take priority over a default BACKGROUND reservation assignment (if it exists). |
| `BACKGROUND_COLUMN_METADATA_INDEX` | Finer granularity background jobs for refreshing cached metadata for BigQuery tables. Reservations with this job type take priority over a default BACKGROUND reservation assignment (if it exists). |
| `BACKGROUND_SEARCH_INDEX_REFRESH` | Finer granularity background jobs for refreshing search indexes upon BigQuery table columns. Reservations with this job type take priority over a default BACKGROUND reservation assignment (if it exists). |
| `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` | Automated materialized view refresh jobs will use the reservation. Reservations with this job type will take priority over a default QUERY reservation assignment (if it exists). |

## State

Assignment will remain in PENDING state if no active capacity commitment is present. It will become ACTIVE when some capacity commitment becomes active.

| Enums | |
| --- | --- |
| `STATE_UNSPECIFIED` | Invalid state value. |
| `PENDING` | Queries from assignee will be executed as on-demand, if related assignment is pending. |
| `ACTIVE` | Assignment is ready. |

## Expr

Represents a textual expression in the Common Expression Language (CEL) syntax. CEL is a C-like expression language. The syntax and semantics of CEL are documented at <https://github.com/google/cel-spec>.

Example (Comparison):

```
title: "Summary size limit"
description: "Determines if a summary is less than 100 chars"
expression: "document.summary.size() < 100"
```

Example (Equality):

```
title: "Requestor is owner"
description: "Determines if requestor is the document owner"
expression: "document.owner == request.auth.claims.email"
```

Example (Logic):

```
title: "Public documents"
description: "Determine whether the document should be publicly visible"
expression: "document.type != 'private' && document.type != 'internal'"
```

Example (Data Manipulation):

```
title: "Notification string"
description: "Create a notification string with a timestamp."
expression: "'New message received at ' + string(document.create_time)"
```

The exact variables and functions that may be referenced within an expression are determined by the service that evaluates it. See the service documentation for additional information.

| JSON representation |
| --- |
| ``` {   "expression": string,   "title": string,   "description": string,   "location": string } ``` |

| Fields | |
| --- | --- |
| `expression` | `string`  Textual representation of an expression in Common Expression Language syntax. |
| `title` | `string`  Optional. Title for the expression, i.e. a short string describing its purpose. This can be used e.g. in UIs which allow to enter the expression. |
| `description` | `string`  Optional. Description of the expression. This is a longer text which describes the expression, e.g. when hovered over it in a UI. |
| `location` | `string`  Optional. String indicating the location of the expression for error reporting, e.g. a file name and a position in the file. |

| Methods | |
| --- | --- |
| `create` | Creates an assignment object which allows the given project to submit jobs of a certain type using slots from the specified reservation. |
| `delete` | Deletes a assignment. |
| `getIamPolicy` | Gets the access control policy for a resource. |
| `list` | Lists assignments. |
| `move` | Moves an assignment under a new reservation. |
| `patch` | Updates an existing assignment. |
| `setIamPolicy` | Sets an access control policy for a resource. |
| `testIamPermissions` | Gets your permissions on a resource. |





Send feedback

Except as otherwise noted, the content of this page is licensed under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/), and code samples are licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). For details, see the [Google Developers Site Policies](https://developers.google.com/site-policies). Java is a registered trademark of Oracle and/or its affiliates.

Last updated 2026-12-19 UTC.




Need to tell us more?

[[["Easy to understand","easyToUnderstand","thumb-up"],["Solved my problem","solvedMyProblem","thumb-up"],["Other","otherUp","thumb-up"]],[["Hard to understand","hardToUnderstand","thumb-down"],["Incorrect information or sample code","incorrectInformationOrSampleCode","thumb-down"],["Missing the information/samples I need","missingTheInformationSamplesINeed","thumb-down"],["Other","otherDown","thumb-down"]],["Last updated 2026-12-19 UTC."],[],[]]