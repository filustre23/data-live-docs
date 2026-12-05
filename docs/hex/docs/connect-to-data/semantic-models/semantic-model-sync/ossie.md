On this page

# Syncing from Apache Ossie

[Apache Ossie](https://ossie.apache.org/) is an open, vendor-neutral specification for defining semantic models in YAML.

info

* Available on the Team and Enterprise [plans](https://hex.tech/pricing/).
* Requires the [Hex CLI](/docs/api-integrations/cli#installation) and a [workspace token](/docs/api-integrations/api/overview#workspace-tokens) to sync.

Use the [Hex CLI](/docs/api-integrations/cli), locally or in CI, to convert and sync Ossie semantic model files with [Hex Context Sync](/docs/agent-management/context-management/context-sync).

## Concepts[​](#concepts "Direct link to Concepts")

To effectively leverage your Ossie models within Hex, check how key concepts translate between the two platforms.

| Ossie | Hex |
| --- | --- |
| semantic model | semantic project |
| dataset | model |
| field | dimension |
| metric | measure |
| relationship | join |

## Prepare the Ossie file for conversion[​](#prepare-the-ossie-file-for-conversion "Direct link to Prepare the Ossie file for conversion")

To get started, you need an Ossie semantic model document, such as `my-semantic-model.ossie.yaml`. For dbt projects, the Hex CLI can convert a semantic manifest to Hex through Ossie in one command; see [dbt conversion](#dbt). For other formats, the Ossie project maintains [reference converters](https://github.com/apache/ossie-converters) that you can use to create an Ossie document first.

The converter expects a single Ossie document that follows the [latest specification](https://github.com/apache/ossie/blob/main/core-spec/spec.md) (`0.3.0.dev0`).

my-semantic-model.ossie.yaml

```
version: 0.3.0.dev0



name: my_semantic_model



datasets:



- name: opportunities



source: b2b_demo_data.prod.dim_opportunities



primary_key:



- opportunity_id



fields:



- name: opportunity_id



datatype: String



expression:



sql: opportunity_id



- name: account_id



datatype: String



expression:



sql: account_id



- name: created_date



datatype: Date



expression:



sql: created_date



- name: accounts



source: b2b_demo_data.prod.dim_accounts



primary_key:



- account_id



fields:



- name: account_id



datatype: String



expression:



sql: account_id



- name: account_name



datatype: String



expression:



sql: account_name



relationships:



- name: opportunities__accounts



from: opportunities



to: accounts



from_columns:



- account_id



to_columns:



- account_id



metrics:



- name: opportunity_count



datatype: Integer



expression:



sql: COUNT(DISTINCT opportunities.opportunity_id)
```

Before converting, check that:

* **The document uses `version: 0.3.0.dev0`.** Breaking changes between versions can cause an `Invalid Ossie document` error. See [Migrating earlier document shapes](https://github.com/apache/ossie/blob/main/core-spec/spec.md#migrating-earlier-document-shapes) to update older files.
* **Every field and metric has a `datatype`.** Supported values are `String`, `Integer`, `Decimal`, `Float`, `Boolean`, `Date`, `Time`, `DateTime`, `DateTimeTz`, and `Opaque`. Without datatype annotations, the conversion succeeds with warnings and falls back to default types.
* **Metric expressions reference fields defined on a dataset, not raw warehouse columns.** References to undefined fields are reported as errors and the affected measures are skipped.

## Convert and review locally[​](#convert-and-review-locally "Direct link to Convert and review locally")

Conversion runs locally and doesn't require a workspace token. To inspect the converted files before syncing to Hex, run `hex context semantic-project convert` with the Ossie file as the input and a local folder as the output:

```
hex context semantic-project convert \



--from ossie \



--to hex \



--input ./my-semantic-model.ossie.yaml \



--output ./tmp
```

The converter writes one Hex model file per Ossie dataset into a subfolder named after the Ossie model's `name`:

```
tmp/



└── my_semantic_model/



├── accounts.yml



└── opportunities.yml
```

The first time you run the command, the CLI downloads the conversion tooling and prompts you to confirm. In CI environments, the download happens automatically.

| Flag | Description |
| --- | --- |
| `--from <format>` | Source format. Use `ossie`. |
| `--to <format>` | Destination format. Use `hex`. |
| `-i`, `--input <path>` | Path to the Ossie file. |
| `-o`, `--output <path>` | Folder to write the converted Hex semantic model files to. |
| `--dialect <dialect>` | Ossie expression dialect to convert. Defaults to `ansi_sql`. |

### Review conversion problems[​](#review-conversion-problems "Direct link to Review conversion problems")

When the conversion finishes, the CLI prints a count of errors and warnings. Files are still written when there are errors, but anything that failed to convert is left out of the output. Add `-v` to print a grouped summary of every problem. Add `-vv` to print every problem individually:

```
hex context semantic-project convert \



--from ossie \



--to hex \



--input ./my-semantic-model.ossie.yaml \



--output ./tmp \



-v
```

Common problems include:

| Message | How to resolve |
| --- | --- |
| `A datatype is required in Hex; a default was used.` | Add a `datatype` to the field or metric. Until you do, a default type is applied. |
| `Metric expression references field not in semantic model` | Define the referenced column as a field on the dataset, or update the expression to use an existing field. |
| `Temporal role markers are not supported in Hex and were dropped.` | Add a temporal `datatype`, such as `Date` or `DateTime`, to the field that sets `is_time`. |

Re-run the conversion after you update the Ossie file. Converting into the same output folder overwrites existing model files, but doesn't delete files for datasets you've removed. Delete the output folder before converting to avoid syncing stale models.

## Configure Context Sync[​](#configure-context-sync "Direct link to Configure Context Sync")

After reviewing a local conversion, follow the [Context Sync](/docs/agent-management/context-management/context-sync) instructions to create a configuration file. You'll need a semantic project in Hex to sync into: [create a semantic project](/docs/connect-to-data/semantic-models/semantic-authoring/semantic-authoring-overview#create-a-semantic-project) with the **Hex** type, or use an existing one. Add an entry to `semanticProjects` with the input (`path`) set to the original Ossie file and the source format to Ossie (`convert.from: ossie`):

hex\_context.config.yaml

```
semanticProjects:



- id: <semantic-project-uuid>



path: ./my-semantic-model.ossie.yaml



convert:



from: ossie
```

The CLI converts the source locally to temporary Hex model files during `hex context preview`, so the configuration can point directly at the source file.

Follow the [semantic project configuration instructions](/docs/agent-management/context-management/context-sync#semantic-projects) to find the project `id`.

## Preview and publish[​](#preview-and-publish "Direct link to Preview and publish")

Follow the [Context Sync CLI instructions](/docs/agent-management/context-management/context-sync#sync-resources-with-the-cli) to authenticate, preview, and publish using the configuration above. Conversion happens during preview.

## Sync automatically in CI[​](#sync-automatically-in-ci "Direct link to Sync automatically in CI")

Follow the [Sync automatically in CI instructions](/docs/agent-management/context-management/context-sync#sync-automatically-in-ci) to set up authentication and your workflow. Use the configuration above with `convert.from: ossie` so Context Sync handles conversion during preview.

### Sync from GitHub[​](#sync-from-github "Direct link to Sync from GitHub")

Follow the [Sync from GitHub instructions](/docs/agent-management/context-management/context-sync#sync-from-github). The action reads the configuration above and handles conversion; no separate conversion step is needed.

### Sync from other CI providers[​](#sync-from-other-ci-providers "Direct link to Sync from other CI providers")

Follow the [Sync from other CI providers instructions](/docs/agent-management/context-management/context-sync#sync-from-other-ci-providers) using the configuration above. The CLI handles conversion during preview.

## Vendor-specific conversion[​](#vendor-specific-conversion "Direct link to Vendor-specific conversion")

Hex also provides support for some vendor-specific conversion paths.

### dbt[​](#dbt "Direct link to dbt")

See our [dbt conversion guide](/docs/connect-to-data/semantic-models/semantic-model-sync/dbt-metricflow#convert-your-project) for step-by-step instructions on converting dbt Semantic Layer MetricFlow definitions to Hex with Apache Ossie.

#### On this page

* [Concepts](#concepts)
* [Prepare the Ossie file for conversion](#prepare-the-ossie-file-for-conversion)
* [Convert and review locally](#convert-and-review-locally)
  + [Review conversion problems](#review-conversion-problems)
* [Configure Context Sync](#configure-context-sync)
* [Preview and publish](#preview-and-publish)
* [Sync automatically in CI](#sync-automatically-in-ci)
  + [Sync from GitHub](#sync-from-github)
  + [Sync from other CI providers](#sync-from-other-ci-providers)
* [Vendor-specific conversion](#vendor-specific-conversion)
  + [dbt](#dbt)