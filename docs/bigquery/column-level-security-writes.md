Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 資料欄層級存取控管對寫入作業的影響

本文說明 BigQuery 資料欄層級存取控管對寫入作業 (例如 `INSERT`、`UPDATE`、`DELETE` 和 `MERGE`) 的影響。如需一般資訊，請參閱「[BigQuery 資料欄層級存取控管簡介](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)」。

由於資料欄層級安全性仰賴 Fine-Grained Reader 權限，寫入作業的權限需求取決於作業是否需要在寫入前讀取現有資料欄資料。請考量下列事項：

* **插入。**這些作業通常不需要目標資料欄的讀取的權限，但寫入者必須具備適當的讀取的權限，才能查詢新寫入的資料。
* **更新、刪除和合併。**這些作業會檢查現有資料，因此需要掃描或評估資料欄的讀取的權限。

以下各節將詳細說明不同類型的寫入作業。本主題中的範例使用 `customers` 資料表，其架構如下：

| 欄位名稱 | 類型 | 模式 | 政策標記 |
| --- | --- | --- | --- |
| `user_id` | STRING | 必填 | `policy-tag-1` |
| `credit_score` | INTEGER | NULLABLE | `policy-tag-2` |
| `ssn` | STRING | NULLABLE | `policy-tag-3` |

## 使用 BigQuery data manipulation language (DML)

### 插入資料

對於 `INSERT` 陳述式，BigQuery 不會檢查掃描資料欄或更新資料欄上政策標記的精細讀取者權限。這是因為 `INSERT` 不需要讀取任何資料欄資料。不過，即使您成功將值插入沒有讀取的權限的資料欄，插入的值仍會受到保護。

### 刪除、更新及合併資料

對於 `DELETE`、`UPDATE` 和 `MERGE` 陳述式，BigQuery 會檢查掃描資料欄的「精細讀取者」權限。除非您加入 [`WHERE` 子句](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw#where_clause)，或其他需要查詢讀取資料的子句或子查詢，否則這些陳述式不會掃描資料欄。

### 正在載入資料

將資料 (例如從 Cloud Storage 或本機檔案) 載入資料表時，BigQuery 不會檢查目的地資料表資料欄的「精細讀取者」權限。這是因為載入資料時，不需要從目的地資料表讀取內容。

不過，如果載入工作在結構定義中指定政策標記，您需要額外的 Identity and Access Management (IAM) 權限。舉例來說，如果載入工作使用 `WRITE_TRUNCATE` 寫入配置，且包含現有政策標記來保留這些標記，您就需要這些權限。詳情請參閱「[從本機檔案或 Cloud Storage 載入](#loading)」。

串流至 BigQuery 的方式與 `LOAD` 和 `INSERT` 類似。即使沒有「精細讀取者」權限，您也可以透過 BigQuery 將資料串流至目的地資料表資料欄。

### 複製資料

如果是複製作業，BigQuery 會檢查使用者是否具備來源資料表的精細讀取者權限。BigQuery 不會檢查使用者是否具備目的地資料表中資料欄的「精細讀取者」權限。與 `LOAD`、`INSERT` 和串流一樣，複製作業完成後，除非您具備目的地資料表資料欄的精細讀取者權限，否則無法讀取剛寫入的資料。

## DML 範例

### `INSERT`

**範例：**

```
INSERT INTO customers VALUES('alice', 85, '123-456-7890');
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 不適用 | 否 |
| 已勾選資料欄 | 不適用 | `user_id` `credit_score` `ssn` |

### `UPDATE`

**範例：**

```
UPDATE customers SET credit_score = 0
  WHERE user_id LIKE 'alice%' AND credit_score < 30
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 是 | 否 |
| 已勾選資料欄 | `user_id` `credit_score` | `credit_score` |

### `DELETE`

**範例：**

```
DELETE customers WHERE credit_score = 0
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 是 | 否 |
| 已勾選資料欄 | `credit_score` | `user_id` `credit_score` `ssn` |

## 載入範例

### 從本機檔案或 Cloud Storage 載入

**範例：**

```
load --source_format=CSV samples.customers \
  ./customers_data.csv \
  ./customers_schema.json
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 不適用 | 否 |
| 已勾選資料欄 | 不適用 | `user_id` `credit_score` `ssn` |

BigQuery 不會檢查目的地資料欄的 `datacatalog.categories.fineGrainedGet` 權限，因此您不需要[精細讀取者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog?hl=zh-tw#datacatalog.categoryFineGrainedReader) (`roles/datacatalog.categoryFineGrainedReader`) 即可載入資料。不過，如果載入工作在目的地結構定義的 `policyTags` 欄位中明確包含政策標記，您必須具備下列 IAM 權限：

* 每個參照父項分類資源的 `datacatalog.taxonomies.get` 權限
* 目的地資料表的 `bigquery.tables.setCategory` 權限

舉例來說，即使載入工作使用 [`WRITE_TRUNCATE` 寫入處置](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw#JobConfigurationLoad.FIELDS.write_disposition)，並包含現有政策標記來保留這些標記，也必須遵守這項規定。[Data Catalog 檢視者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog?hl=zh-tw#datacatalog.viewer) (`roles/datacatalog.viewer`) 包含 `datacatalog.taxonomies.get` 權限，[BigQuery 資料擁有者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.dataOwner) (`roles/bigquery.dataOwner`) 則包含 `bigquery.tables.setCategory` 權限。如果沒有 `datacatalog.taxonomies.get` 權限，載入工作會失敗，並顯示包含 `User does not have permission to get taxonomy` 的 `Access Denied` 錯誤。

使用 `WRITE_APPEND` 寫入配置的載入工作，會保留目的地資料表上的現有政策標記。如果省略 `policyTags` 欄位或載入結構定義，這些載入工作就不需要任何權限。

### 串流

使用 BigQuery Storage Write API (REST) 或 Storage Write API (gRPC) 串流時，系統不會檢查任何政策標記。如果是 [BigQuery 變更資料擷取擷取作業](https://docs.cloud.google.com/bigquery/docs/change-data-capture?hl=zh-tw)，系統會檢查主鍵資料欄的政策標記。

## 文案範例

### 將資料附加至現有資料表

**範例：**

```
cp -a samples.customers samples.customers_dest
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 是 | 否 |
| 已勾選資料欄 | `customers.user_id` `customers.credit_score` `customers.ssn` | `customers_dest.user_id` `customers_dest.credit_score` `customers_dest.ssn` |

### 將查詢結果儲存至目的地資料表

**範例：**

```
query --use_legacy_sql=false \
--max_rows=0 \
--destination_table samples.customers_dest \
--append_table "SELECT * FROM samples.customers LIMIT 10;"
```

|  | 來源資料欄 | 更新資料欄 |
| --- | --- | --- |
| 是否已勾選政策標記，授予精細讀取者權限？ | 是 | 否 |
| 已勾選資料欄 | `customers.user_id` `customers.credit_score` `customers.ssn` | `customers_dest.user_id` `customers_dest.credit_score` `customers_dest.ssn` |





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-15 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-15 (世界標準時間)。"],[],[]]