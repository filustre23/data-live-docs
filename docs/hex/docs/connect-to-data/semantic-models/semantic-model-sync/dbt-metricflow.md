On this page

# Syncing from dbt MetricFlow

[dbt MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow) is an open-source semantic model that powers dbt’s Semantic Layer..

info

For an overview of dbt metadata, semantic model, and legacy integration options, see [dbt and Hex](/docs/connect-to-data/integrations/dbt).

## Concepts[​](#concepts "Direct link to Concepts")

To effectively leverage your dbt MetricFlow models within Hex, check how key concepts translate between the two platforms.

| MetricFlow | Hex |
| --- | --- |
| project | semantic project |
| semantic model | model |
| dimension | dimension |
| entity (primary, unique, natural, foreign) | dimension |
| measure, if create\_metric is set to “true” | measure |
| metric | measure |

## Before you begin[​](#before-you-begin "Direct link to Before you begin")

Use the Hex CLI to convert a dbt semantic manifest to Hex semantic models through Apache Ossie. This supports both dbt Semantic Layer specifications (latest and legacy). The example below uses the [dbt 1.12+ syntax](https://docs.getdbt.com/docs/build/semantic-models).

The examples below assume you run commands from your dbt project root (the directory containing `dbt_project.yml`) and use the default `target/` output directory. If your dbt project is elsewhere, pass `--project-dir <path>` to `dbt parse`. If you use a different output directory, set `--target-path <path>` as needed. Adjust the converter's `--input` path and the Context Sync `path` to match the generated manifest's location; Context Sync paths are relative to `hex_context.config.yaml`.

## Prepare your project[​](#prepare "Direct link to Prepare your project")

Add datatype annotations to your dbt models to preserve the types of the underlying values during conversion.

* In the latest specification (dbt 1.12+ syntax), set `entity.config.meta.ossie.datatype` or `dimension.config.meta.ossie.datatype` inside each column, and `config.meta.ossie.datatype` on each metric.
* In the legacy specification, set `config.meta.ossie.datatype` on each entity, dimension, measure, and metric.

Valid datatype values are `String`, `Integer`, `Decimal`, `Float`, `Boolean`, `Date`, `Time`, `DateTime`, `DateTimeTz`, and `Opaque`, as defined in the [Ossie specification](https://github.com/apache/ossie/blob/main/core-spec/spec.md#data-types).

Your project must also have a [configured time spine](https://docs.getdbt.com/docs/build/metricflow-time-spine). The example below assumes an existing SQL model named `opportunities` that exposes `opportunity_id`, `created_date`, and `arr`.

models/opportunities.yaml

```
version: 2



models:



- name: opportunities



description: Sales opportunities



config:



alias: DIM_OPPORTUNITIES



semantic_model:



enabled: true



agg_time_dimension: created_date



columns:



- name: opportunity_id



description: A uuid for the opportunity



entity:



name: opportunity_id



type: primary



description: A uuid for the opportunity



config:



meta:



ossie:



datatype: String



- name: created_date



description: Date the opportunity was created



dimension:



type: time



config:



meta:



ossie:



datatype: Date



granularity: day



- name: arr



description: Annual recurring revenue attributed to the opportunity



dimension:



type: categorical



config:



meta:



ossie:



datatype: Float



metrics:



- name: opportunity_count



description: Count of unique opportunities



label: Opportunity count



type: simple



config:



meta:



ossie:



datatype: Integer



agg: count_distinct



expr: opportunity_id



- name: opportunity_arr_average



description: The average opportunity ARR



label: Opportunity ARR average



type: simple



config:



meta:



ossie:



datatype: Float



agg: average



expr: arr
```

## Convert your project[​](#convert "Direct link to Convert your project")

The dbt to Ossie converter expects a dbt semantic manifest as the input. Run `dbt parse` to generate the manifest. By default, this will output the manifest to `target/semantic_manifest.json` in your dbt project.

### Context Sync[​](#context-sync "Direct link to Context Sync")

Configure [Context Sync](/docs/agent-management/context-management/context-sync) to convert the dbt semantic manifest during preview. [Create a Hex semantic project](/docs/connect-to-data/semantic-models/semantic-authoring/semantic-authoring-overview#create-a-semantic-project), then add an entry to `semanticProjects` in `hex_context.config.yaml`. Set `path` to the manifest file and `convert.from` to `dbt`:

hex\_context.config.yaml

```
semanticProjects:



- id: <semantic-project-uuid>



path: ./target/semantic_manifest.json



convert:



from: dbt
```

An explicitly configured dbt conversion input can be ignored by Git, so you can point directly at the generated manifest in dbt's `target/` directory. The manifest must still be inside the configuration file's Git repository. For this example, place the context configuration file at your dbt project root.

Context Sync doesn't run `dbt parse`; run it to regenerate the manifest before each preview, including in CI.

Follow the [CLI setup instructions](/docs/agent-management/context-management/context-sync#sync-resources-with-the-cli) or the [CI setup instructions](/docs/agent-management/context-management/context-sync#sync-automatically-in-ci) using this configuration

### Review locally[​](#review-locally "Direct link to Review locally")

You can also review conversion output locally by running `hex context semantic-project convert`, declaring the manifest as the input and a local folder as the output. This is not required, but can be helpful to debug.

```
dbt parse



hex context semantic-project convert \



--from dbt \



--to hex \



--input ./target/semantic_manifest.json \



--output ./tmp
```

## Legacy integration[​](#legacy-integration "Direct link to Legacy integration")

You can also convert your dbt project directly to Hex semantic models by uploading your dbt project directly to Hex. However, this is a **legacy integration** and only supports dbt's legacy YAML spec. Hex recommends using the [above steps](#convert) to convert with Apache Ossie instead. This conversion path supports both the legacy and latest dbt YAML specifications.

### Prepare the project for import into Hex[​](#prepare-the-project-for-import-into-hex "Direct link to Prepare the project for import into Hex")

In order to successfully import dbt MetricFlow files into Hex, the following conditions are required:

1. **Specify project paths**

   In order to import the dbt MetricFlow YAML files correctly, each semantic project needs to specify the underlying data warehouse table. This is specified as `table: <value>` in a `config.meta.hex` section for the model:

   ```
   model: ref('customers')



   config:



   meta:



   hex:



   table: analytics.prod_core.customers
   ```

   The value should be in the format `database.schema.table` or `schema.table`. This is currently case-insensitive (with no quotation (””) characters).
2. **Ensure schema is up to date**

   Verify that all tables and columns referenced in the semantic project are present in the data connection's schema. It is recommended to add the needed columns to your data connection, refresh the schema, and then reference those newly added columns in your semantic project.

   Consider refreshing the data connection’s schema [on a schedule](https://learn.hex.tech/docs/connect-to-data/data-connections/introduction#schedule-schema-refreshes).

   * If the semantic project is referencing a column that doesn’t yet exist in the data connection schema, then the import will skip any references column because Hex doesn’t have the correct type information. Add in a column type annotation as a workaround.
   * **Column type annotations**
     + If you’d prefer to avoid refreshing your data connection schema within Hex, you can specify the types directly in your dimension definitions like so:

       ```
       - name: "Customer Name"



       expr: "customer_name"



       type:  "categorical"  # @dtype: string
       ```

       - dtype is one of: numeric, string, boolean, date, timestamp, timestamptz
3. **Use unique `primary` and `unique` entity names across semantic models**

   In Hex, entity names declared as `primary` or `unique` must be unique across semantic models in the same semantic project. If these entity names are duplicated, dependent metrics (including derived metrics) can be skipped during import.

### Supported Features[​](#supported-features "Direct link to Supported Features")

Not all MetricFlow features translate directly in Hex - check the following table to see what is supported.

| Feature | Supported |
| --- | --- |
| **Dimension features** |  |
| Categorical, Time, Entity, Boolean, Numeric | ✅ |
| SCD Type II dimensions | ❌ |
| **Measure features** |  |
| Sum, Count, Count distinct, Average, Min, Max, Median, Sum boolean | ✅ |
| Percentile | ❌ |
| Measures with non-additive dimensions | ✅ |
| **Metric features** |  |
| Simple | ✅ |
| Cumulative | ✅ |
| Window | ✅ |
| Grain to date | ✅ |
| Ratio | ✅ |
| Derived | ✅ |
| Offsets for Ratio and Derived | ✅ |
| Conversion | ❌ |
| Metrics with fill\_nulls\_with | ✅ |
| Metric filters | ✅ |
| **Other features** |  |
| Time spines | ✅ |

## Troubleshooting[​](#troubleshooting "Direct link to Troubleshooting")

The data connection used cannot have the [dbt semantic layer integration](/docs/connect-to-data/data-connections/dbt-integration) enabled. This will break prepared statements, which [Explore](/docs/share-insights/explore) requires for no code filtering.

#### On this page

* [Concepts](#concepts)
* [Before you begin](#before-you-begin)
* [Prepare your project](#prepare)
* [Convert your project](#convert)
  + [Context Sync](#context-sync)
  + [Review locally](#review-locally)
* [Legacy integration](#legacy-integration)
  + [Prepare the project for import into Hex](#prepare-the-project-for-import-into-hex)
  + [Supported Features](#supported-features)
* [Troubleshooting](#troubleshooting)