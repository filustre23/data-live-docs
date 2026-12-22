Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 稽核資料法規遵循簡介

稽核 BigQuery 資源可讓您評估安全性、維護資料治理，並遵守法規政策。稽核可回答以下問題：
**誰在何時何地做了什麼？**

稽核和監控在 BigQuery 中有不同的用途：

* **稽核**：評估主體活動和資源狀態，確保安全性和法規遵循，例如追蹤資料集和資料表存取權、Identity and Access Management (IAM) 角色變更，以及政策標記修改。
* **Monitoring** 會追蹤工作負載的作業健康狀態、查詢和工作執行效能、運算單元和預留項目使用率，以及成本。詳情請參閱「[BigQuery 監控功能簡介](https://docs.cloud.google.com/bigquery/docs/monitoring?hl=zh-tw)」。許多 Google Cloud 服務會將作業應用程式和工作執行記錄寫入 [Cloud Logging](https://docs.cloud.google.com/logging/docs?hl=zh-tw)，但 BigQuery 會將作業工作遙測寫入[資訊結構定義檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw)，並主要使用 Logging 發出 [Cloud 稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw) (`cloudaudit.googleapis.com`)。

## 相關管理功能

除了稽核記錄，BigQuery 還與其他Google Cloud 服務整合，支援端對端資料治理：

* **資料歷程**：追蹤上游和下游依附元件，並檢查資料在資料表、檢視表和管道之間的移動和轉換方式。資料歷程是 Knowledge Catalog 的一項功能，會顯示在 BigQuery 中。詳情請參閱「[Knowledge Catalog 總覽](https://docs.cloud.google.com/knowledge-catalog/docs/introduction?hl=zh-tw)」和「[在 BigQuery 使用 Knowledge Catalog](https://docs.cloud.google.com/bigquery/docs/use-knowledge-catalog?hl=zh-tw)」。
* **Sensitive Data Protection**：探索、分類及檢查資料表或資料欄是否含有機密資料或個人識別資訊 (PII)。詳情請參閱「[使用 Sensitive Data Protection 掃描 BigQuery 資料](https://docs.cloud.google.com/bigquery/docs/scan-with-dlp?hl=zh-tw)」。

## BigQuery 的稽核類型

您可以在 BigQuery 執行三種主要稽核：

* **稽核存取權修改**：追蹤誰修改了存取權限、哪些資源 (資料集和資料表) 受到影響，以及哪些主體獲得或失去存取權。包括資料集和資料表 IAM 角色授予、角色撤銷，以及存取控管清單 (ACL) 變更。
* **稽核政策標記和資料欄層級安全性**：追蹤政策標記和動態資料遮蓋規則的附加、更新或移除時間，並驗證哪些主體存取了遮蓋或受限制的資料欄。如要稽核政策標記的 IAM 存取權變更，請參閱「[稽核政策標記](https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags?hl=zh-tw)」。如要稽核動態資料遮蓋規則，請參閱「[BigQuery 資料政策稽核記錄](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging?hl=zh-tw)」。
* **稽核資料存取和資料表使用情形**：追蹤誰在何時讀取或查詢資料表、檢視表、資料欄和資料集。這項活動會記錄在資料存取稽核記錄中。

## 稽核記錄與資訊結構定義檢視表

BigQuery 專案的稽核記錄都僅涵蓋直接隸屬於專案的資源。資料夾、組織和帳單帳戶等其他 Google Cloud 資源也各有其稽核記錄。

稽核記錄是使用者身分、驗證和 API 方法呼叫的權威資訊來源。稽核記錄是安全調查和法規遵循稽核的主要來源。

相較之下，[資訊結構定義檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw)則提供工作、資料集、資料表和預留項目的作業遙測資料。資訊結構定義檢視表可回答有關查詢執行動態、執行階段效能和資源使用率的問題。

稽核記錄包含 API 呼叫的記錄項目，但不會說明這些呼叫的內部執行動態或效能影響。舉例來說，您可以在資訊結構定義檢視表中找到運算單元用量、執行階段和計費位元組，但無法在稽核記錄中找到。

在下列情況下，BigQuery 不會發出資料存取稽核記錄項目：

* **工作執行和狀態**
  + **失敗的查詢和工作**：如果工作在執行前或執行期間失敗，系統不會記錄 `TableDataRead` 和 `TableDataChange` 事件。
  + **未完成或中斷的工作**：`JobChange` 完成事件 (`jobCompletedEvent`) 等事件只會記錄已完成的工作。工作執行或記錄產生期間發生中斷或錯誤，也可能導致稽核記錄項目無法寫入。如要追蹤所有提交的工作 (無論完成狀態為何)，請使用 [`INFORMATION_SCHEMA` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw)，例如 [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)。
  + **多重陳述式查詢和預存程序**：父項工作會產生 `JobInsertion` 和 `JobChange` 事件，但不會產生 `TableDataRead` 或 `TableDataChange` 項目。相反地，BigQuery 會將每個陳述式做為獨立的[子工作](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries?hl=zh-tw#enumerate_child_jobs_of_a_multi-statement_query)執行 (工作 ID 前置字串為 `script_job_`)，並發出這些資料存取項目。如要追蹤資料存取權，找出上層工作，請查看每個子項工作的稽核記錄項目中的 `jobStats.parentJobName` 欄位。
* **資料表讀取和快取結果**
  + **快取查詢結果**：從[快取查詢結果](https://docs.cloud.google.com/bigquery/docs/cached-results?hl=zh-tw)提供的查詢結果不會產生 `TableDataRead` 項目，因為系統不會讀取基礎資料表。
  + **Wildcard 資料表查詢**：查詢 Wildcard 資料表會產生單一 `TableDataRead` 項目，而非為每個查詢的資料表產生個別項目。
* **資料寫入、刪除和到期**
  + **串流寫入**：使用舊版串流資料即時插入 (`tabledata.insertAll`) 附加至資料表的資料不會產生 `TableDataChange` 項目。
  + **遞迴刪除資料集**：在單一 API 呼叫中移除資料集及其內容，不會為每個包含的資源產生刪除項目。管理員活動記錄會顯示資料集移除記錄。
  + **分區到期**：個別分區到期時，分區資料表不會產生 `TableDataChange` 項目。

詳情請參閱「[資料存取稽核記錄](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw#data_access)」。如要分析查詢效能、運算單元使用率和作業健康狀態，請參閱「[BigQuery 監控功能簡介](https://docs.cloud.google.com/bigquery/docs/monitoring?hl=zh-tw)」。

## 稽核記錄類型

BigQuery 會發出下列類型的 [Cloud 稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw)：

* **管理員活動記錄**：記錄修改 BigQuery 資源設定或中繼資料的作業，例如建立、更新或刪除資料集、資料表和運算單元承諾使用合約。
* **資料存取記錄**：記錄讀取或寫入使用者提供資料的作業，例如執行查詢、匯出資料和讀取資料表內容。
* **系統事件記錄**：記錄 Google 系統執行的管理動作，而非使用者直接執行的動作。
* **政策遭拒記錄**：記錄安全違規事項或遭安全政策封鎖的要求，例如違反 VPC Service Controls 範圍。

除了部分 BigQuery 服務外，BigQuery 預設會啟用所有這些記錄。

* 詳情請參閱「[設定資料存取稽核記錄](https://docs.cloud.google.com/logging/docs/audit/configure-data-access?hl=zh-tw)」。
* 如要瞭解定價資訊，請參閱「[Google Cloud Observability 定價](https://cloud.google.com/products/observability/pricing?hl=zh-tw)」。

## 稽核記錄格式

Google Cloud 服務會根據 [`LogEntry`](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry?hl=zh-tw) 結構，以結構化 JSON 格式寫入稽核記錄。這個結構包含記錄名稱、產生記錄項目的資源、時間戳記 (世界標準時間) 和基本要求中繼資料。

記錄事件的詳細資料包含在名為「payload」的子欄位中。如果是稽核記錄，酬載欄位名稱為 `protoPayload`。這個欄位的值是 [`AuditLog`](https://docs.cloud.google.com/logging/docs/reference/audit/auditlog/rest/Shared.Types/AuditLog?hl=zh-tw) 結構，由設為 `type.googleapis.com/google.cloud.audit.AuditLog` 的 `@type` 表示。

針對資料集、資料表和工作的作業，BigQuery 會以兩種不同格式寫入稽核記錄，但兩者都共用 `AuditLog` 基本類型：

* **舊格式 (`AuditData`)**：作業詳細資料會使用 [`AuditData`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/AuditData?hl=zh-tw) 結構寫入 `protoPayload.serviceData` 欄位，且 `resource.type` 會設為 `bigquery_resource`。
* **較新格式 (`BigQueryAuditMetadata`)**：作業詳細資料會使用 [`BigQueryAuditMetadata`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata?hl=zh-tw) 結構寫入 `protoPayload.metadata` 欄位，且 `resource.type` 會設為 `bigquery_project` (適用於工作) 或 `bigquery_dataset` (適用於儲存空間)。

Google 建議您使用新格式的記錄。詳情請參閱[稽核記錄遷移指南](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration?hl=zh-tw)。

以下範例顯示失敗作業的縮寫記錄項目：

```
{
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "status": {
      "code": 5,
      "message": "Not found: Dataset myproject:mydataset was not found in location US"
    },
    "authenticationInfo": { ... },
    "requestMetadata":  { ... },
    "serviceName": "bigquery.googleapis.com",
    "methodName": "google.cloud.bigquery.v2.JobService.InsertJob",
    "metadata": { ... }
  },
  "resource": {
    "type": "bigquery_project",
    "labels": { ... }
  },
  "severity": "ERROR",
  "logName": "projects/myproject/logs/cloudaudit.googleapis.com%2Fdata_access"
}
```

如果是 BigQuery 預留項目的作業，`protoPayload` 欄位會使用 `AuditLog` 結構，而 `protoPayload.request` 和 `protoPayload.response` 欄位則包含其他詳細資料。您可以在 [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc?hl=zh-tw) 中找到欄位定義。詳情請參閱「[監控 BigQuery 預留項目](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring?hl=zh-tw)」。BigQuery Storage API 資料存取記錄和 BigLake metastore 稽核記錄使用 `BigQueryAuditMetadata`，而預留項目和隨附服務 (BigQuery 資料政策、BigQuery 資料移轉服務、BigQuery 共用和 BigQuery 遷移服務) 則使用標準 `AuditLog` 格式。如需特定服務的詳細資料，請參閱[遙測對應](https://docs.cloud.google.com/bigquery/docs/monitoring?hl=zh-tw#telemetry-map)和 [BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)。

## 限制

記錄項目的大小上限為 100,000 個位元組。如果記錄項目超過這項限制，Logging 會截斷酬載。詳情請參閱「[記錄項目遭到截斷](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw#truncated_log_entry)」。

## 瀏覽權限和存取控管

BigQuery 稽核記錄可能包含機密資訊，例如 SQL 查詢文字、結構定義定義，以及資料表和資料集的資源 ID。如要管理這項資訊的存取權，請參閱 Cloud Logging [存取控管說明文件](https://docs.cloud.google.com/logging/docs/access-control?hl=zh-tw)。Cloud 稽核記錄也會遮蓋特定失敗的唯讀權限遭拒要求和跨專案存取的呼叫端身分和 IP 位址。詳情請參閱「[呼叫端身分和資源名稱](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw#ids)」。

## 稽核記錄匯出和 SQL 分析

您可以使用記錄檔接收器，將 Cloud 稽核記錄轉送至 BigQuery、Cloud Storage 或 Pub/Sub，以便長期保留。將稽核記錄匯出至 BigQuery 後，您就能對 `protopayload_auditlog.metadataJson` 資料欄執行 SQL 查詢，進行歷來分析。詳情請參閱「[Cloud Logging 匯出](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw#stackdriver_logging_exports)」。

## 遙測地圖

下表將 BigQuery 功能和資源對應至其作業監控遙測、受稽核的 API 服務和資源，以及稽核記錄參考文件。您可以使用這項功能，找出疑難排解、最佳化效能、控管成本、稽核用量及維持法規遵循所需的遙測資料。

在下表中，`INFORMATION_SCHEMA` 檢視畫面名稱中的星號 (`*`) 表示特定範圍的檢視畫面變體，例如 `_BY_PROJECT`、`_BY_USER`、`_BY_FOLDER` 和 `_BY_ORGANIZATION`。

| 功能或資源 | 作業監控 | Cloud 稽核記錄 |
| --- | --- | --- |
| 查詢和工作 | **資訊結構定義檢視表：**   * [`JOBS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)：即時和歷來工作執行、運算單元毫秒、計費位元組、執行階段，以及所有提交的工作 (無論完成狀態為何) * [`JOBS_TIMELINE*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline?hl=zh-tw)：每個時間片段的工作狀態和運算單元用量   **控制台：**   * Google Cloud 控制台中的[工作探索工具](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer?hl=zh-tw) * [管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw)   **指標：**[Cloud Monitoring 指標](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b?hl=zh-tw#gcp-bigquery)，例如 `query/count`、`query/execution_times` 和 `job/num_in_flight`。 | **API 服務：**`bigquery.googleapis.com`。  **稽核的資源：**`JobService` 中的工作 (受監控資源：`bigquery_project`)。  **稽核記錄：**使用 [`BigQueryAuditMetadata`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata?hl=zh-tw) (`JobInsertion` 和 `JobChange` 事件) 的資料存取記錄，記錄提交或取消工作的使用者、工作狀態、陳述式類型，以及參照的資料表或檢視表。請參閱「[BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw#data_access)」。 |
| 資料表和檢視表 | **資訊結構定義檢視表：**   * [`TABLES`](https://docs.cloud.google.com/bigquery/docs/information-schema-tables?hl=zh-tw)：資料表中繼資料 * [`VIEWS`](https://docs.cloud.google.com/bigquery/docs/information-schema-views?hl=zh-tw)：檢視定義和中繼資料 * [`TABLE_STORAGE*`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage?hl=zh-tw)：邏輯和實體位元組，以及儲存空間計費 * [`PARTITIONS`](https://docs.cloud.google.com/bigquery/docs/information-schema-partitions?hl=zh-tw)：分區資料列數和儲存空間大小 * [`STREAMING_TIMELINE*`](https://docs.cloud.google.com/bigquery/docs/information-schema-streaming?hl=zh-tw)：串流資料即時插入處理量和錯誤 * [`WRITE_API_TIMELINE*`](https://docs.cloud.google.com/bigquery/docs/information-schema-write-api?hl=zh-tw)：寫入串流處理量和錯誤   **指標：**[Monitoring 指標](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b?hl=zh-tw#gcp-bigquery)，例如 `storage/stored_bytes` 和 `storage/table_count`。 | **API 服務：**`bigquery.googleapis.com` 和 `bigquerystorage.googleapis.com`。BigQuery Storage API 的資料存取記錄會使用 `bigquery.googleapis.com`，而政策遭拒記錄則會使用 `bigquerystorage.googleapis.com`。  **稽核的資源：**`TableService` 和 `TableDataService` 中的資料表、檢視表和 materialized view；以及 `BigQueryRead` 和 `BigQueryWrite` 中的儲存空間讀取工作階段和寫入串流 (受監控資源：`bigquery_dataset` 和 `bigquery_table`)。  **稽核記錄：**使用 `BigQueryAuditMetadata` 的資料存取記錄 (`TableDataRead` 和 `TableDataChange` 事件，用於資料表讀取、修改、參照欄位、來源工作，以及 BigQuery Storage API 串流讀取和寫入)，以及 `TableCreation`、`TableChange` 和 `TableDeletion` 事件的管理員活動、資料存取和系統事件記錄，包括資料表 Identity and Access Management (IAM) 政策變更和資料表到期。請參閱「[BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)」。 |
| 資料集 | **資訊結構定義檢視表：**   * [`SCHEMATA`](https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata?hl=zh-tw)：資料集中繼資料和預設到期時間 * [`SCHEMATA_OPTIONS`](https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata-options?hl=zh-tw)：資料集選項和標籤 * [`SCHEMATA_REPLICAS`](https://docs.cloud.google.com/bigquery/docs/information-schema-schemata-replicas?hl=zh-tw)：跨區域複製功能狀態 | **API 服務：**`bigquery.googleapis.com`。  **受稽核資源：**`DatasetService` 和 `IAMPolicy` 中的資料集、資料集 IAM 政策和資料集 ACL (受監控資源：`bigquery_dataset`)。  **稽核記錄：**使用 `BigQueryAuditMetadata` 的管理員活動和資料存取記錄 (`DatasetCreation`、`DatasetChange` 和 `DatasetDeletion` 事件)，包括 `bindingDeltas` 中的資料集 IAM 政策變更，以及 `accessChanges` 中的 ACL 更新。請參閱「[BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)」。 |
| 運算單元和預留項目 | **資訊結構定義檢視表：**   * [`RESERVATIONS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-reservations?hl=zh-tw)：目前的預留項目設定 * [`RESERVATIONS_TIMELINE*`](https://docs.cloud.google.com/bigquery/docs/information-schema-reservation-timeline?hl=zh-tw)：每分鐘預留中繼資料和自動調度資源詳細資料 * [`ASSIGNMENTS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-assignments?hl=zh-tw)：專案、資料夾和組織指派項目 * [`CAPACITY_COMMITMENTS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-capacity-commitments?hl=zh-tw)：運算單元容量承諾使用合約   **控制台：**   * Google Cloud 控制台中的[管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw) * [運算單元估算器](https://docs.cloud.google.com/bigquery/docs/slot-estimator?hl=zh-tw)   **指標：**[Monitoring 指標](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring?hl=zh-tw)，例如 `slots/allocated` 和 `slots/total_available`。 | **API 服務：**BigQuery Reservation API 的 `bigqueryreservation.googleapis.com`。  **稽核的資源：**`ReservationService` 中的預留項目、容量承諾和預留項目指派作業 (受監控資源：`bigquery_project`)。  **稽核記錄：**管理員活動和資料存取記錄，用於建立、修改、刪除及列出預留項目、運算資源承諾使用合約，以及專案或資料夾指派作業。請參閱「[BigQuery Reservation API 稽核記錄](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-reservation?hl=zh-tw)」。 |
| 資料欄層級安全防護機制和資料遮蓋 | **資訊結構定義檢視表：**   * [`COLUMN_FIELD_PATHS`](https://docs.cloud.google.com/bigquery/docs/information-schema-column-field-paths?hl=zh-tw)：巢狀資料欄路徑、政策標記和資料政策指派 * [`COLUMNS`](https://docs.cloud.google.com/bigquery/docs/information-schema-columns?hl=zh-tw)：資料欄結構定義和資料類型 | **API 服務：**`datacatalog.googleapis.com` (用於 Data Catalog 政策標記)、`bigquerydatapolicy.googleapis.com` (用於 BigQuery Data Policy API) 和 `bigquery.googleapis.com`。  **稽核的資源：**`PolicyTagManager` 中的分類和政策標記、`DataPolicyService` 中的資料政策，以及已加上政策標記的資料表資料欄 (受監控資源：`audited_resource` 和 `bigquery_dataset`)。  **稽核記錄：**管理員活動和資料存取記錄，用於分類和政策標記管理，以及 IAM 政策變更 ([稽核政策標記](https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags?hl=zh-tw))；資料政策管理和被授權人更新 ([BigQuery 資料政策稽核記錄](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging?hl=zh-tw))；以及受保護資料欄讀取作業的 `TableDataRead.fields` 記錄 ([BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw))。 |
| 常式，包括 UDF 和預存程序 | **資訊結構定義檢視表：**   * [`ROUTINES`](https://docs.cloud.google.com/bigquery/docs/information-schema-routines?hl=zh-tw)：常式定義和中繼資料 * [`ROUTINE_OPTIONS`](https://docs.cloud.google.com/bigquery/docs/information-schema-routine-options?hl=zh-tw)：日常安排選項 * [`PARAMETERS`](https://docs.cloud.google.com/bigquery/docs/information-schema-parameters?hl=zh-tw)：常式輸入和輸出參數 * [`JOBS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)：例行執行工作 | **API 服務：**`bigquery.googleapis.com`。  **稽核的資源：**`RoutineService` 中的使用者定義函式 (UDF)、資料表函式和預存程序 (受監控資源：`bigquery_dataset` 和 `bigquery_project`)。  **稽核記錄：**使用 `BigQueryAuditMetadata` 的管理員活動和資料存取記錄 (`RoutineCreation`、`RoutineChange` 和 `RoutineDeletion` 事件)，以及預存程序執行的子項工作事件。請參閱「[BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)」。 |
| 外部連線 | **資訊結構定義檢視表：**   * [`OBJECT_PRIVILEGES`](https://docs.cloud.google.com/bigquery/docs/information-schema-object-privileges?hl=zh-tw)：連線權限 * [`JOBS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)：使用連線的聯合查詢和遠端函式工作 | **API 服務：**BigQuery Connection API 的 `bigqueryconnection.googleapis.com`。  **稽核的資源：**`ConnectionService` 中的連線和連線 IAM 政策 (受監控資源：`audited_resource`)。  **稽核記錄：**管理員活動和資料存取記錄，用於記錄連線建立、憑證更新、刪除、列出和 IAM 政策變更。請參閱「[BigQuery Connection API 稽核記錄](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-connection?hl=zh-tw)」。 |
| BigQuery 共用 | **資訊結構定義檢視表：**   * [`SHARED_DATASET_USAGE`](https://docs.cloud.google.com/bigquery/docs/information-schema-shared-dataset-usage?hl=zh-tw)：訂閱者對共用資料集資料表的使用情形 * [`SCHEMATA_LINKS`](https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata-links?hl=zh-tw)：連結的資料集和共用資源   **資訊主頁：**[共用使用情形指標資訊主頁](https://docs.cloud.google.com/bigquery/docs/analytics-hub-monitor-listings?hl=zh-tw)。 | **API 服務：**`analyticshub.googleapis.com`。  **稽核的資源：**`AnalyticsHubService` 中的資料交換、清單、訂閱項目，以及交換或清單 IAM 政策 (受監控資源：`audited_resource`)。  **稽核記錄：**管理員活動和資料存取記錄，用於資料交換和建立、更新、刪除、IAM 政策變更和訂閱者作業。請參閱「[共用稽核記錄](https://docs.cloud.google.com/bigquery/docs/analytics-hub-audit-logging?hl=zh-tw)」。 |
| BigQuery 資料移轉服務 | **指標和記錄：**   * [監控移轉指標](https://docs.cloud.google.com/bigquery/docs/dts-monitor?hl=zh-tw) * 作業移轉作業執行記錄位於 Logging 的 `resource.type="bigquery_dts_config"` | **API 服務：**BigQuery 資料移轉服務 API 的 `bigquerydatatransfer.googleapis.com`。  **稽核的資源：**`DataTransferService` 中的移轉設定、移轉執行作業和資料來源 (受監控資源：`audited_resource`)。  **稽核記錄：**管理員活動和資料存取記錄，用於建立、更新、刪除、列出及啟動移轉設定和執行作業。請參閱「[BigQuery 資料移轉服務稽核記錄](https://docs.cloud.google.com/bigquery/docs/audit-logging?hl=zh-tw)」。 |
| Lakehouse 目錄和資料表 | **資訊結構定義檢視表：**   * [`TABLES`](https://docs.cloud.google.com/bigquery/docs/information-schema-tables?hl=zh-tw)：資料表中繼資料 * [`JOBS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)：外部物件儲存庫查詢統計資料 (`metadata_cache_statistics` 和 `object_storage_stats`) | **API 服務：**`biglake.googleapis.com` 和 `bigquery.googleapis.com`。  **稽核的資源：**`MetastoreService` 和 `HiveMetastoreService` 中的 metastore 目錄、資料庫、資料表和分區，以及 `IcebergCatalogService` 中的 Apache Iceberg 目錄、命名空間和資料表 (受監控資源：`audited_resource` 和 `bigquery_dataset`)。  **稽核記錄：**目錄、資料庫、命名空間、資料表、分區和目錄 IAM 政策作業的管理員活動和資料存取記錄。請參閱「[Lakehouse 稽核記錄](https://docs.cloud.google.com/bigquery/docs/biglake-audit-logging?hl=zh-tw)」。 |
| BigQuery 遷移服務 | **狀態和報表：**   * Google Cloud 控制台中的[批次 SQL 轉譯](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw)工作狀態 * BigQuery Migration API 中的工作流程和子工作狀態 * Cloud Storage 中的翻譯摘要報表 | **API 服務：**BigQuery Migration API 的 `bigquerymigration.googleapis.com`。  **稽核的資源：**`MigrationService` 和 `SqlTranslationService` 中的遷移工作流程、遷移子工作和 SQL 轉譯要求 (受監控資源：`audited_resource`)。  **稽核記錄：**資料存取記錄，用於建立、啟動、列出、查看及刪除遷移工作流程和子工作，以及翻譯 SQL 查詢。請參閱「[BigQuery 資料庫遷移服務稽核記錄](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/audit-logging-bq-migration?hl=zh-tw)」。 |

## 後續步驟

* 如要瞭解如何稽核與政策標記相關的活動，請參閱「[稽核政策標記](https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags?hl=zh-tw)」。
* 如要探索稽核的 API 方法、資源和酬載定義，請參閱 [BigQuery 稽核記錄參考資料](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)。
* 如要追蹤資料表和檢視表之間的依附元件和資料移動，請參閱「[Knowledge Catalog 總覽](https://docs.cloud.google.com/knowledge-catalog/docs/introduction?hl=zh-tw)」。
* 如要監控查詢效能和資源使用率，請參閱「[BigQuery 監控簡介](https://docs.cloud.google.com/bigquery/docs/monitoring?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-21 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-21 (世界標準時間)。"],[],[]]