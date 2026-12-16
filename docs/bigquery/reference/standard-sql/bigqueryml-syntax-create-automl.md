* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback




Stay organized with collections

Save and categorize content based on your preferences.

# The CREATE MODEL statement for AutoML models

This document describes the `CREATE MODEL` statement for creating
[AutoML classification and regression models](/gemini-enterprise-agent-platform/machine-learning/tabular-data/classification-regression/overview)
in BigQuery by using SQL. Alternatively, you can use the
Google Cloud console user interface to
[create a model by using a UI](/bigquery/docs/create-machine-learning-model-console)
([Preview](https://cloud.google.com/products#product-launch-stages)) instead of constructing the SQL
statement yourself. AutoML lets you quickly build large-scale
machine learning models on tabular data.

You can use AutoML regressor models with the
[`ML.PREDICT` function](/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
to perform [regression](/bigquery/docs/regression-overview), and you can use
AutoML classifier models with the `ML.PREDICT` function to
perform [classification](/bigquery/docs/classification-overview). You can use
both types of AutoML models with the
`ML.PREDICT` function
to perform [anomaly detection](/bigquery/docs/anomaly-detection-overview).

BigQuery ML uses the default values for
[AutoML training options](/gemini-enterprise-agent-platform/machine-learning/tabular-data/classification-regression/train-model),
including [data splitting](/gemini-enterprise-agent-platform/machine-learning/tabular-data/data-splits) and
[optimization functions](/gemini-enterprise-agent-platform/machine-learning/tabular-data/classification-regression/train-model#optimization-objectives).

For more information about supported SQL statements and functions for this
model, see
[End-to-end user journeys for ML models](/bigquery/docs/e2e-journey).

## `CREATE MODEL` syntax

```
{CREATE MODEL | CREATE MODEL IF NOT EXISTS | CREATE OR REPLACE MODEL}
model_name
OPTIONS(model_option_list)
AS query_statement

model_option_list:
MODEL_TYPE = { 'AUTOML_REGRESSOR' | 'AUTOML_CLASSIFIER' }
    [, BUDGET_HOURS = float64_value ]
    [, OPTIMIZATION_OBJECTIVE = { string_value | struct_value } ]
    [, INPUT_LABEL_COLS = string_array ]
    [, DATA_SPLIT_COL = string_value ]
    [, KMS_KEY_NAME = string_value ]
```

### `CREATE MODEL`

Creates and trains a new model in the specified dataset. If the model name
exists, `CREATE MODEL` returns an error.

### `CREATE MODEL IF NOT EXISTS`

Creates and trains a new model only if the model doesn't exist in the
specified dataset.

### `CREATE OR REPLACE MODEL`

Creates and trains a model and replaces an existing model with the same name in
the specified dataset.

### `model_name`

The name of the model you're creating or replacing. The model
name must be unique in the dataset: no other model or table can have the same
name. The model name must follow the same naming rules as a
BigQuery table. A model name can:

* Contain up to 1,024 characters
* Contain letters (upper or lower case), numbers, and underscores

`model_name` is case-sensitive.

If you don't have a default project configured, then you must prepend the
project ID to the model name in the following format, including backticks:

`[PROJECT\_ID].[DATASET].[MODEL]`

For example, `myproject.mydataset.mymodel`.

### `MODEL_TYPE`

**Syntax**

```
MODEL_TYPE = { 'AUTOML_REGRESSOR' | 'AUTOML_CLASSIFIER' }
```

**Description**

Specifies the model type. This option is required.

**Arguments**

This option accepts the following values:

* `AUTOML_REGRESSOR`: This creates a regression model that uses a label column
  with a numeric data type.
* `AUTOML_CLASSIFIER`: This creates a classification model that uses a label
  column with either a string or a numeric data type.

### `BUDGET_HOURS`

**Syntax**

`BUDGET_HOURS = float64_value`

**Description**

Sets the training budget in hours for AutoML training.

After training an AutoML model, BigQuery ML
compresses the model to ensure it is small enough to import, which can take up
to 50% of the training time. The time to compress the model is not included
in the training budget time.

**Arguments**

A `FLOAT64` value between `1.0` and `72.0`. The default value is `1.0`.

### `OPTIMIZATION_OBJECTIVE`

**Syntax**

`OPTIMIZATION_OBJECTIVE = { string_value | struct_value }`

**Description**

Sets the optimization objective function to use for AutoML
training.

For more details on the optimization objective functions, see the
[AutoML documentation](/gemini-enterprise-agent-platform/machine-learning/tabular-data/classification-regression/train-model#optimization-objectives).

**Arguments**

This option can be specified as a `STRING` or `STRUCT` value.

This option accepts the following string values for optimization objective
functions:

* For regression:
  + `MINIMIZE_RMSE`(default)
  + `MINIMIZE_MAE`
  + `MINIMIZE_RMSLE`
* For binary classification:
  + `MAXIMIZE_AU_ROC`(default)
  + `MINIMIZE_LOG_LOSS`
  + `MAXIMIZE_AU_PRC`
  + `MAXIMIZE_PRECISION_AT_RECALL`
  + `MAXIMIZE_RECALL_AT_PRECISION`
* For multiclass classification:
  + `MINIMIZE_LOG_LOSS`

For example:

```
OPTIMIZATION_OBJECTIVE = 'MAXIMIZE_AU_ROC'
```

For binary classification models, you can alternatively specify a struct value
for this option. The struct must contain a `STRING` value and a `FLOAT64` value
in one of the following combinations:

* The string value is `MAXIMIZE_PRECISION_AT_RECALL` and the float value
  specifies the fixed recall value, which must be in the range of `[0,1]`.
* The string value is `MAXIMIZE_RECALL_AT_PRECISION` and the float value
  specifies the fixed precision value, which must be in the range of `[0,1]`.

For example:

```
OPTIMIZATION_OBJECTIVE = STRUCT('MAXIMIZE_PRECISION_AT_RECALL', 0.3)
```

### `INPUT_LABEL_COLS`

**Syntax**

`INPUT_LABEL_COLS = string_array`

**Description**

The name of the label column in the training data. The label column contains the
expected machine learning result for the given record. For example, in a spam
detection dataset, the label column value would probably be either `spam` or
`not spam`. In a rainfall dataset, the label column value might be the amount
of rain that fell during a certain period.

**Arguments**

A one-element `ARRAY` of string values. Defaults to `label`.

Supported data types for `input_label_cols` include the following:

| `Model type` | `Supported label types` |
| --- | --- |
| `automl_regressor` | [`INT64`](/bigquery/docs/reference/standard-sql/data-types#integer_types)  [`NUMERIC`](/bigquery/docs/reference/standard-sql/data-types#numeric_type)  [`BIGNUMERIC`](/bigquery/docs/reference/standard-sql/data-types#bignumeric_type)  [`FLOAT64`](/bigquery/docs/reference/standard-sql/data-types#floating_point_types) |
| `automl_classifier` | Any [groupable](/bigquery/docs/reference/standard-sql/data-types#data_type_properties) data type |

### `DATA_SPLIT_COL`

**Syntax**

`DATA_SPLIT_COL = string_value`

**Description**

The name of the column to use to sort input data into the training, validation,
or test set. Defaults to
[random splitting](/gemini-enterprise-agent-platform/machine-learning/tabular-data/data-splits#default-data-split).

For `AUTOML_CLASSIFIER` models, automatic random splitting doesn't guarantee
that the `TRAIN` set contains every unique label value from the input data,
especially for infrequent labels. If the `TRAIN` set is missing one or more
labels, model training fails with the error
`Splitting is resulting in a training set that does not contain all the labels`.
To ensure that all label values appear in the `TRAIN` set, use
`DATA_SPLIT_COL` to split your data manually.

**Arguments**

The string value must be the name of one of the columns in the training data.
This column must have either a timestamp or string data type. This column is
passed directly to AutoML.

If you use a string column, rows are assigned to the appropriate dataset based
on the column's value, which must be one of the following options:

* `TRAIN`
* `VALIDATE`
* `TEST`
* `UNASSIGNED`

For more information about how to use these values, see
[Manual split](/gemini-enterprise-agent-platform/machine-learning/tabular-data/data-splits#classification-manual).

Timestamp columns are used to perform a
[chronological split](/gemini-enterprise-agent-platform/machine-learning/tabular-data/data-splits#classification-time).

### `KMS_KEY_NAME`

**Syntax**

`KMS_KEY_NAME = string_value`

**Description**

The Cloud Key Management Service [customer-managed encryption key (CMEK)](/kms/docs/cmek) to
use to encrypt the model.

**Arguments**

A `STRING` value containing the fully-qualified name of the CMEK. For example,

```
'projects/my_project/locations/my_location/keyRings/my_ring/cryptoKeys/my_key'
```

## Supported data types for input columns

For columns other than the label column, any
[groupable](/bigquery/docs/reference/standard-sql/data-types#data_type_properties)
data type is supported. Numeric BigQuery columns are always
treated as numeric features. For all other column types, AutoML
inspects the column values to determine the feature column type.

| `BigQuery type` | `AutoML type` |
| --- | --- |
| [`INT64`](/bigquery/docs/reference/standard-sql/data-types#integer_types)  [`NUMERIC`](/bigquery/docs/reference/standard-sql/data-types#numeric_type)  [`BIGNUMERIC`](/bigquery/docs/reference/standard-sql/data-types#bignumeric_type)  [`FLOAT64`](/bigquery/docs/reference/standard-sql/data-types#floating_point_types) | [`NUMERIC`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#numeric-transf) |
| [`BOOL`](/bigquery/docs/reference/standard-sql/data-types#boolean_type) | [`CATEGORICAL`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#categorical-transf) |
| [`STRING`](/bigquery/docs/reference/standard-sql/data-types#string_type)  [`BYTES`](/bigquery/docs/reference/standard-sql/data-types#bytes_type) | [`NUMERIC`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#numeric-transf), [`TIMESTAMP`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#timestamp), [`CATEGORICAL`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#categorical-transf), or [`TEXT`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#text-transf), auto-selected by AutoML based on the column values. A column is treated as `NUMERIC` if more than half of its non-`NULL` values can be parsed as numbers, for example zero-padded codes such as `'012478'`, unless the number of distinct values is very small relative to the number of rows. |
| [`TIMESTAMP`](/bigquery/docs/reference/standard-sql/data-types#timestamp_type)  [`DATETIME`](/bigquery/docs/reference/standard-sql/data-types#datetime_type)  [`TIME`](/bigquery/docs/reference/standard-sql/data-types#time_type)  [`DATE`](/bigquery/docs/reference/standard-sql/data-types#date_type) | Either [`TIMESTAMP`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#timestamp), [`CATEGORICAL`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#categorical-transf), or [`TEXT`](/gemini-enterprise-agent-platform/machine-learning/datasets/data-types-tabular#text-transf), auto-selected by AutoML. |

To force a column with numeric values to be treated as categorical, make the
values non-numeric, for example by adding a letter prefix with
`CONCAT('p', CAST(col AS STRING))`. Casting a numeric column to a
BigQuery string isn't enough, because the string values can
still be parsed as numbers. Don't add spaces to the values, because a column
in which more than 10% of the values contain a space is treated as `TEXT`.
Apply the same expression in both the `CREATE MODEL` query and the
`ML.PREDICT` input query.

If a `STRING` column is treated as `NUMERIC`, `ML.PREDICT` returns an error
for input values that can't be parsed as numbers. This includes `NULL` values,
because BigQuery ML passes a `NULL` in a `STRING` column to the
model as the placeholder string `_null_filler`.

Arrays of supported types are allowed and remain arrays during
AutoML training.

## Locations

For information about supported locations, see
[Locations for non-remote models](/bigquery/docs/locations#locations-for-non-remote-models).

## Limitations

AutoML models have the following limitations:

* The input data to AutoML must be between 1,000 and
  200,000,000 rows, and must be less than 100 GB.
* `Global` region customer-managed encryption keys (CMEKs) and multi-region
  CMEKs, for example `eu` or `us`, are not supported.
* BigQuery ML AutoML models aren't visible
  in the AutoML user interface, and aren't available for
  batch or online predictions in AutoML.
* The [default maximum number of concurrent training jobs](/gemini-enterprise-agent-platform/models/quotas)
  is 5. Raising the Gemini Enterprise Agent Platform quota does not modify this quota. If you
  receive the error `Too many AutoML training queries have been issued within
  a short period of time`, you can submit a request to raise the maximum number
  of concurrent training jobs. To request an increase, email
  bqml-feedback@google.com with your project ID and the details of your request.
* Column names for feature columns must be 125 characters or fewer.
* For `AUTOML_CLASSIFIER` models, the `label` column can contain up to 1,000 unique values; that is, the number of classes is less than or equal to 1,000. If you need to classify into more than 1,000 labels, contact [bqml-feedback@google.com](mailto:bqml-feedback@google.com).

## `CREATE MODEL` example

The following example creates a model named `mymodel` in `mydataset` in your
default project. It uses the public `nyc-tlc.yellow.trips` taxi trip data
available in BigQuery. The job takes approximately 3 hours to
complete, including training, model compression, temporary data movement (to
AutoML), and setup tasks.

Create the model:

```
CREATE OR REPLACE MODEL `project_id.mydataset.mymodel`
       OPTIONS(model_type='AUTOML_REGRESSOR',
               input_label_cols=['fare_amount'],
               budget_hours=1.0)
AS SELECT
  (tolls_amount + fare_amount) AS fare_amount,
  pickup_longitude,
  pickup_latitude,
  dropoff_longitude,
  dropoff_latitude,
  passenger_count
FROM `nyc-tlc.yellow.trips`
WHERE ABS(MOD(FARM_FINGERPRINT(CAST(pickup_datetime AS STRING)), 100000)) = 1
AND
  trip_distance > 0
  AND fare_amount >= 2.5 AND fare_amount <= 100.0
  AND pickup_longitude > -78
  AND pickup_longitude < -70
  AND dropoff_longitude > -78
  AND dropoff_longitude < -70
  AND
```