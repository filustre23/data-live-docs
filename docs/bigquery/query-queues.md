Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 使用查詢佇列

BigQuery 查詢佇列會保留過多的互動式和批次查詢，直到運算單元容量可用為止，有助於防止資源耗盡。本文說明如何設定佇列及管理工作負載並行，例如設定佇列逾時、調整並行目標上限，以及排解佇列時間過長的問題。

## 總覽

BigQuery 會根據可用的運算資源，動態決定可同時執行的查詢數量。可同時執行的查詢數量是依據每個隨選專案或[預留項目](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)計算。其他查詢會排入佇列，直到有足夠的容量可開始執行。無論專案是採用隨選模式或預留項目，每個專案在各區域的佇列長度上限為 1,000 個互動式查詢和 20,000 個批次查詢。以下範例說明當運算查詢並行數量為 202 時，隨選專案的行為：

針對預留項目，您可以[設定並行目標上限](#set_the_maximum_concurrency_target)，也就是預留項目中可同時執行的查詢數量上限，確保每項查詢都能分配到最低數量的運算單元。您無法為隨選專案指定並行目標上限，這項值一律會動態計算。

## 佇列行為

BigQuery 會強制執行[公平排程](https://docs.cloud.google.com/bigquery/docs/slots?hl=zh-tw#fair_scheduling_in_bigquery)，確保單一專案不會耗用預留項目中的所有運算單元。

並行查詢數量最少的專案，其查詢會最先移出佇列。執行期間，運算單元會先平均分配給各項專案，再分配給專案中的工作。

舉例來說，假設您有一個預留項目，並指派給 A 和 B 兩個專案。BigQuery 會計算預留項目的並行數量為 5。專案 A 有四個同時執行的查詢，專案 B 有一個執行中的查詢，其他查詢則在佇列中。即使專案 B 的查詢是在專案 A 的查詢之後提交，專案 B 的查詢也會先從佇列中移除。查詢開始執行後，會獲得共用預留項目中公平分配的運算單元。

除了並行查詢總數外，BigQuery 也會動態決定每個隨選專案或預留項目可執行的並行批次查詢數量上限。如果同時執行的批次查詢數量達到上限，系統會優先處理互動式查詢，即使這些查詢較晚提交也一樣。

刪除預留項目後，所有排入佇列的查詢都會逾時。如果將指派給預留項目的專案重新指派給其他預留項目，所有排入佇列或執行中的要求會繼續在舊預留項目中執行，而所有新要求則會傳送至新預留項目。如果從預留項目中移除指派給預留項目的專案，執行中的查詢會繼續在預留項目中執行，而新的和排入佇列的要求則會使用隨選模式執行。您也可以選擇[取消](https://docs.cloud.google.com/bigquery/docs/managing-jobs?hl=zh-tw#cancel_jobs)個別執行中或排入佇列的查詢工作。

## 控制佇列逾時

如要控管互動式或批次查詢的佇列逾時，請使用 [`ALTER PROJECT SET OPTIONS` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#alter_project_set_options_statement)或 [`ALTER ORGANIZATION SET OPTIONS` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#alter_organization_set_options_statement)，在專案或組織的[預設設定](https://docs.cloud.google.com/bigquery/docs/default-configuration?hl=zh-tw)中設定 `default_interactive_query_queue_timeout_ms` 或 `default_batch_query_queue_timeout_ms` 欄位。

如要查看專案中互動式或批次查詢的佇列逾時時間，請查詢 [`INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-effective-project-options?hl=zh-tw)。

如要停用佇列功能，請將佇列逾時設為 -1。如果達到查詢並行數量上限，其他查詢就會失敗，並顯示 `ADMISSION_DENIED` 錯誤。

## 設定並行目標上限

建立預留項目時，您可以手動設定並行上限目標。並行數量目標預設為零，代表 BigQuery 會依據可用資源動態決定並行數量。如果設定非零目標，並行上限目標會指定預留項目中並行執行的查詢數量上限，確保每項執行的查詢都有最低限度的運算單元容量。

即使提高並行上限目標，系統也不一定會同時執行更多查詢。實際的並行情況取決於可用的運算資源，您可以為預留項目新增更多運算單元，藉此增加運算資源。

### 必要的角色

如要取得設定新預留項目並行作業所需的權限，請要求管理員針對維護承諾使用合約擁有權的[管理專案](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#admin-project)，授予您 [BigQuery 資源編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.resourceEditor) (`roles/bigquery.resourceEditor`) IAM 角色。如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

這個預先定義的角色具備 `bigquery.reservations.create` 權限，可設定新預留項目的並行數量。

您或許還可透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)取得這項權限。

如要進一步瞭解 BigQuery 的 IAM 角色，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

### 設定預留項目的並行上限目標

選取下列選項之一：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在導覽選單中，按一下「Workload management」(工作負載管理)。
3. 點選「Create reservation」(建立預留項目)。
4. 選取[預訂設定](https://docs.cloud.google.com/bigquery/docs/reservations-tasks?hl=zh-tw#create_a_reservation_with_dedicated_slots)。
5. 如要展開「Advanced settings」(進階設定) 部分，請按一下 expand\_more 展開箭頭。
6. 如要設定目標工作並行，請將「Override automatic target job concurrency」(覆寫自動目標工作並行) 切換鈕設為開啟，然後輸入「Target Job Concurrency」(目標工作並行)。
7. 按一下「儲存」。

### SQL

如要設定新預留項目的並行目標上限，請使用 [`CREATE RESERVATION` DDL 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#create_reservation_statement)，並設定 [`target_job_concurrency` 欄位](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#reservation_option_list)。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   CREATE RESERVATION `ADMIN_PROJECT_ID.LOCATION.RESERVATION_NAME`
     OPTIONS (
       target_job_concurrency = CONCURRENCY);
   ```

   替換下列內容：

   * `ADMIN_PROJECT_ID`：預留項目所屬的專案
   * `LOCATION`：預留項目的位置，例如 `region-us`
   * `RESERVATION_NAME`：預留項目名稱
   * `CONCURRENCY`：並行作業數量目標上限
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

如要設定新預留項目的並行目標上限，請執行 [`bq mk` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_mk)：

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --target_job_concurrency=CONCURRENCY \
    --reservation \
    RESERVATION_NAME
```

更改下列內容：

* `ADMIN_PROJECT_ID`：預留項目所屬的專案
* `LOCATION`：預留項目的位置
* `CONCURRENCY`：並行作業數量目標上限
* `RESERVATION_NAME`：預留項目名稱

### API

如要在 [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc?hl=zh-tw) 中設定並行目標上限，請在[預留資源](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc/google.cloud.bigquery.reservation.v1?hl=zh-tw#reservation)中設定 `concurrency` 欄位，並呼叫 [`CreateReservationRequest` 方法](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc/google.cloud.bigquery.reservation.v1?hl=zh-tw#createreservationrequest)。

## 更新並行上限目標

您隨時可以更新預留項目的並行作業數量上限目標。不過，即使提高目標，系統也不一定會同時執行更多查詢。實際的並行情況取決於可用的運算資源。如果降低並行查詢數量上限目標，則正在執行的查詢不會受到影響，而排入佇列的查詢則會等到並行查詢數量低於新目標時才會執行。

如果將並行數量上限目標設為 0，BigQuery 會依據可用資源動態決定並行數量 (預設行為)。

### 必要的角色

如要取得更新預留項目並行目標上限所需的權限，請要求管理員授予您[管理專案](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#admin-project) (保留承諾使用合約擁有權) 的 [BigQuery 資源編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.resourceEditor) (`roles/bigquery.resourceEditor`) IAM 角色。如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

這個預先定義的角色具備 `bigquery.reservations.update` 權限，可更新預留項目的並行作業數量上限目標。

您或許還可透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)取得這項權限。

如要進一步瞭解 BigQuery 的 IAM 角色，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

### 更新預留項目的並行數量上限目標

選取下列選項之一：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在導覽選單中，按一下「Workload management」(工作負載管理)。
3. 點選「Slot reservations」(運算單元預留項目) 分頁標籤。
4. 找出要更新的預訂。
5. 展開more\_vert「Actions」(動作) 選項。
6. 按一下 [編輯]。
7. 如要展開「Advanced settings」(進階設定) 部分，請按一下 expand\_more 展開箭頭。
8. 如要設定目標工作並行，請將「Override automatic target job concurrency」(覆寫自動目標工作並行) 切換鈕設為開啟，然後輸入「Target Job Concurrency」(目標工作並行)。
9. 按一下「儲存」。

### SQL

如要更新現有預留項目的並行目標上限，請使用 [`ALTER RESERVATION` DDL 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#alter_reservation_set_options_statement)，並設定 [`target_job_concurrency` 欄位](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#alter_reservation_option_list)。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   ALTER RESERVATION `ADMIN_PROJECT_ID.LOCATION.RESERVATION_NAME`
   SET OPTIONS (
     target_job_concurrency = CONCURRENCY);
   ```

   替換下列內容：

   * `ADMIN_PROJECT_ID`：預留項目所屬的專案
   * `LOCATION`：預留項目的位置，例如 `region-us`
   * `RESERVATION_NAME`：預留項目名稱
   * `CONCURRENCY`：並行作業數量目標上限
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

如要更新現有預留項目的並行目標上限，請執行 [`bq update` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_update)：

```
bq update \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --target_job_concurrency=CONCURRENCY \
    --reservation \
    RESERVATION_NAME
```

更改下列內容：

* `ADMIN_PROJECT_ID`：預留項目所屬的專案
* `LOCATION`：預留項目的位置
* `CONCURRENCY`：並行作業數量目標上限
* `RESERVATION_NAME`：預留項目名稱

### API

如要在 [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc?hl=zh-tw) 中更新並行目標上限，請設定[預留資源](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc/google.cloud.bigquery.reservation.v1?hl=zh-tw#reservation)中的 `concurrency` 欄位，並呼叫 [`UpdateReservationRequest` 方法](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc/google.cloud.bigquery.reservation.v1?hl=zh-tw#updatereservationrequest)。

## 監控

如要查看哪些查詢正在執行，哪些查詢已排入佇列，請查看 [`INFORMATION_SCHEMA.JOBS_BY_*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw) 和 [`INFORMATION_SCHEMA.JOBS_TIMELINE_BY_*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline?hl=zh-tw) 檢視表。對於正在執行的查詢，`state` 欄位會設為 `RUNNING`；對於排入佇列的查詢，則會設為 `PENDING`。

如要查看過去一天內，每秒達到動態並行門檻時執行的並行查詢數量，請執行下列查詢：

```
SELECT
  t1.period_start,
  t1.job_count AS dynamic_concurrency_threshold
FROM (
  SELECT
    period_start,
    state,
    COUNT(DISTINCT job_id) AS job_count
  FROM
    `PROJECT_ID.REGION_ID`.INFORMATION_SCHEMA.JOBS_TIMELINE
  WHERE
    period_start BETWEEN TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
    AND CURRENT_TIMESTAMP()
    AND reservation_id = "RESERVATION_ID"
  GROUP BY
    period_start,
    state) AS t1
JOIN (
  SELECT
    period_start,
    state,
    COUNT(DISTINCT job_id) AS job_count
  FROM
    `PROJECT_ID.REGION_ID`.INFORMATION_SCHEMA.JOBS_TIMELINE
  WHERE
    state = "PENDING"
    AND period_start BETWEEN TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
    AND CURRENT_TIMESTAMP()
    AND reservation_id = "RESERVATION_ID"
  GROUP BY
    period_start,
    state
  HAVING
    COUNT(DISTINCT job_id) > 0 ) AS t2
ON
  t1.period_start = t2.period_start
WHERE
  t1.state = "RUNNING";
```

更改下列內容：

* `PROJECT_ID`：執行查詢的專案名稱
* `REGION_ID`：處理查詢的位置
* `RESERVATION_ID`：執行查詢的預留項目名稱

**注意：**如要查看隨選專案的動態並行數量，請移除預留項目篩選條件。

如要監控預留項目的查詢佇列長度，請使用 [BigQuery 管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw#view-resource-utilization)，並選取指標為「Pending」(待處理) 的「Job Concurrency」(工作並行) 圖表。

您也可以在 Cloud Monitoring 中監控佇列長度，方法是查看[工作數量](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b?hl=zh-tw#gcp-bigquery)指標，並依**待處理**狀態的工作數量篩選。

## 疑難排解排隊時間過長的問題

查詢工作可能看起來很慢，因為在開始執行前，會在佇列中等待很長一段時間。這段時間稱為「佇列時間」。排入佇列的工作會顯示 `PENDING` 狀態。

### 找出佇列時間過長的問題

您可以透過下列方法，找出排隊時間過長的問題：

* **`INFORMATION_SCHEMA`**：[`INFORMATION_SCHEMA.JOBS*` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs?hl=zh-tw)可提供查詢佇列時間的深入分析。舉例來說，您可以從 `start_time` 減去 `creation_time`，計算特定工作的佇列時間，或找出 `state="PENDING"` 時間過長的工作。[查詢範例](#monitoring)可做為起點，觀察查詢負載，並找出達到動態並行門檻的時間。
* **監控**：在 Monitoring 中使用 [`bigquery.googleapis.com/job/num_in_flight`](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b?hl=zh-tw#bigquery/job/num_in_flight) 指標，並依 `state=pending` 篩選，即可監控佇列長度隨時間的變化。
* 您也可以使用 [BigQuery 管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw)，如「[監控](#monitoring)」一節所述。

### 常見原因

以下列出幾個常見原因：

* **並行限制**：專案或預留項目已達允許的並行查詢數量上限，這項上限是由系統動態決定或[手動設定](#set_the_maximum_concurrency_target)。達到上限後，新的查詢就必須等待。
* **運算單元爭用**：可用運算單元不足，無法處理工作負載。這會導致執行中的查詢速度變慢，占用並行查詢運算單元的時間更長，其他查詢的佇列時間也會增加。
* **工作負載激增**：提交的查詢數量突然增加。
* **查詢效率不佳**：個別查詢未經最佳化。即使查詢量偏低，這些效率不彰的查詢仍可能長時間持續耗用過多運算單元，降低有效查詢的週轉率。這會阻止新的查詢啟動，並強制這些查詢在佇列中等待。

### 解決排隊時間過長的問題

如要解決佇列時間過長的問題，請考慮採取下列行動：

* **評估工作負載**：判斷查詢量或複雜度最近是否增加。
* **檢查預留項目使用率**：使用[管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw)，確認預留項目是否經常達到運算單元用量上限。
* **查看並行作業**：比較執行中的查詢數量和待處理的查詢數量。
* **最佳化及調整**：
  + 對於時效性較低的工作負載，請使用[批次查詢優先順序](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#batch)，這類工作負載的佇列限制較高。
  + [最佳化長時間執行的查詢](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-overview?hl=zh-tw)。
  + 如果經常達到容量上限，請[增加預留項目運算單元](https://docs.cloud.google.com/bigquery/docs/reservations-tasks?hl=zh-tw#update_reservations)。
  + 平緩查詢提交高峰。
  + 調整預留項目的[並行數量上限目標](#set_the_maximum_concurrency_target) (如適用)。

## 限制

* 每個隨選專案一次最多可排入 1,000 項互動式查詢和 20,000 項批次查詢。如果查詢超出這項限制，就會傳回配額錯誤。您無法要求提高這些限制。
* 在預留項目中，指派給該預留項目的每個專案，一次最多可將 1,000 個互動式查詢和 20,000 個批次查詢排入佇列。如果查詢超出這項限制，就會傳回配額錯誤。您無法要求提高這些限制。
* 根據預設，尚未開始執行的查詢工作，互動式查詢會在 6 小時後逾時，批次查詢則會在 24 小時後逾時。
* 您無法為隨選專案中執行的查詢設定並行目標上限。
* 您無法為使用 Standard 版本預留項目執行的查詢設定並行目標上限。如要進一步瞭解版本，請參閱「[BigQuery 版本簡介](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)」。

## 後續步驟

* 進一步瞭解如何診斷及解決[查詢佇列限制錯誤](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas?hl=zh-tw#ts-query-queue-limit)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-30 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-30 (世界標準時間)。"],[],[]]