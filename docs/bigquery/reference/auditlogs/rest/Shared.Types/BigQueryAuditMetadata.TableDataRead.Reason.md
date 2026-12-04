* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback

# BigQueryAuditMetadata.TableDataRead.Reason Stay organized with collections Save and categorize content based on your preferences.

Describes how the table data was read.

| Enums | |
| --- | --- |
| `REASON_UNSPECIFIED` | Unknown. |
| `JOB` | Table was used as a source table during a BigQuery job. |
| `TABLEDATA_LIST_REQUEST` | Table data was accessed using the tabledata.list API. |
| `GET_QUERY_RESULTS_REQUEST` | Table data was accessed using the jobs.getQueryResults API. |
| `QUERY_REQUEST` | Table data was accessed using the jobs.query RPC. |
| `CREATE_READ_SESSION` | Table data was accessed using storage.CreateReadSession API. |
| `MATERIALIZED_VIEW_REFRESH` | Table data was accessed during a materialized view refresh. |
| `READ_ROWS` | Table data was accessed using storage.ReadRows API.` |
| `SPLIT_READ_STREAM` | Table data was accessed using storage.SplitReadStream API. |
| `GET_WRITE_STREAM` | Table data was accessed using storage.GetWriteStream API. |





Send feedback

Except as otherwise noted, the content of this page is licensed under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/), and code samples are licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). For details, see the [Google Developers Site Policies](https://developers.google.com/site-policies). Java is a registered trademark of Oracle and/or its affiliates.

Last updated 2025-07-02 UTC.




Need to tell us more?

[[["Easy to understand","easyToUnderstand","thumb-up"],["Solved my problem","solvedMyProblem","thumb-up"],["Other","otherUp","thumb-up"]],[["Hard to understand","hardToUnderstand","thumb-down"],["Incorrect information or sample code","incorrectInformationOrSampleCode","thumb-down"],["Missing the information/samples I need","missingTheInformationSamplesINeed","thumb-down"],["Other","otherDown","thumb-down"]],["Last updated 2025-07-02 UTC."],[],[]]