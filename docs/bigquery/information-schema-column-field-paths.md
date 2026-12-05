Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# COLUMN\_FIELD\_PATHS 檢視表

`INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` 檢視表中的每一列，都代表一個頂層資料欄，或[巢狀](https://docs.cloud.google.com/bigquery/docs/nested-repeated?hl=zh-tw)於 `RECORD` (或 `STRUCT`) 資料欄中的資料欄。

## 所需權限

如要查詢 `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` 檢視表，您必須具備下列 Identity and Access Management (IAM) 權限：

* `bigquery.tables.get`
* `bigquery.tables.list`

下列每個預先定義的 IAM 角色都包含上述權限：

* `roles/bigquery.admin`
* `roles/bigquery.dataViewer`
* `roles/bigquery.dataEditor`
* `roles/bigquery.metadataViewer`

如要進一步瞭解 BigQuery 權限，請參閱「[使用 IAM 控管存取權](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 結構定義

查詢結果會為每個頂層資料欄或[巢狀](https://docs.cloud.google.com/bigquery/docs/nested-repeated?hl=zh-tw)於 `RECORD` (或 `STRUCT`) 資料欄中的資料欄，各包含一個資料列。

查詢 `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` 檢視表時，以[巢狀結構](https://docs.cloud.google.com/bigquery/docs/nested-repeated?hl=zh-tw)形式放置在 `RECORD` (或 `STRUCT`) 資料欄中的每個資料欄，在查詢結果中都會有一個相對應的資料列。

`INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` 檢視表具有下列結構定義：

| 資料欄名稱 | 資料類型 | 值 |
| --- | --- | --- |
| `table_catalog` | `STRING` | 資料集所屬專案的 ID。 |
| `table_schema` | `STRING` | 資料表所在資料集的名稱，也稱為 `datasetId`。 |
| `table_name` | `STRING` | 資料表或檢視表的名稱，也稱為 `tableId`。 |
| `column_name` | `STRING` | 頂層資料欄的名稱。 |
| `field_path` | `STRING` | 頂層資料欄的名稱，或[巢狀](https://docs.cloud.google.com/bigquery/docs/nested-repeated?hl=zh-tw)於 `RECORD` 或 `STRUCT` 資料欄中的資料欄路徑。 |
| `data_type` | `STRING` | 資料欄的 GoogleSQL [資料類型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types?hl=zh-tw)。 |
| `description` | `STRING` | 資料欄的說明。 |
| `collation_name` | `STRING` | [定序規格](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/collation-concepts?hl=zh-tw)的名稱 (如有)，否則為 `NULL`。   如果傳入 `STRUCT` 中的 `STRING`、`ARRAY<STRING>` 或 `STRING` 欄位，系統會傳回定序規格 (如有)；否則會傳回 `NULL`。 |
| `rounding_mode` | `STRING` | 將精確度和比例套用至參數化 `NUMERIC` 或 `BIGNUMERIC` 值時，所使用的四捨五入模式；否則，值為 `NULL`。 |
| `data_policies.name` | `STRING` | 附加至資料欄的資料政策清單，用於控管存取權和遮蓋。這個欄位為[預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages)。 |
| `data_governance_tags` | `ARRAY<STRUCT>` | 附加至資料欄或巢狀欄位的[資料治理標記](https://docs.cloud.google.com/bigquery/docs/tags?hl=zh-tw#data-governance-tags)清單，用於控管存取權和遮蓋。每個 `STRUCT` 都包含下列 `STRING` 欄位：  * `key`：命名空間標記鍵，格式為 `PROJECT_ID/TAG_KEY` 或 `ORGANIZATION_ID/TAG_KEY`。 * `value`：標記值的簡稱。 |
| `policy_tags` | `ARRAY<STRING>` | 附加至資料欄的政策標記清單。 |

為確保穩定性，建議您在資訊結構定義查詢中明確列出資料欄，而非使用萬用字元 (`SELECT *`)。明確列出資料欄可避免查詢因基礎結構定義變更而中斷。

## 範圍和語法

對這個檢視表執行查詢時，必須包含資料集或區域限定詞。如要查詢含有資料集限定詞的資料，您必須具備資料集的權限。如要查詢含有區域限定詞的資料，您必須具備專案權限。詳情請參閱「[語法](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#syntax)」。下表說明這個檢視畫面的區域和資源範圍：

| 檢視表名稱 | 資源範圍 | 區域範圍 |
| --- | --- | --- |
| `` [PROJECT_ID.]`region-REGION`.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS `` | 專案層級 | `REGION` |
| `[PROJECT_ID.]DATASET_ID.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` | 資料集層級 | 資料集位置 |

請更改下列內容：

* 選用：`PROJECT_ID`： Google Cloud 專案的 ID。如未指定，則會使用預設專案。
* `REGION`：任何[資料集區域名稱](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。例如：`` `region-us` ``。
* `DATASET_ID`：資料集 ID。詳情請參閱「[資料集限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#dataset_qualifier)」。**注意：**您必須使用[區域限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#region_qualifier)，才能查詢 `INFORMATION_SCHEMA` 檢視表。查詢執行位置必須與 `INFORMATION_SCHEMA` 檢視表的區域相符。

## 範例

以下範例會從 [`github_repos`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&%3Bd=github_repos&%3Bpage=dataset&hl=zh-tw) 資料集中的 `commits` 資料表，擷取 `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` 檢視表的中繼資料。這個資料集是 BigQuery [公開資料集方案](https://cloud.google.com/public-datasets/?hl=zh-tw)的一部分。

由於您要查詢的資料表位於另一個專案 (`bigquery-public-data`) 中，因此您應使用以下格式將專案 ID 新增至資料集：`` `project_id`.dataset.INFORMATION_SCHEMA.view ``；例如 `` `bigquery-public-data`.github_repos.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS ``。

`commits` 資料表包含下列巢狀和重複資料欄：

* `author`：巢狀結構 `RECORD` 資料欄
* `committer`：巢狀結構 `RECORD` 資料欄
* `trailer`：巢狀與重複的 `RECORD` 資料欄
* `difference`：巢狀與重複的 `RECORD` 資料欄

如要查看 `author` 和 `difference` 資料欄的中繼資料，請執行下列查詢。

**注意：** `INFORMATION_SCHEMA` 檢視表名稱會區分大小寫。

```
SELECT
  *
FROM
  `bigquery-public-data`.github_repos.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS
WHERE
  table_name = 'commits'
  AND (column_name = 'author' OR column_name = 'difference');
```

結果大致如下。為方便閱讀，結果會排除部分資料欄。

```
  +------------+-------------+---------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------+-------------+-------------+
  | table_name | column_name |     field_path      |                                                                      data_type                                                                      | description | policy_tags |
  +------------+-------------+---------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------+-------------+-------------+
  | commits    | author      | author              | STRUCT<name STRING, email STRING, time_sec INT64, tz_offset INT64, date TIMESTAMP>                                                                  | NULL        | 0 rows      |
  | commits    | author      | author.name         | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | author      | author.email        | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | author      | author.time_sec     | INT64                                                                                                                                               | NULL        | 0 rows      |
  | commits    | author      | author.tz_offset    | INT64                                                                                                                                               | NULL        | 0 rows      |
  | commits    | author      | author.date         | TIMESTAMP                                                                                                                                           | NULL        | 0 rows      |
  | commits    | difference  | difference          | ARRAY<STRUCT<old_mode INT64, new_mode INT64, old_path STRING, new_path STRING, old_sha1 STRING, new_sha1 STRING, old_repo STRING, new_repo STRING>> | NULL        | 0 rows      |
  | commits    | difference  | difference.old_mode | INT64                                                                                                                                               | NULL        | 0 rows      |
  | commits    | difference  | difference.new_mode | INT64                                                                                                                                               | NULL        | 0 rows      |
  | commits    | difference  | difference.old_path | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | difference  | difference.new_path | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | difference  | difference.old_sha1 | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | difference  | difference.new_sha1 | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | difference  | difference.old_repo | STRING                                                                                                                                              | NULL        | 0 rows      |
  | commits    | difference  | difference.new_repo | STRING                                                                                                                                              | NULL        | 0 rows      |
  +------------+-------------+---------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------+-------------+-------------+
```





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]