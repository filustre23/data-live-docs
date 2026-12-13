Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 監控及查看 BigQuery 資料移轉服務的記錄

BigQuery 資料移轉服務[監控](#monitor)和[記錄](#logs)功能可提供服務的工作負載效能和狀態資訊。BigQuery 資料移轉服務會將監控資料匯出至 [Cloud Monitoring](https://docs.cloud.google.com/monitoring/docs?hl=zh-tw)。如要稽核管理和資料存取作業，確保安全性和管理機制，請參閱「[BigQuery 資料移轉服務稽核記錄](https://docs.cloud.google.com/bigquery/docs/audit-logging?hl=zh-tw)」。

## 監控 BigQuery 資料移轉服務

監控指標可用於以下用途：

* 評估資料移轉設定的用量和效能。
* 疑難排解問題。
* 監控移轉執行狀態。

如要使用 Monitoring 建立自訂資訊主頁、設定警告及查詢指標，您可以使用 Google Cloud 控制台或 [Monitoring API](https://docs.cloud.google.com/monitoring/api?hl=zh-tw)。

### 在 Metrics Explorer 查看移轉資料

1. 前往 Google Cloud 控制台的「Monitoring」頁面。

   [前往「Monitoring」](https://console.cloud.google.com/monitoring?hl=zh-tw)
2. 在導覽窗格中，點選「Metrics Explorer」。
3. 選取專案。
4. 在「Find resource type and metric」(尋找資源類型和指標) 方塊中，輸入下列內容：

   * 在「Resource type」(資源類型) 中輸入 `BigQuery DTS Config`。
   * 在「Metric」(指標) 部分，選取「[移轉設定的監控指標](#monitor_metrics_for_transfer_configurations)」中列出的其中一項指標，例如 `Completed run count`。
5. 選用：選取對齊器、縮減器和其他參數。
6. 指標會顯示在「Metrics Explorer」視窗中。

### 定義 Cloud Monitoring 警告

您可以為 BigQuery 資料移轉服務指標定義[監控警告](https://docs.cloud.google.com/monitoring/alerts?hl=zh-tw)：

1. 前往 Google Cloud 控制台的「Monitoring」頁面。

   [前往「Monitoring」](https://console.cloud.google.com/monitoring?hl=zh-tw)
2. 在導覽窗格中，依序選取**「警告」>「建立政策」**。

   如要進一步瞭解警告政策和相關概念，請參閱「[警告政策類型](https://docs.cloud.google.com/monitoring/alerts/types-of-conditions?hl=zh-tw)」。
3. 按一下「新增條件」，然後選取條件類型。
4. 選取指標與篩選器。指標的資源類型為「BigQuery DTS Config」(BigQuery DTS 設定)。
5. 按一下 [Save Condition] (儲存條件)。
6. 輸入政策名稱，然後按一下「Save Policy」(儲存政策)。

如要進一步瞭解警告政策和概念，請參閱「[警告簡介](https://docs.cloud.google.com/monitoring/alerts?hl=zh-tw)」。

### 定義 Cloud Monitoring 自訂資訊主頁

您可以根據 BigQuery 資料移轉服務指標建立自訂資訊主頁：

1. 前往 Google Cloud 控制台的「Monitoring」頁面。

   [前往「Monitoring」](https://console.cloud.google.com/monitoring?hl=zh-tw)
2. 在導覽窗格中，依序選取**「Dashboards」(資訊主頁) >「Create Dashboard」(建立資訊主頁)**。
3. 按一下 [Add Chart] (新增圖表)。
4. 為圖表命名。
5. 選取指標與篩選器。指標的資源類型為「BigQuery DTS Config」(BigQuery DTS 設定)。
6. 按一下「儲存」。

詳情請參閱「[管理自訂資訊主頁](https://docs.cloud.google.com/monitoring/charts/dashboards?hl=zh-tw)」。

### 指標回報頻率與保留期

BigQuery 資料移轉服務執行作業的指標會分批匯出至 Monitoring，間隔時間為 1 分鐘。Monitoring 資料會保留 6 週。

資訊主頁會以 `1h` (1 小時)、`6H` (6 小時)、`1D` (1 天)、`1W` (1 週) 和 `6W` (6 週) 的預設間隔提供資料分析。您可以手動要求以 `1M` (1 分鐘) 到 `6W` (6 週) 之間的任何間隔執行資料分析。

### 監控移轉設定的指標

BigQuery 資料移轉服務設定的下列指標會匯出至 Monitoring：

| **指標** | **說明** |
| --- | --- |
| 執行延遲時間分布 | 每項移轉設定中，各次移轉作業執行時間 (以秒為單位) 的分布情形。 |
| 執行中的作業數量 | 每項移轉設定中，執行中或待處理的移轉作業數量。 |
| 已完成的執行作業數 | 在特定時間範圍內，每項移轉設定完成的移轉執行作業數量。 |

### 指標篩選維度

系統會彙整每項 BigQuery 資料移轉服務設定的指標。您可以依據下列維度，篩選匯總指標：

| **屬性** | **說明** |
| --- | --- |
| `TRANSFER_STATE` | 代表移轉工作的目前移轉狀態。這個維度可能包含下列其中一個值：   * `unspecified` * `pending` * `running` * `succeeded` * `failed` * `cancelled` |
| `ERROR_CODE` | 代表移轉作業執行的最終錯誤代碼。這個維度可能包含下列其中一個值：   * `OK` * `CANCELLED` * `UNKNOWN` * `INVALID_ARGUMENT` * `DEADLINE_EXCEEDED` * `NOT_FOUND` * `ALREADY_EXISTS` * `PERMISSION_DENIED` * `UNAUTHENTICATED` * `RESOURCE_EXHAUSTED` * `FAILED_PRECONDITION` * `ABORTED` * `OUT_OF_RANGE` * `UNIMPLEMENTED` * `INTERNAL` * `UNAVAILABLE` * `DATA_LOSS` |
| `RUN_CAUSE` | 代表移轉工作的觸發方式。這個維度可能包含下列其中一個值：   * `USER_REQUESTED` * `AUTO_SCHEDULE` |

## BigQuery 資料移轉服務記錄

每次執行 BigQuery 資料移轉服務時，系統都會使用 [Cloud Logging](https://docs.cloud.google.com/logging/docs?hl=zh-tw) 記錄。所有資料移轉作業都會自動啟用記錄功能。

### 必要的角色

「記錄檢視器」角色 (`roles/logging.viewer`) 可讓您以唯讀方式存取 Logging 的所有功能。如要進一步瞭解適用於 Logging 資料的 Identity and Access Management (IAM) 權限和角色，請參閱 [Logging 存取控管指南](https://docs.cloud.google.com/logging/docs/access-control?hl=zh-tw)。

### 查看記錄

如要查看記錄，請前往「Logs Explorer」頁面。

[前往 Logs Explorer](https://console.cloud.google.com/logs?hl=zh-tw)

BigQuery 資料移轉服務記錄會先依移轉設定建立索引，再依個別移轉作業建立索引。

#### 查看移轉作業執行記錄

如要僅顯示特定移轉作業 `run_id` 的記錄項目，請在「Query builder」(查詢建立工具) 中新增下列篩選器：

```
resource.type="bigquery_dts_config"
labels.run_id="transfer_run_id"
```

#### 查看移轉設定記錄

如要顯示特定移轉作業 `config_id` 的記錄項目，請在「Query builder」(查詢建立工具) 中新增下列篩選器：

```
resource.type="bigquery_dts_config"
resource.labels.config_id="transfer_config_id"
```

#### 查看所有記錄檔

如要查看所有 BigQuery 資料移轉服務記錄，請執行下列任一操作：

* 在「Fields」(欄位) 窗格中，針對「Resource type」(資源類型) 選取「BigQuery DTS Config」(BigQuery DTS 設定)。
* 在「查詢建立工具」中，新增下列篩選條件：

  ```
  resource.type="bigquery_dts_config"
  ```

如要進一步瞭解如何使用 Logs Explorer，請參閱「[使用 Logs Explorer](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface?hl=zh-tw)」。

### 記錄格式

BigQuery 資料移轉服務會以下列格式記錄訊息：

```
{
  "insertId": "0000000000",
  "jsonPayload": {
    "message": "DTS transfer run message."
  },
  "resource": {
    "type": "bigquery_dts_config",
    "labels": {
      "project_id": "my_project_id",
      "config_id": "transfer_config_id",
      "location": "us"
    }
  },
  "timestamp": "2020-11-25T04:45:48.545732221Z",
  "severity": "INFO",
  "labels": {
    "run_id": "transfer_run_id"
  },
  "logName": "projects/your_project_id/logs/bigquerydatatransfer.googleapis.com%2Ftransfer_config",
  "receiveTimestamp": "2020-11-25T04:45:48.960214929Z"
}
```

### 記錄內容

BigQuery 資料移轉服務記錄項目包含實用資訊，有助於監控移轉作業及偵錯。記錄項目包含下列資訊類型：

* `timestamp`：用於計算記錄項目的存在時間，以及強制執行記錄的保留期限
* `severity`：可以是 `INFO`、`WARNING` 或 `ERROR`
* `message_text`：包含說明移轉作業目前狀態的字串

## 後續步驟

* 在 [BigQuery 資料移轉服務稽核記錄](https://docs.cloud.google.com/bigquery/docs/audit-logging?hl=zh-tw)中，稽核管理和資料存取作業。
* 進一步瞭解 [Monitoring](https://docs.cloud.google.com/monitoring?hl=zh-tw)。
* 閱讀 [Cloud 稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw)和 [Cloud Logging](https://docs.cloud.google.com/logging?hl=zh-tw) 的總覽。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]