Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 管理分群資料表

在 BigQuery 建立分群資料表後，您可以控管存取權限、查看屬性，並隨著查詢模式變化調整分群資料欄。本文說明如何控管分群資料表的存取權、取得相關資訊、列出資料集中的分群資料表，以及修改分群規格。

如要瞭解分群資料表，請參閱「[分群資料表簡介](https://docs.cloud.google.com/bigquery/docs/clustered-tables?hl=zh-tw)」。如要建立分群資料表，請參閱「[建立分群資料表](https://docs.cloud.google.com/bigquery/docs/creating-clustered-tables?hl=zh-tw)」。

## 事前準備

如要取得資料表相關資訊，您必須具備 `bigquery.tables.get` 權限。下列預先定義的 IAM 角色包含 `bigquery.tables.get` 權限：

* `roles/bigquery.metadataViewer`
* `roles/bigquery.dataViewer`
* `roles/bigquery.dataOwner`
* `roles/bigquery.dataEditor`
* `roles/bigquery.admin`

此外，如果使用者具備 `bigquery.datasets.create` 權限，則在建立資料集時，會獲得該資料集的 `bigquery.dataOwner` 存取權。`bigquery.dataOwner` 存取權可讓使用者取得資料集裡的資料表相關資訊。

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 控管分群資料表的存取權

如要設定資料表和檢視表的存取權，您可以將[預先定義或自訂 IAM 角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw)授予下列其中一項資源的主體：

* Resource Manager 資源，例如專案、資料夾或組織。資源中的所有資料表和檢視表都會沿用資源授予的角色。舉例來說，如果您將專案中的角色授予主體，該主體就會具備適用於專案中所有資料集、資料表和檢視表的權限。如要進一步瞭解 Resource Manager 資源，請參閱「[關於資源階層](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy?hl=zh-tw)」。
* 資料集。資料集中的所有資料表和檢視表都會繼承資料集授予的角色。
* 資料表或檢視表。在資料表或檢視表上授予的角色，僅適用於該特定資料表或檢視表。

如要進一步瞭解如何設定 BigQuery 資源的存取權，請參閱「[使用 IAM 控管資源存取權](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)」。

您也可以使用下列方法，限制資料表中的資料存取權：

* [資料欄層級安全防護機制](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)
* [資料欄遮蓋](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro?hl=zh-tw)
* [資料列層級安全性](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw)

## 取得分群資料表的相關資訊

選取下列選項之一：

### 控制台

1. 前往 Google Cloud 控制台的「Explorer」窗格。
2. 展開專案和資料集，然後按一下要查看的資料表。
3. 點按「Details」(詳細資料) 分頁標籤。

   系統會顯示資料表的詳細資料，包括分群欄。

### SQL

如果是分群資料表，您可以查詢 [`INFORMATION_SCHEMA.COLUMNS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-columns?hl=zh-tw)中的 `CLUSTERING_ORDINAL_POSITION` 資料欄，找出資料表分群資料欄中資料欄的 1 索引偏移：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   CREATE TABLE mydataset.data (column1 INT64, column2 INT64)
   CLUSTER BY column1, column2;
   SELECT
     column_name, clustering_ordinal_position
   FROM
     mydataset.INFORMATION_SCHEMA.COLUMNS;
   ```
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

`column1` 的叢集序數位置為 1，`column2` 則為 2。如要查看更多資料表中繼資料，請前往 [`INFORMATION_SCHEMA`](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw) 的 `TABLES`、`TABLE_OPTIONS`、`COLUMNS` 和 `COLUMN_FIELD_PATH` 檢視畫面。

### bq

發出 `bq show` 指令以顯示所有資料表資訊。使用 `--schema` 旗標可以只顯示資料表結構定義資訊。`--format` 旗標可用來控制輸出內容。

如果您要取得非預設專案中資料表的相關資訊，請使用下列格式將專案 ID 新增至資料集：`project_id:dataset`。

```
bq show \
    --schema \
    --format=prettyjson \
    PROJECT_ID:DATASET.TABLE
```

更改下列內容：

* `PROJECT_ID`：專案 ID
* `DATASET`：資料集名稱
* `TABLE`：資料表名稱。

範例：

輸入下列指令，顯示 `mydataset` 中 `myclusteredtable` 的所有相關資訊。`mydataset` 在您的預設專案中。

```
bq show --format=prettyjson mydataset.myclusteredtable
```

輸出應如下所示：

```
{
  "clustering": {
    "fields": [
      "customer_id"
    ]
  },
...
}
```

### API

呼叫 [`bigquery.tables.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get?hl=zh-tw) 方法，並提供所有相關參數。

## 列出資料集內的分群資料表

列出分群資料表所需的權限和步驟，與標準資料表相同。詳情請參閱「[列出資料集中的資料表](https://docs.cloud.google.com/bigquery/docs/tables?hl=zh-tw#list_tables_in_a_dataset)」。

## 修改分群規格

您可以變更或移除資料表的分群規格，或變更分群資料表中的分群資料欄組合。如果資料表使用連續串流資料即時插入，則無法輕易透過其他方法替換，因此這種更新分群欄組合的方法非常實用。

請按照下列步驟，將新的分群規格套用至未分區或分區資料表。

1. 在 bq 工具中，更新資料表的叢集規格，以符合新的叢集：

   ```
    bq update --clustering_fields=CLUSTER_COLUMN DATASET.ORIGINAL_TABLE
   ```

   更改下列內容：

   * `CLUSTER_COLUMN`：要分群的資料欄，例如 `mycolumn`
   * `DATASET`：資料表所在資料集的名稱，例如 `mydataset`
   * `ORIGINAL_TABLE`：原始資料表的名稱，例如 `mytable`

   您也可以呼叫 `tables.update` 或 `tables.patch` API 方法，[修改叢集規格](https://docs.cloud.google.com/bigquery/docs/manage-clustered-tables?hl=zh-tw#modifying-cluster-spec)。
2. 如要根據新的分群規格將所有資料列分群，請執行下列 `UPDATE` 陳述式：

   ```
   UPDATE DATASET.ORIGINAL_TABLE SET CLUSTER_COLUMN=CLUSTER_COLUMN WHERE true
   ```

   **注意：**如果將新的分群規格套用至長期儲存空間中的資料表，則資料表會改回使用中儲存空間定價。詳情請參閱[儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)。

## 後續步驟

* 如要瞭解如何查詢分群資料表，請參閱「[查詢分群資料表](https://docs.cloud.google.com/bigquery/docs/querying-clustered-tables?hl=zh-tw)」。
* 如需 BigQuery 中的分區資料表支援總覽，請參閱[分區資料表簡介](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw)一文。
* 如要瞭解如何建立分區資料表，請參閱「[建立分區資料表](https://docs.cloud.google.com/bigquery/docs/creating-partitioned-tables?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]