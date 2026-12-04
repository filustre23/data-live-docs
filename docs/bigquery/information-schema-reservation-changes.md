Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# RESERVATION\_CHANGES 檢視表

`INFORMATION_SCHEMA.RESERVATION_CHANGES` 檢視畫面包含管理專案中所有預留項目變更的近乎即時清單。每一列代表對單一預留項目的變更。詳情請參閱「[預留項目簡介](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)」。

**注意：**檢視區塊名稱 `INFORMATION_SCHEMA.RESERVATION_CHANGES` 和 `INFORMATION_SCHEMA.RESERVATION_CHANGES_BY_PROJECT` 是同義詞，可以交替使用。

## 必要權限

如要查詢 `INFORMATION_SCHEMA.RESERVATION_CHANGES` 檢視表，您必須具備專案的 `bigquery.reservations.list` Identity and Access Management (IAM) 權限。下列每個預先定義的 IAM 角色都包含必要權限：

* BigQuery 資源管理員 (`roles/bigquery.resourceAdmin`)
* BigQuery 資源編輯者 (`roles/bigquery.resourceEditor`)
* BigQuery 資源檢視者 (`roles/bigquery.resourceViewer`)
* BigQuery 使用者 (`roles/bigquery.user`)
* BigQuery 管理員 (`roles/bigquery.admin`)

如要進一步瞭解 BigQuery 權限，請參閱「[BigQuery IAM 角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 結構定義

`INFORMATION_SCHEMA.RESERVATION_CHANGES` 檢視表包含下列結構定義：

| 資料欄名稱 | 資料類型 | 值 |
| --- | --- | --- |
| `change_timestamp` | `TIMESTAMP` | 發生變更的時間。 |
| `project_id` | `STRING` | 管理專案的 ID。 |
| `project_number` | `INTEGER` | 管理專案的編號。 |
| `reservation_name` | `STRING` | 使用者提供的預留項目名稱。 |
| `ignore_idle_slots` | `BOOL` | 如果設為 false，使用這個預留項目的任何查詢，都能使用其他運算能力承諾使用合約中未使用的閒置運算單元。 |
| `action` | `STRING` | 預留項目發生的事件類型。可以是 `CREATE`、`UPDATE` 或 `DELETE`。 |
| `slot_capacity` | `INTEGER` | 預留項目的基準運算單元數量。 |
| `user_email` | `STRING` | 執行變更的使用者電子郵件地址，或[員工身分聯盟](https://docs.cloud.google.com/iam/docs/workforce-identity-federation?hl=zh-tw)的主體。`google`，瞭解 Google 進行的變更。如果電子郵件地址不明，則為 `NULL`。 |
| `target_job_concurrency` | `INTEGER` | 可同時執行的查詢數量目標，受限於可用資源。如果設為零，系統會根據可用資源自動計算這個值。 |
| `autoscale` | `STRUCT` | 預留項目的自動調度資源容量資訊。欄位包括：   * `current_slots`：透過自動調度資源功能新增至預留項目的運算單元數量。   **注意：**使用者減少 `max_slots` 後，可能需要一段時間才能傳播，因此 `current_slots` 可能會維持原始值，並在短時間內 (不到一分鐘) 大於 `max_slots`。 * `max_slots`：自動調度資源功能可新增至預留項目的運算單元數量上限。 |
| `edition` | `STRING` | 與這項預留項目相關聯的版本。如要進一步瞭解版本，請參閱「[BigQuery 版本簡介](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)」。 |
| `primary_location` | `STRING` | 預留項目主要副本的目前位置。只有使用[代管災難復原功能](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery?hl=zh-tw)的預留項目，才會設定這個欄位。 |
| `secondary_location` | `STRING` | 預留項目次要副本目前的位置。只有使用[代管災難復原功能](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery?hl=zh-tw)的預留項目，才會設定這個欄位。 |
| `original_primary_location` | `STRING` | 最初建立預留項目的位置。 |
| `labels` | `RECORD` | 與預留項目相關聯的標籤陣列。 |
| `reservation_group_path` | `ARRAY<STRING>` | 預留項目連結的預留項目群組。舉例來說，如果預留項目連結至群組 `my-group`，`reservation_group_path` 欄位會包含類似 `[my-group]` 的清單。 |
| `max_slots` | `INTEGER` | 這項預留項目可使用的運算單元數量上限，包括基準運算單元 (`slot_capacity`)、閒置的運算單元 (如果 `ignore_idle_slots` 為 false) 和自動調度資源運算單元。使用者指定這個欄位，即可使用[預留項目可預測性功能](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#predictable)。 |
| `scaling_mode` | `STRING` | 預留項目的擴充模式，決定預留項目如何從基準擴充至 `max_slots`。使用者指定這個欄位，即可使用[預留項目可預測性功能](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#predictable)。 |
| `scheduling_policy` | `STRUCT` | 使用預留項目的各項專案預設[專案上限](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#scheduling-policies)，如未設定則為 `NULL`。欄位包括：   * `max_slots`：使用預留項目的各項專案執行查詢時，運算單元用量的預設上限；如未設定，則為 `NULL`。 * `concurrency`：使用預留項目的各項專案，可同時執行的查詢數量預設上限。如未設定，則為 `NULL`。 |

為確保穩定性，建議您在資訊結構定義查詢中明確列出資料欄，而非使用萬用字元 (`SELECT *`)。明確列出資料欄可避免查詢在基礎結構定義變更時中斷。

## 資料保留

這個檢視畫面包含目前的預留項目和已刪除的預留項目，後者最多保留 41 天，之後就會從檢視畫面中移除。

## 範圍和語法

對這個檢視表執行的查詢必須包含[區域限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#syntax)。如未指定區域限定詞，系統會從所有區域擷取中繼資料。下表說明這個檢視畫面的區域範圍：

| 檢視表名稱 | 資源範圍 | 區域範圍 |
| --- | --- | --- |
| `` [PROJECT_ID].`region-REGION`.INFORMATION_SCHEMA.RESERVATION_CHANGES[_BY_PROJECT] `` | 專案層級 | `REGION` |

請更改下列內容：

* 選用：`PROJECT_ID`： Google Cloud 專案的 ID。如未指定，則會使用預設專案。
* `REGION`：任何[資料集區域名稱](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。例如：`` `region-us` ``。**注意：**您必須使用[區域限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#region_qualifier)，才能查詢 `INFORMATION_SCHEMA` 檢視表。查詢執行位置必須與 `INFORMATION_SCHEMA` 檢視表的區域相符。

## 範例

以下範例會取得特定預訂的變更記錄。您可以根據這項資訊，查看特定預留項目的變更清單，例如建立或刪除預留項目。

```
SELECT
  *
FROM
  reservation-admin-project.`region-us`.
  INFORMATION_SCHEMA.RESERVATION_CHANGES
WHERE
  reservation_name = "my-reservation"
ORDER BY
  change_timestamp DESC;
```





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]