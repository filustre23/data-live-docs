* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback

# Method: projects.locations.dataPolicies.list Stay organized with collections Save and categorize content based on your preferences.

* [HTTP request](#body.HTTP_TEMPLATE)
* [Path parameters](#body.PATH_PARAMETERS)
* [Query parameters](#body.QUERY_PARAMETERS)
* [Request body](#body.request_body)
* [Response body](#body.response_body)
  + [JSON representation](#body.ListDataPoliciesResponse.SCHEMA_REPRESENTATION)
* [Authorization scopes](#body.aspect)
* [IAM Permissions](#body.aspect_1)
* [Try it!](#try-it)

List all of the data policies in the specified parent project.

### HTTP request

`GET https://bigquerydatapolicy.googleapis.com/v2/{parent=projects/*/locations/*}/dataPolicies`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters | |
| --- | --- |
| `parent` | `string`  Required. Resource name of the project for which to list data policies. Format is `projects/{projectNumber}/locations/{locationId}`. |

### Query parameters

| Parameters | |
| --- | --- |
| `pageSize` | `integer`  Optional. The maximum number of data policies to return. Must be a value between 1 and 1000. If not set, defaults to 50. |
| `pageToken` | `string`  Optional. The `nextPageToken` value returned from a previous list request, if any. If not set, defaults to an empty string. |
| `filter` | `string`  Optional. Filters the data policies by policy tags that they are associated with. Currently filter only supports "policy\_tag" based filtering and OR based predicates. Sample filter can be "policy\_tag: projects/1/locations/us/taxonomies/2/policyTags/3". You may also use wildcard such as "policy\_tag: projects/1/locations/us/taxonomies/2\*". Please note that OR predicates cannot be used with wildcard filters. |

### Request body

The request body must be empty.

### Response body

Response message for the dataPolicies.list method.

If successful, the response body contains data with the following structure:

| JSON representation |
| --- |
| ``` {   "dataPolicies": [     {       object (DataPolicy)     }   ],   "nextPageToken": string } ``` |

| Fields | |
| --- | --- |
| `dataPolicies[]` | `object (DataPolicy)`  Data policies that belong to the requested project. |
| `nextPageToken` | `string`  Token used to retrieve the next page of results, or empty if there are no more results. |

### Authorization scopes

Requires one of the following OAuth scopes:

* `https://www.googleapis.com/auth/bigquery`
* `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](/docs/authentication#authorization-gcp).

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

* `bigquery.dataPolicies.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs).





Send feedback

Except as otherwise noted, the content of this page is licensed under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/), and code samples are licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). For details, see the [Google Developers Site Policies](https://developers.google.com/site-policies). Java is a registered trademark of Oracle and/or its affiliates.

Last updated 2025-07-28 UTC.




Need to tell us more?

[[["Easy to understand","easyToUnderstand","thumb-up"],["Solved my problem","solvedMyProblem","thumb-up"],["Other","otherUp","thumb-up"]],[["Hard to understand","hardToUnderstand","thumb-down"],["Incorrect information or sample code","incorrectInformationOrSampleCode","thumb-down"],["Missing the information/samples I need","missingTheInformationSamplesINeed","thumb-down"],["Other","otherDown","thumb-down"]],["Last updated 2025-07-28 UTC."],[],[]]