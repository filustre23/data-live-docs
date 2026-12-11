* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback




Stay organized with collections

Save and categorize content based on your preferences.

# The AI.GENERATE\_INT function

**Caution:** As of April, 2027, the `AI.GENERATE_INT` function is deprecated and
will eventually be turned down. In the meantime, you shouldn't use the
`AI.GENERATE_INT` function in new queries. Instead, use the
[`AI.GENERATE` function](/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate)
and specify the `output_schema` parameter with an `INT64` field.


**Preview**

This product or feature is
subject to the "Pre-GA Offerings Terms" in the General Service Terms section
of the [Service Specific
Terms](/terms/service-terms#1).
Pre-GA products and features are available "as is" and might have limited support.
For more information, see the
[launch stage descriptions](https://cloud.google.com/products/#product-launch-stages).

**Note:** For support during the preview, contact
[bqml-feedback@google.com](mailto:bqml-feedback@google.com).

This document describes the `AI.GENERATE_INT` function, which lets you
analyze any combination of text and unstructured data. The function generates a
`STRUCT` that contains an `INT64` value.

The function works by sending requests to a Gemini Enterprise Agent Platform Gemini
model, and then returning that model's response.

You can use the `AI.GENERATE_INT` function to perform tasks such as
classification and sentiment analysis.

For example, the following query rates the sentiment of BBC news article titles:

```
SELECT
  title,
  AI.GENERATE_INT(
    ("Rate the sentiment of this article title from 1 (very negative) to 5 (very positive): ", title)
  ).result AS sentiment_score
FROM `bigquery-public-data.bbc_news.fulltext`
LIMIT 3;
```

Prompt design can strongly affect the responses returned by the
model. For more information, see
[Introduction to prompting](/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design).

## Input

Using the `AI.GENERATE_INT` function, you can use the following types
of input:

* Text data from standard tables.
* [`ObjectRef` values](/bigquery/docs/work-with-objectref).
  You can create an `ObjectRef` value by passing a Cloud Storage or
  Google Drive URI to the
  [`OBJ.MAKE_REF` function](/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref)
  or using an `ObjectRef` column from a table.

  **Note:** To use this function with Google Drive, you must be added to the
  allowlist. To request access for your project, send an email to
  [bq-objectref-feedback@google.com](mailto:bq-objectref-feedback@google.com)
  with your project ID.
* Combinations of unstructured data, including text, images, audio, video, and
  PDFs, represented by a `STRUCT` that contains
  `STRING`, `ARRAY<STRING>`, `ObjectRef`, and `ARRAY<ObjectRef>` values.

When you analyze unstructured data, that data must meet the following
requirements:

* Content must be in one of the supported formats that are
  described in the Gemini API model
  [`mimeType` parameter](/vertex-ai/generative-ai/docs/model-reference/gemini#parameters).
* If you are analyzing a video, the maximum supported length is two minutes.
  If the video is longer than two minutes, `AI.GENERATE_INT` only returns
  results based on the first two minutes.

## Syntax

```
AI.GENERATE_INT(
  [ prompt => ] 'PROMPT',
  [, endpoint => 'ENDPOINT']
  [, model_params => MODEL_PARAMS]
  [, connection_id => 'CONNECTION']
  [, request_type => 'REQUEST_TYPE']
)
```

### Arguments

`AI.GENERATE_INT` takes the following arguments:

* `PROMPT`: a `STRING` or `STRUCT` value that specifies
  the `PROMPT` value to send to the model.
  The prompt must be the first argument that you specify.
  You can provide the value in the following ways:
  + Specify a `STRING` value. For example,
    `'This is a prompt.'`
  + Specify a `STRUCT` value that contains one or more fields.
    You can use the following types of fields within the
    `STRUCT` value:

    | Field type | Description | Examples |
    | --- | --- | --- |
    | `STRING`  or  `ARRAY<STRING>` | A string literal, array of string literals, or the name of a `STRING` column. | String literal: `'This is a prompt.'`   String column name: `my_string_column` |
    | `ObjectRef`  or  `ARRAY<ObjectRef>` | An [`ObjectRef`](/bigquery/docs/work-with-objectref) literal, array of `ObjectRef` literals, or the name of an `ObjectRef` column.  Your input can contain at most one video object. | `OBJ.MAKE_REF('gs://my_image.jpg')` |

    The function combines `STRUCT` fields similarly to a
    [`CONCAT`](/bigquery/docs/reference/standard-sql/string_functions#concat)
    operation and concatenates the fields in their specified order. The
    same is true for the elements of any arrays used within the struct.
    The following table shows some examples of `STRUCT` prompt values and how
    they are interpreted:

    | Struct field types | Struct value | Semantic equivalent |
    | --- | --- | --- |
    | `STRUCT<STRING, STRING, STRING>` | `('Describe the city of ', my_city_column, ' in 15 words')` | 'Describe the city of my\_city\_column\_value in 15 words' |
    | `STRUCT<STRING, ObjectRef>` | `('Describe the following city', image_objectref_column)` | 'Describe the following city image' |

* `ENDPOINT`: a `STRING` value that specifies the Agent Platform
  endpoint to use for the model. You can specify any
  [generally available](/vertex-ai/generative-ai/docs/models#generally_available_models)
  or
  [preview](/vertex-ai/generative-ai/docs/models#preview_models)
  Gemini model. If you specify the model name,
  BigQuery ML automatically identifies and uses the full endpoint
  of the model. If you don't specify an `ENDPOINT` value,
  BigQuery ML selects a recent stable version of
  Gemini to use. The default endpoint is
  `gemini-3.5-flash-lite`.
  You can also specify the
  [global endpoint](/vertex-ai/generative-ai/docs/learn/locations#use_the_global_endpoint).
  For example, specify the following endpoint:

  ```
  https://aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/global/publishers/google/models/GEMINI_ENDPOINT
  ```

  **Note:** Don't use the global endpoint if you have requirements for the data
  processing location, because when you use the global endpoint, you can't
  control or know the region where your processing requests are handled.

  BigQuery supports the following models:
  + `gemini-4-neon`
  + `gemini-4-hydrogen`
  + `gemini-4-carbon`
  + `gemini-4-argon`
  + `gemini-3.8-flash`
  + `gemini-3.7-flash`
  + `gemini-3.6-flash`
  + `gemini-3.5-flash-lite`
  + `gemini-3.5-flash`
  + `gemini-3.1-flash-lite`For most models, Agent Platform only supports multi-regional
  endpoints. For a complete list of which models have support
  in which regions, see [Google model endpoint locations](/gemini-enterprise-agent-platform/resources/locations#google-models).
  If you specify a short endpoint name that omits the region, such as `gemini-4-argon`,
  then BigQuery selects an endpoint according to the following rules:
  + If your query is run in the `us` region, or any single region in the US, then
    BigQuery uses the `us` endpoint.
  + If your query is run in the `eu` region, or any single region in the EU other than
    `europe-west2` or `europe-west6`, then BigQuery
    uses the `eu` endpoint.
  + For all other locations, including `europe-west2` and
    `europe-west6`, BigQuery uses the `global` endpoint.To specify a specific multi-regional endpoint, use a fully qualified endpoint name in one of the
  following formats:
  + `https://aiplatform.us.rep.googleapis.com/v1/projects/PROJECT_ID/locations/us/publishers/google/models/MODEL_ID`
  + `https://aiplatform.eu.rep.googleapis.com/v1/projects/PROJECT_ID/locations/eu/publishers/google/models/MODEL_ID`
  + `https://aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/global/publishers/google/models/MODEL_ID`If your query runs in the `asia-south1` region, then you must use the fully qualified
  global endpoint name.

  Using Gemini 2.5 and later models incurs charges for the
  [thinking process](/vertex-ai/generative-ai/docs/thinking).
  You can control the thinking process by using the `model_params` argument to
  set fields in the
  [`ThinkingConfig` object](/vertex-ai/generative-ai/docs/reference/rest/v1/GenerationConfig#ThinkingConfig).
  Setting these fields lets you balance the model's reasoning depth with
  response latency and cost. For tasks where extensive internal
  reasoning isn't required, you can adjust the thinking configuration to
  receive faster responses and reduce token usage. For more information, see
  [Thinking budgets](https://ai.google.dev/gemini-api/docs/thinking#set-budget) and
  [Thinking levels](https://ai.google.dev/gemini-api/docs/thinking#thinking-levels).
  For an example of this, see
  [Disable the thinking budget](#thinking-budget).
* `MODEL_PARAMS`: a `JSON` literal that provides additional parameters to
  the model. The `MODEL_PARAMS` value must conform to the
  [`generateContent` request body format](/vertex-ai/generative-ai/docs/reference/rest/v1/projects.locations.publishers.models/generateContent#request-body).
  You can provide a value for any field in the request body except for the
  `contents` field; the `contents` field is populated with the `PROMPT`
  argument value.
* `CONNECTION`: a `STRING` value specifying the connection
  to use to communicate with the model, in the format
  `[PROJECT_ID].LOCATION.CONNECTION_ID`.
  For example, `myproject.us.myconnection`.

  If you don't specify a connection, then the query uses your
  [Google Account user credentials](/bigquery/docs/permissions-for-ai-functions#run_generative_ai_queries_with_end-user_credentials).

  For information about configuring permissions, see [Set
  permissions for BigQuery ML generative AI functions that call Vertex AI models](/bigquery/docs/permissions-for-ai-functions).
* `REQUEST_TYPE`: a `STRING` value that specifies the type of inference
  request to send to the Gemini model. The request type
  determines what quota the request uses. Valid values are as
  follows:

  + `SHARED`: The function only uses [dynamic shared quota (DSQ)](/vertex-ai/generative-ai/docs/dynamic-shared-quota).
  + `DEDICATED`: The function only uses [Provisioned Throughput](/vertex-ai/generative-ai/docs/provisioned-throughput/overview) quota. The function returns an invalid
    query error if Provisioned Throughput quota isn't available. For more information,
    see [Use Agent Platform Provisioned Throughput](/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate#provisioned-throughput).
  + `UNSPECIFIED`: The function uses quota as follows:

    - If you haven't purchased Provisioned Throughput quota,
      the function uses DSQ quota.
    - If you have purchased Provisioned Throughput quota,
      the function uses the Provisioned Throughput
      quota first. If requests exceed the Provisioned Throughput
      quota, the overflow traffic uses DSQ quota.

  The default value is `UNSPECIFIED`.

## Output

`AI.GENERATE_INT` returns a `STRUCT` value for each row in the table. The struct
contains the following fields:

* `result`: an `INT64` value containing the model's response to the prompt. The
  result is `NULL` if the request fails or is filtered by
  [responsible AI](/vertex-ai/generative-ai/docs/learn/responsible-ai).
* `full_response`: a JSON value containing the
  [response](/vertex-ai/generative-ai/docs/reference/rest/v1/GenerateContentResponse)
  from the
  [`projects.locations.endpoints.generateContent`](/vertex-ai/generative-ai/docs/reference/rest/v1/projects.locations.endpoints/generateContent)
  call to the model. The generated text is in the `text` element.
* `status`: a `STRING` value that contains the API response
  status for the corresponding row. This value is empty if the operation was
  successful.

## Examples

The following examples assume that you have granted the [Agent Platform User role](/vertex-ai/docs/general/access-control#aiplatform.user) to your personal account.
For more information, see [Run generative AI queries with Google Account user credentials](/bigquery/docs/permissions-for-ai-functions#run_generative_ai_queries_with_end-user_credentials).

### Use string input

To determine the population of each city, you can call the
`AI.GENERATE_INT` function and select the `result` field in the output
by running the following query:

```
SELECT
  city,
  AI.GENERATE_INT(('What is the population of ', city)).result
FROM UNNEST(["Seattle", "Beijing", "Paris", "London"]) city;
```

The result is similar to the following:

```
+---------+----------+
| city    | result   |
+---------+----------+
| Seattle | 771455   |
| Beijing | 21893000 |
| Paris   | 2165423  |
| London  | 9787426  |
+---------+----------+
```

### Process images in a Cloud Storage bucket

The following query creates an external table from images of pet products
stored in a publicly available Cloud Storage bucket:

```
CREATE SCHEMA IF NOT EXISTS bqml_tutorial;

CREATE OR REPLACE EXTERNAL TABLE bqml_tutorial.product_images
  WITH CONNECTION DEFAULT OPTIONS (
    object_metadata = 'SIMPLE',
    uris = ['gs://cloud-samples-data/bigquery/tutorials/cymbal-pets/images/*.png']);
```

To count how many pet products appear in each image, call the
`AI.GENERATE_INT` function and select the `result` field in the output by
running the following query:

```
SELECT
  uri,
  OBJ.GET_READ_URL(ref).url AS signed_url,
  AI.GENERATE_INT(('How many pet products are shown in this image?', ref)).result AS item_count
FROM bqml_tutorial.product_images
WHERE uri LIKE '%cat%';
```

### Process files in a Google Drive folder

The following query lists files in a Google Drive folder, filters out
sub-folders and shortcuts, and uses the `AI.GENERATE_INT` function to count the
pages or distinct items in each file:

```
SELECT
  uri,
  JSON_VALUE
```