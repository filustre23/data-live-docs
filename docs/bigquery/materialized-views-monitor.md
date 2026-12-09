Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 監控 materialized view

您可以在 BigQuery 中監控[具體化檢視表](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw)，方法是查詢 `INFORMATION_SCHEMA` 檢視表，並在 [Cloud Logging](https://docs.cloud.google.com/logging/docs/overview?hl=zh-tw) 中設定記錄式警告：

* **重新整理健康狀態和狀態**：查詢 [`INFORMATION_SCHEMA.MATERIALIZED_VIEWS`](#view_last_refresh_status) 和 [`INFORMATION_SCHEMA.JOBS`](#list_automatic_refresh_jobs)，查看最新的重新整理水位標記、運算單元用量和重新整理錯誤。
* **自動失敗警告**：設定[記錄指標和警告政策](#monitor_failed_materialized_views_refresh)，在背景重新整理工作失敗時通知團隊。
* **智慧微調和查詢用量**：查詢 [`INFORMATION_SCHEMA.JOBS`](#monitor_materialized_view_usage)，檢查 `materialized_view_statistics`、`total_bytes_billed` 和 `query_info.performance_insights`，確認查詢是否已重寫，改用 materialized view。

如要在資料集中建立 materialized view 清單，請參閱「[列出 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw#list)」。

## 事前準備

授予 Identity and Access Management (IAM) 角色，讓使用者具備必要權限，可執行本文件中的各項監控工作：

* **查詢 `INFORMATION_SCHEMA.MATERIALIZED_VIEWS`、`TABLES` 和 `TABLE_OPTIONS`**：`bigquery.tables.get` 和 `bigquery.tables.list` (包含在 `roles/bigquery.metadataViewer`、`roles/bigquery.dataViewer` 和 `roles/bigquery.admin` 預先定義的角色中)。
* **查詢 `INFORMATION_SCHEMA.JOBS` 和 `JOBS_BY_PROJECT`**：`bigquery.jobs.listAll` (包含在 `roles/bigquery.resourceViewer` 和 `roles/bigquery.admin` 預先定義的角色中)。
* **建立記錄指標和警告政策**：`roles/logging.configWriter` 和 `roles/monitoring.alertPolicyEditor`。

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[使用 IAM 控管存取權](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## materialized view `INFORMATION_SCHEMA` 檢視表

如要探索 materialized view，請查詢 [`INFORMATION_SCHEMA.TABLES` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-tables?hl=zh-tw)。如要擷取 materialized view 的屬性，請查詢 [`INFORMATION_SCHEMA.TABLE_OPTIONS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-table-options?hl=zh-tw)。

materialized view 不會列在 [`INFORMATION_SCHEMA.VIEWS` 檢視畫面](https://docs.cloud.google.com/bigquery/docs/information-schema-views?hl=zh-tw)中。

## 監控自動重新整理

本節說明如何查看[materialized view 的重新整理詳細資料](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw#refresh)。

### 查看上次重新整理狀態

如要擷取 materialized view 的目前狀態，請呼叫 [`tables.get` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get?hl=zh-tw)，或查詢 [`INFORMATION_SCHEMA.MATERIALIZED_VIEWS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-materialized-views?hl=zh-tw)。

例如：

```
SELECT
  table_name, last_refresh_time, refresh_watermark, last_refresh_status
FROM
  `DATASET_ID`.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

如果 `last_refresh_status` 的值不是 `NULL`，表示上次自動重新整理工作失敗。手動重新整理要求不會顯示在這裡。如果變更基礎資料表，可能會導致 materialized view 定義失效，進而在自動重新整理期間發生錯誤。詳情請參閱「[增量更新](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#incremental_updates)」。舉例來說，如果從基礎資料表刪除 materialized view 參照的資料欄，`last_refresh_status` 欄位會傳回 `invalidQuery` 錯誤。詳情請參閱「[錯誤訊息](https://docs.cloud.google.com/bigquery/docs/error-messages?hl=zh-tw)」。

### 列出自動重新整理工作

如要列出 materialized view 自動重新整理工作，請呼叫 [`jobs.list` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/list?hl=zh-tw)。如要擷取工作詳細資料，請呼叫 [`jobs.get` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get?hl=zh-tw)。您也可以查詢 [`INFORMATION_SCHEMA.JOBS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)，擷取工作詳細資料。自動重新整理工作在[工作 ID](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw#FIELDS.id) 中包含 `materialized_view_refresh` 前置字元，並由 BigQuery 管理員帳戶啟動。

例如：

```
SELECT
  job_id, total_slot_ms, total_bytes_processed,
  materialized_view_statistics.materialized_view[SAFE_OFFSET(0)].rejected_reason
  AS full_refresh_reason
FROM
  `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE
  job_id LIKE '%materialized_view_refresh_%'
LIMIT 10;
```

如要監控重新整理工作的費用，並視需要調整自動重新整理間隔，請查看 `total_bytes_processed` 和 `total_slot_ms` 欄位。

舉例來說，如果基礎資料表的擷取率相對較低，建議降低檢視表的重新整理頻率。如果基礎資料變化快速，建議提高重新整理頻率。

如果基礎資料表在預先定義的時間點擷取資料 (例如使用夜間擷取、轉換和載入 (ETL) 管道)，請考慮控管 materialized view 維護排程，如下所示：

1. [停用自動重新整理功能](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw#automatic-refresh)。

2. [手動重新整理](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw#manual-refresh)，可以做為 ETL 管道的一部分，也可以在一天中的特定時間設定排定的查詢。

在基礎資料表上執行資料表截斷、分區截斷、分區到期，以及 `UPDATE`、`DELETE` 和 `MERGE` 資料操縱語言 (DML) 陳述式，都可能導致 materialized view 失效。如果 materialized view 已分區，修改過的分區會失效；否則，整個 materialized view 都會失效。因此，請批次處理 DML 陳述式，並在資料管道或批次指令碼結束時執行手動重新整理。

如要進一步瞭解重新整理工作的定價和 BigQuery 版本運算單元行為，請參閱「[具體化檢視表定價和 BigQuery 版本](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw#pricing)」。

### 監控失敗的 materialized view 重新整理作業

您可以建立自動化作業，監控失敗的 materialized view 重新整理作業，並使用 [Cloud Logging](https://docs.cloud.google.com/logging/docs/overview?hl=zh-tw) 中的 [BigQuery 稽核記錄](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs?hl=zh-tw)傳送警告。BigQuery 會為 materialized view 重新整理工作建立記錄項目，包括失敗的工作。 Google Cloud 控制台中的[Logs Explorer](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface?hl=zh-tw)可協助您擷取、查看及分析記錄項目。這些項目會儲存在[記錄檔 bucket](https://docs.cloud.google.com/logging/docs/store-log-entries?hl=zh-tw) 中，這是 Cloud Logging 用來儲存記錄檔資料的容器。

如要建立指標和警告，請按照下列步驟操作：

### 控制台

請按照下列步驟建立記錄指標，在 10 分鐘內有超過三個 materialized view 重新整理失敗時傳送快訊。

**建立記錄指標**

1. 如要設定 Logs Explorer，請按照「[查看及分析記錄檔](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface?hl=zh-tw#getting_started)」一文的指示操作。
2. 在 Logs Explorer 中，確認「顯示查詢」 設定已開啟。

   使用 Google Cloud 控制台時，專案範圍是指在控制台專案挑選器中選取的單一專案。如要瞭解如何新增其他專案，請參閱「[將專案新增至指標範圍](https://docs.cloud.google.com/monitoring/settings/multiple-projects?hl=zh-tw#add-monitored-project)」。
3. 在「查詢」窗格中，貼上以下查詢，擷取目前專案記錄範圍內所有失敗的自動 materialized view 重新整理工作：

   ```
   severity: "ERROR"
   protoPayload.metadata.jobChange.after: "DONE"
   protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query =~ "CALL BQ.REFRESH_MATERIALIZED_VIEW\('.*'\)"
   protoPayload.resourceName =~ ".*materialized_view_refresh_[\w]"
   ```
4. 點選「執行查詢」。
5. 按一下「Actions」(動作)，然後選取「Create metric」(建立指標)。
6. 如要根據錯誤數量建立快訊，請選取「Counter」(計數器) 做為指標類型，然後輸入指標的「Log-based metric name」(記錄指標名稱) 和「Description」(說明)。「Units」(單位) 欄位可留空。
7. 如要在「Filter selection」(篩選器選取) 部分定義指標篩選器，請套用下列設定：

   * 使用「Select project or log bucket」(選取專案或記錄檔 bucket) 選單，選擇指標要計算 Google Cloud 專案中的記錄項目，還是僅計算特定記錄檔 bucket 中的記錄項目。
   * 使用[記錄查詢語言](https://docs.cloud.google.com/logging/docs/view/logging-query-language?hl=zh-tw)建立篩選器，只收集您想在指標中計算的記錄項目。您也可以使用規則運算式建立指標篩選器。
   * 如要查看哪些記錄項目符合篩選條件，請按一下「Preview logs」(預覽記錄)。
8. 按一下「新增標籤」。
9. 輸入不重複的「Label name」(標籤名稱) 和「Description」(說明)，以便識別指標。將「Label type」(標籤類型) 保留為預設值「String」(字串)。
10. 在「Field name」(欄位名稱) 中輸入下列字串：

    ```
    protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query
    ```
11. 在「Regular expression」(規則運算式) 中輸入下列字串：

    ```
    CALL BQ.REFRESH_MATERIALIZED_VIEW\('(.*)'\)
    ```
12. 依序點選「完成」和「建立指標」。

如要進一步瞭解計數器指標，請參閱「[設定計數器指標](https://docs.cloud.google.com/logging/docs/logs-based-metrics/counter-metrics?hl=zh-tw)」。

**建立快訊**

請按照下列步驟建立警告政策，指定條件並在 10 分鐘內有三個 materialized view 重新整理工作失敗時傳送電子郵件。設定警告政策時，這個選項可提供額外的彈性。如果直接建立記錄指標，每當記錄中出現 materialized view 重新整理失敗錯誤時，系統就會傳送警告。

1. 前往 Google Cloud 控制台的「Log-based Metrics」(記錄指標) 頁面。

   [前往「Log-based metrics」(記錄指標)](https://console.cloud.google.com/logs/metrics?hl=zh-tw)
2. 在使用者定義的記錄指標 (用於 materialized view 重新整理) 旁，依序點選 more\_vert「More actions」(更多動作) >「Create alert from metric」(運用指標建立警告)。
3. 在「Select a metric」(選取指標) 中，選取您先前為「Log-based metric name」(記錄指標名稱) 指定的指標名稱。
4. 在「Add filters」(新增篩選器) 中，根據「Regular expression」(規則運算式) 欄位中定義的 materialized view 命名慣例，為快訊新增篩選器。

   如果多個團隊使用同一個專案，但依據 materialized view 命名慣例在邏輯上有所區分，您需要為這些團隊定義不同的通知管道，則這個步驟會很有幫助。如要進一步瞭解快訊條件，請參閱「在使用 Metrics Explorer 時選取指標」中的「[篩選圖表資料](https://docs.cloud.google.com/monitoring/charts/metrics-selector?hl=zh-tw#filter-option)」。
5. 在「Transform data」(轉換資料) 專區的「Rolling window」(滾動週期) 設定中，指定大於 10 分鐘的值，確保系統會計算符合篩選條件的多個記錄項目，然後點選「Next」(下一步)。
6. 指定「門檻值」(例如 `3`)，並視需要設定「快訊觸發條件」和「門檻位置」欄位。按一下「Next」(下一步)。
7. 選擇警告通知管道。
8. 點選「建立政策」。
9. 在「Alerting」(快訊) 頁面的「Policies」(政策) 區段中，確認警告政策已顯示，且狀態設為「Enabled」(已啟用)。

如果 materialized view 重新整理失敗的次數超過門檻，通知管道就會收到快訊。

### Terraform

您可以使用 Terraform 建立自訂指標、警告政策、通知管道和記錄範圍。下列 Terraform 範例使用查詢來監控及記錄每個失敗的 materialized view 重新整理工作。

```
resource "google_logging_metric" "failed_mv_refresh_metric" {
  project = var.project_id
  name    = var.logging_metric_name
  filter = trimspace(<<EOT
    severity="ERROR"
    AND protoPayload.metadata.jobChange.after="DONE"
    AND protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query=~"CALL BQ.REFRESH_MATERIALIZED_VIEW\('.*'\)"
    AND protoPayload.resourceName=~".*materialized_view_refresh_[\\w]"
    EOT
    )
  metric_descriptor {
    metric_kind  = "DELTA"
    value_type   = "INT64"
    unit         = "1"
    display_name = "Failed Materialized View Refresh Count"

    labels {
      key          = "materialized_view_name"
      value_type   = "STRING"
      description  = "The name of the materialized view that failed to refresh."
    }
  }
  label_extractors = {
    "materialized_view_name" = "REGEXP_EXTRACT(protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query, \"CALL BQ\\.REFRESH_MATERIALIZED_VIEW\\('(.*)'\\)\")"
  }
}
```

下列範例會建立快訊，在失敗的 materialized view 重新整理工作數量超過門檻時傳送電子郵件。

```
resource "google_monitoring_alert_policy" "failed_mv_refresh_alert" {
  project      = var.project_id
  display_name = var.alert_policy_display_name
  combiner     = "OR"

  conditions {
    display_name = "Condition: Materialized View Refresh Failure Count Exceeds Threshold"

    condition_threshold {
      filter = "metric.type=\"logging.googleapis.com/user/${google_logging_metric.failed_mv_refresh_metric.name}\" AND resource.type=\"bigquery_project\""

      duration = "${var.alert_duration_seconds}s"

      comparison = "COMPARISON_GT"

      threshold_value = var.alert_threshold_count

      aggregations {
        alignment_period   = "${var.alert_rolling_window_seconds}s"
        per_series_aligner = "ALIGN_DELTA"
        cross_series_reducer = "REDUCE_SUM"
        group_by_fields        = []
      }

      trigger {
        count = 1
      }
    }
  }

  notification_channels = [
    google_monitoring_notification_channel.email_channel.id,
  ]
}
```

如需更多範例，請參閱下列資源：

* [google\_logging\_metric](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_metric)
* [google\_monitoring\_alert\_policy](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/monitoring_alert_policy)
* [google\_monitoring\_notification\_channel](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/monitoring_notification_channel)
* [google\_logging\_log\_scope](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_log_scope)

如要進一步瞭解計數器指標，請參閱「[記錄指標總覽](https://docs.cloud.google.com/logging/docs/logs-based-metrics?hl=zh-tw)」。

## 監控 materialized view 用量

如要確認查詢工作是否使用 materialized view (直接使用或透過[智慧微調](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#smart_tuning))，並檢查計費位元組和成效洞察，請呼叫 [`jobs.get` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get?hl=zh-tw)或查詢 [`INFORMATION_SCHEMA.JOBS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)。

`INFORMATION_SCHEMA.JOBS` 中的 `materialized_view_statistics` 欄包含查詢最佳化工具評估的每個候選 materialized view 的重複 `materialized_view` 記錄，包括下列欄位：

* `chosen`：布林值，指出查詢是否使用 materialized view (`true`) 或未使用 (`false`)。
* `rejected_reason`：如果 `chosen` 為 `false`，則為[最佳化工具拒絕 materialized view 的原因](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw#rejectedreason)。

### 稽核單一查詢工作

下列查詢會檢查特定查詢工作的 `total_bytes_billed`、`total_bytes_processed`、`query_info.performance_insights` 和未巢狀結構的 `materialized_view_statistics` 欄位：

```
SELECT
  job.job_id,
  job.total_bytes_processed,
  job.total_bytes_billed,
  job.query_info.performance_insights,
  mv.table_reference.dataset_id AS mv_dataset,
  mv.table_reference.table_id AS mv_name,
  mv.chosen,
  mv.rejected_reason
FROM
  `region-REGION`.INFORMATION_SCHEMA.JOBS AS job,
  UNNEST(job.materialized_view_statistics.materialized_view) AS mv
WHERE
  job.creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND job.job_id = 'QUERY_JOB_ID';
```

更改下列內容：

* `REGION`：資料集區域，例如 `us`。
* `QUERY_JOB_ID`：要檢查的查詢工作 ID。

### 稽核 materialized view 的長期使用情形

如要追蹤查詢使用 materialized view 的頻率，以及這些查詢在多天期間內計費的位元組數，請查詢 [`INFORMATION_SCHEMA.JOBS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)，並排除 `SCRIPT` 父項資料列，以免重複計算。

下列查詢會匯總過去 7 天內，materialized view 的重寫總數、拒絕總數和計費位元組數：

```
SELECT
  mv.table_reference.dataset_id AS mv_dataset,
  mv.table_reference.table_id AS mv_name,
  COUNTIF(mv.chosen) AS chosen_job_count,
  COUNTIF(NOT COALESCE(mv.chosen, FALSE)) AS rejected_job_count,
  MAX(IF(mv.chosen, job.creation_time, NULL)) AS latest_chosen_time,
  SUM(IF(mv.chosen, job.total_bytes_billed, 0))
    AS total_bytes_billed_when_chosen
FROM
  `region-REGION`.INFORMATION_SCHEMA.JOBS AS job,
  UNNEST(job.materialized_view_statistics.materialized_view) AS mv
WHERE
  job.creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job.statement_type = 'SELECT'
  AND mv.table_reference.dataset_id = 'DATASET_ID'
  AND mv.table_reference.table_id = 'MATERIALIZED_VIEW_NAME'
GROUP BY
  mv_dataset,
  mv_name;
```

更改下列內容：

* `REGION`：資料集區域，例如 `us`。
* `DATASET_ID`：包含 materialized view 的資料集 ID。
* `MATERIALIZED_VIEW_NAME`：materialized view 的名稱。

## 使用 materialized view 疑難排解查詢速度緩慢的問題

如果查詢使用 materialized view，但執行速度比預期慢，請按照下列步驟操作：

1. 確認查詢實際使用的是預期的 materialized view。如需詳細操作說明，請參閱「[監控 materialized view 用量](#monitor_materialized_view_usage)」。
2. [檢查 materialized view 的更新程度](#view_last_refresh_status)。
3. 請查看 materialized view 定義和參照的資料，並考慮[最佳化 materialized view 使用方式的技術](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#best_practices_when_creating_materialized_views)。

如要全面排解建立錯誤、重新整理失敗和查詢效能問題，請參閱「[排解 materialized view 疑難排解](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)」。

## 後續步驟

* [materialized view 簡介](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw)
* [建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)
* [使用 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw)
* [管理 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw)
* [疑難排解 materialized view 問題](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-08 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-08 (世界標準時間)。"],[],[]]