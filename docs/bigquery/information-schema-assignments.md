Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 「作業」檢視畫面

`INFORMATION_SCHEMA.ASSIGNMENTS` 檢視畫面包含管理專案中所有目前指派作業的近乎即時清單。每一列代表一項目前的指派作業。目前有待處理或有效的指派作業，且尚未刪除。如要進一步瞭解預留項目，請參閱「[預留項目簡介](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)」。

**注意：**檢視表名稱 `INFORMATION_SCHEMA.ASSIGNMENTS` 和 `INFORMATION_SCHEMA.ASSIGNMENTS_BY_PROJECT` 是同義詞，可以互換使用。

## 必要權限

如要查詢 `INFORMATION_SCHEMA.ASSIGNMENTS` 檢視表，您必須具備專案的 `bigquery.reservationAssignments.list` Identity and Access Management (IAM) 權限。下列每個預先定義的 IAM 角色都包含必要權限：

* `roles/bigquery.resourceAdmin`
* `roles/bigquery.resourceEditor`
* `roles/bigquery.resourceViewer`
* `roles/bigquery.user`
* `roles/bigquery.admin`

如要進一步瞭解 BigQuery 權限，請參閱「[使用 IAM 控管存取權](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 結構定義

`INFORMATION_SCHEMA.ASSIGNMENTS` 檢視表具有下列結構定義：

| 資料欄名稱 | 資料類型 | 值 |
| --- | --- | --- |
| `ddl` | `STRING` | 用來建立這項指派作業的 DDL 陳述式。 |
| `project_id` | `STRING` | 管理專案的 ID。 |
| `project_number` | `INTEGER` | 管理專案的編號。 |
| `assignment_id` | `STRING` | 作業的專屬 ID。 |
| `reservation_name` | `STRING` | 指派作業使用的預留項目名稱。 |
| `job_type` | `STRING` | 可使用預留項目的工作類型。可能的值為 `PIPELINE`、`QUERY`、`CONTINUOUS`、`ML_EXTERNAL` 或 `BACKGROUND`。如果 `assignment_type` 為 `SCHEDULING_POLICY`，這個值會是 `JOB_TYPE_UNSPECIFIED`。 |
| `assignee_id` | `STRING` | 指派對象資源的專屬 ID。 |
| `assignee_number` | `INTEGER` | 專屬指派對象資源 ID。 |
| `assignee_type` | `STRING` | 指派對象資源的類型。可以是 `organization`、`folder` 或 `project`。 |
| `principal` | `STRING` | 預留項目指派作業範圍內的 IAM 主體 ID，例如 Google 帳戶的 `principal://goog/subject/USER_EMAIL_ADDRESS` 或服務帳戶的 `principal://iam.googleapis.com/projects/-/serviceAccounts/SA_EMAIL_ADDRESS`。如果指派作業適用於被指派者資源中的所有主體，則為 `NULL`。詳情請參閱「[使用者專屬指派項目](https://docs.cloud.google.com/bigquery/docs/reservations-assignments?hl=zh-tw#user-specific_assignments)」。 |
| `assignment_type` | `STRING` | 指派作業的類型。可以是 `RESERVATION_SELECTION` (用於將工作轉送至預留項目的指派作業)，或 `SCHEDULING_POLICY` (用於[專案上限和排程政策覆寫](https://docs.cloud.google.com/bigquery/docs/reservations-assignments?hl=zh-tw#scheduling-policy-assignments))。如果預留項目選取指派作業是在支援 `assignment_type` 追蹤之前建立，且之後未更新，則這個值為 `NULL`。 |
| `scheduling_policy` | `STRUCT` | 預留項目中 `assignee_id` 的專案專屬[專案上限和排程政策覆寫](https://docs.cloud.google.com/bigquery/docs/reservations-assignments?hl=zh-tw#scheduling-policy-assignments)，或 `NULL` (如果 `assignment_type` 不是 `SCHEDULING_POLICY`)。欄位包括：   * `max_slots`：預留項目中為 `assignee_id` 執行的查詢運算單元用量限制，如未設定則為 `NULL`。 * `concurrency`：預留項目中 `assignee_id` 允許同時執行的查詢數量上限，如未設定則為 `NULL`。 |

為確保穩定性，建議您在資訊結構定義查詢中明確列出資料欄，而非使用萬用字元 (`SELECT *`)。明確列出資料欄可避免查詢在基礎結構定義變更時中斷。

## 範圍和語法

查詢這個檢視表時，必須包含[區域限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#syntax)。如未指定區域限定詞，系統會從所有區域擷取中繼資料。下表說明這個檢視畫面的區域範圍：

| 檢視表名稱 | 資源範圍 | 區域範圍 |
| --- | --- | --- |
| `` [PROJECT_ID.]`region-REGION`.INFORMATION_SCHEMA.ASSIGNMENTS[_BY_PROJECT] `` | 專案層級 | `REGION` |

替換下列內容：

* 選用：`PROJECT_ID`： Google Cloud 專案的 ID。如未指定，則會使用預設專案。
* `REGION`：任何[資料集區域名稱](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。例如：`` `region-us` ``。**注意：**您必須使用[區域限定詞](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw#region_qualifier)，才能查詢 `INFORMATION_SCHEMA` 檢視表。查詢執行位置必須與 `INFORMATION_SCHEMA` 檢視表的區域相符。

## 範例

如要對預設專案以外的專案執行查詢，請按照下列格式新增專案 ID：

```
`PROJECT_ID`.`region-REGION_NAME`.INFORMATION_SCHEMA.ASSIGNMENTS
```

。

更改下列內容：

* PROJECT\_ID：您指派預留項目的專案 ID。
* REGION\_NAME：區域名稱。

例如 `` `myproject`.`region-us`.INFORMATION_SCHEMA.ASSIGNMENTS ``。

以下範例會取得專案目前指派的預留項目和運算單元容量。這項資訊有助於偵錯工作效能，因為您可以比較專案的運算單元用量，以及指派給該專案的預留項目運算單元容量。

```
SELECT
  reservation.reservation_name,
  reservation.slot_capacity
FROM
  `RESERVATION_ADMIN_PROJECT.region-REGION_NAME`.
  INFORMATION_SCHEMA.ASSIGNMENTS_BY_PROJECT assignment
INNER JOIN
  `RESERVATION_ADMIN_PROJECT.region-REGION_NAME`.
  INFORMATION_SCHEMA.RESERVATIONS_BY_PROJECT AS reservation
ON
  (assignment.reservation_name = reservation.reservation_name)
WHERE
   assignment.assignee_id = "PROJECT_ID"
  AND job_type = "QUERY";
```





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-07 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-07 (世界標準時間)。"],[],[]]