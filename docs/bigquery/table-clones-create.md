Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 建立資料表副本

本文說明如何使用 [`CREATE TABLE CLONE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#create_table_clone_statement) SQL 陳述式、[`bq cp`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_cp) 指令或 [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert?hl=zh-tw) API 呼叫，將資料表複製到[資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw)。本文適用於熟悉[資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw)的使用者。

## 權限與角色

本節說明建立資料表副本所需的 [Identity and Access Management (IAM) 權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bq-permissions)，以及授予這些權限的[預先定義 IAM 角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery)。

### 權限

如要建立資料表副本，您必須具備下列權限：

| **權限** | **資源** |
| --- | --- |
| 符合下列所有條件：   `bigquery.tables.get`  `bigquery.tables.getData` | 要複製的資料表。 |
| `bigquery.tables.create`  `bigquery.tables.updateData` | 包含資料表副本的資料集。 |

### 角色

提供必要權限的預先定義 BigQuery 角色如下：

| **角色** | **資源** |
| --- | --- |
| 下列任一項：   `bigquery.dataViewer`  `bigquery.dataEditor`  `bigquery.dataOwner`  `bigquery.admin` | 要複製的資料表。 |
| 下列任一項：   `bigquery.dataEditor`  `bigquery.dataOwner`  `bigquery.admin` | 包含新資料表副本的資料集。 |

## 建立資料表副本

使用 GoogleSQL、bq 指令列工具或 BigQuery API 建立資料表副本。

您無法建立檢視表、materialized view 或外部資料表的複製版本，也無法使用複製作業將資料附加至現有資料表。此外，複製作業也會排除寫入最佳化儲存空間或時間回溯中的資料，而且您無法複製資料集[時間回溯](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)視窗以外的資料表資料。詳情請參閱「[資料表副本限制](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw#limitations)」。

### SQL

如要建立資料表副本，請使用 [CREATE TABLE CLONE](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#create_table_clone_statement) 陳述式。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   CREATE TABLE
   myproject.myDataset_backup.myTableClone
   CLONE myproject.myDataset.myTable;
   ```
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

更改下列內容：

* `PROJECT` 是目標專案的專案 ID。這個專案必須與包含要複製資料表的專案位於同一個組織。
* `DATASET` 是目標資料集的名稱。這個資料集必須與包含要複製資料表的資料集位於相同區域。
* `CLONE_NAME` 是您要建立的資料表副本名稱。

### bq

使用 [`bq cp`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_cp) 指令，並加上 `--clone` 旗標：

[前往 Cloud Shell](https://console.cloud.google.com/bigquery?cloudshell=true&hl=zh-tw)

```
bq cp --clone --no_clobber project1:myDataset.myTable PROJECT:DATASET.CLONE_NAME
```

更改下列內容：

* `PROJECT` 是目標專案的專案 ID。這個專案必須與包含要複製資料表的專案位於相同組織。
* `DATASET` 是目標資料集的名稱。這個資料集必須與包含要複製資料表的資料集位於相同區域。如果資料集與要複製的資料表所在資料集不在相同區域，系統會複製整個資料表。
* `CLONE_NAME` 是您要建立的資料表副本名稱。

必須使用 `--no_clobber` 旗標。

如果要在基礎資料表所在的專案中建立複製，可以略過指定專案，如下所示：

```
bq cp --clone --no_clobber myDataset.myTable DATASET.CLONE_NAME
```

### API

呼叫 [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert?hl=zh-tw) 方法，並將 `operationType` 欄位設為 `CLONE`：

| **參數** | **值** |
| --- | --- |
| `projectId` | 執行工作的專案 ID。 |
| 要求主體 | ``` {   "configuration": {     "copy": {       "sourceTables": [         {           "projectId": "myProject",           "datasetId": "myDataset",           "tableId": "myTable"         }       ],       "destinationTable": {         "projectId": "PROJECT",         "datasetId": "DATASET",         "tableId": "CLONE_NAME"       },       "operationType": "CLONE",       "writeDisposition": "WRITE_EMPTY",     }   } } ``` |

更改下列內容：

* `PROJECT` 是目標專案的專案 ID。這個專案必須與包含要複製資料表的專案位於同一個組織。
* `DATASET` 是目標資料集的名稱。這個資料集必須與包含要複製資料表的資料集位於相同區域。如果資料集與要複製的資料表所在資料集不在相同區域，系統會複製整個資料表。
* `CLONE_NAME` 是您要建立的資料表副本名稱。

## 存取控管

建立資料表副本時，系統會按照下列方式設定資料表副本的存取權：

* [資料列層級存取權政策](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw)會從基礎資料表複製到資料表副本。
* [資料欄層級存取權政策](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)會從基礎資料表複製到資料表副本。
* [資料表層級存取權](https://docs.cloud.google.com/bigquery/docs/table-access-controls-intro?hl=zh-tw)的判定方式如下：

  + 如果資料表副本覆寫現有資料表，則會保留現有資料表的資料表層級存取權。[標記](https://docs.cloud.google.com/bigquery/docs/tags?hl=zh-tw)不會從基礎資料表複製。
  + 如果資料表副本是新資源，則資料表副本的資料表層級存取權，取決於建立資料表副本的資料集存取權政策。此外，[標記](https://docs.cloud.google.com/bigquery/docs/tags?hl=zh-tw)也會從基礎資料表複製到資料表副本。

## 後續步驟

* 建立資料表副本後，您就能像使用標準資料表一樣使用副本。詳情請參閱「[管理資料表](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-15 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-15 (世界標準時間)。"],[],[]]