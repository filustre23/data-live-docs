On this page

# Integrate dbt with Hex

Bring what you already manage in [dbt](https://www.getdbt.com/) into Hex. dbt metadata enriches your [Hex data connections](/docs/connect-to-data/data-connections/introduction). MetricFlow definitions become [Hex semantic models](/docs/connect-to-data/semantic-models/intro-to-semantic-models) that people and agents can use for analysis.

| What you have in dbt | Where it connects in Hex | What you can do |
| --- | --- | --- |
| **dbt metadata** descriptions, tests, and source freshness | **Data connections** | Enrich tables and columns in the Data browser using the dbt platform or descriptions persisted to your warehouse. |
| **dbt Semantic Layer** MetricFlow semantic models and metrics | **Semantic models** | Bring dimensions, metrics, and relationships into a semantic project for use in analysis and agent context. |

## dbt metadata[​](#dbt-metadata "Direct link to dbt metadata")

Connect dbt metadata to a [Hex data connection](/docs/connect-to-data/data-connections/introduction) to help people understand and trust the tables and columns they find in the [Data browser](/docs/explore-data/data-browser).

* **dbt platform metadata:** Configure the [dbt metadata integration](/docs/connect-to-data/data-connections/dbt-integration#enable-dbt) on a data connection to bring in model, source, and column [descriptions](https://docs.getdbt.com/reference/resource-properties/description), [test](https://docs.getdbt.com/docs/build/data-tests) results, and [freshness](https://docs.getdbt.com/reference/resource-configs/freshness) information. This integration uses the dbt platform (formerly dbt Cloud) [Discovery API](https://docs.getdbt.com/docs/dbt-apis/discovery-api). Hex refreshes the metadata when the connection's schema refreshes.
* **Warehouse descriptions from dbt Core or other dbt projects:** Use dbt's [`persist_docs` configuration](https://docs.getdbt.com/reference/resource-configs/persist_docs) to write table and column descriptions to your warehouse, where Hex can read them through the data connection. This does not import tests or build information. See [how to use warehouse descriptions](/docs/connect-to-data/data-connections/dbt-integration#does-hex-have-an-integration-with-dbt-core).

## dbt Semantic Layer[​](#dbt-semantic-layer "Direct link to dbt Semantic Layer")

The [dbt Semantic Layer](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl) integrates into Hex primarily through conversion of the underlying MetricFlow definitions.

### MetricFlow[​](#metricflow "Direct link to MetricFlow")

The [MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow) definitions that specify semantic models, metrics, and dimensions become Hex semantic models. A [Hex semantic project](/docs/connect-to-data/semantic-models/intro-to-semantic-models) groups reusable models, dimensions, measures, and joins connected to a data connection. The imported definitions are available for analysis in the Data browser and Explore, as well as context for Hex agents.

Using the Hex semantic models generated from your MetricFlow definitions only requires a data connection to the underlying warehouse tables. It does not require configuring dbt on your data connection.

#### Specifications[​](#specifications "Direct link to Specifications")

MetricFlow definitions are annotations on your dbt models and columns. Hex supports both [dbt Semantic Layer specifications (latest and legacy)](https://docs.getdbt.com/reference/semantic-layer-reference#where-to-define--objects). Converting the latest spec requires using Hex's latest conversion path with Apache Ossie.

| dbt YAML | dbt versions | Where definitions live | Use in Hex |
| --- | --- | --- | --- |
| [Latest spec](https://docs.getdbt.com/docs/build/semantic-models) | dbt platform (Latest) dbt v1.12+ (Core) dbt v2 (Fusion) | Alongside dbt models and columns | [Convert with Apache Ossie](#convert-with-apache-ossie) |
| Legacy spec | dbt v1.6+ (Core) | Separate `semantic_models` resources | [Convert directly](#convert-directly-legacy-integration) |

#### Conversion[​](#conversion "Direct link to Conversion")

##### Convert with Apache Ossie[​](#convert-with-apache-ossie "Direct link to Convert with Apache Ossie")

Hex recommends converting your dbt semantic manifest through Apache Ossie and syncing the result to a Hex semantic project with Context Sync. This path supports both dbt Semantic Layer formats.

To get started, review [Sync semantic models with dbt MetricFlow](/docs/connect-to-data/semantic-models/semantic-model-sync/dbt-metricflow).

##### Convert directly (legacy integration)[​](#convert-directly-legacy-integration "Direct link to Convert directly (legacy integration)")

Hex also maintains a legacy integration where you can send your dbt project to Hex directly for conversion. This method only supports the legacy dbt specification.

To get started, review [the legacy integration guide](/docs/connect-to-data/semantic-models/semantic-model-sync/dbt-metricflow#legacy-integration).

### Metrics[​](#metrics "Direct link to Metrics")

The [Metrics](https://docs.getdbt.com/docs/build/build-metrics-intro?version=2) defined in your dbt project come along when converting MetricFlow to Hex as measures in Hex semantic models. This is the recommended way to consume dbt Metrics in Hex.

#### Querying directly (legacy integration)[​](#querying-directly-legacy-integration "Direct link to Querying directly (legacy integration)")

Alternatively, you can query the dbt Semantic Layer API directly through data connection configuration. This supports [dbt Semantic layer cells](/docs/explore-data/cells/data-cells/dbt-metrics-cells) in Hex projects. For setup and limitations, see [dbt Semantic Layer integration](/docs/connect-to-data/data-connections/dbt-integration#enable-dbt-semantic-layer-legacy-integration).

This integration is **deprecated** in favor of converting the underlying MetricFlow definitions into Hex semantic models. Using the legacy integration with dbt Semantic Layer on a Hex data connection **breaks** prepared statements required by Explore's no-code filtering.

#### On this page

* [dbt metadata](#dbt-metadata)
* [dbt Semantic Layer](#dbt-semantic-layer)
  + [MetricFlow](#metricflow)
  + [Metrics](#metrics)