Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 稽核政策標記

您可以使用 Cloud Logging 稽核政策標記活動。稽核記錄可協助您找出變更的政策標記，以及授予、撤銷或取得存取權的主體。詳情請參閱 [Cloud Logging 說明文件](https://docs.cloud.google.com/logging/docs?hl=zh-tw)。

如要瞭解政策標記和資料欄層級存取控管，請參閱「[資料欄層級存取控管簡介](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)」。

`datacatalog.googleapis.com` Policy Tag Manager API 方法和稽核記錄仍適用於政策標記。如要稽核與動態資料遮蓋搭配使用的資料政策，請參閱「[BigQuery 資料政策稽核記錄](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging?hl=zh-tw)」。

## 事前準備

如要執行本文件中的 `gcloud` CLI 指令，請為 Google Cloud CLI 設定驗證：

在 Google Cloud 控制台啟用 Cloud Shell。

[啟用 Cloud Shell](https://console.cloud.google.com/?cloudshell=true&hl=zh-tw)

Google Cloud 控制台底部會開啟 [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works?hl=zh-tw) 工作階段，並顯示指令列提示。Cloud Shell 是已安裝 Google Cloud CLI 的殼層環境，並已設定適用於您目前專案的值。工作階段可能要幾秒鐘的時間才能初始化。

### 必要的角色

如要取得稽核政策標記存取權和繼承權限所需的權限，請要求管理員授予您下列 IAM 角色：

* 查看管理員活動稽核記錄：目標專案、資料夾或組織的[記錄檢視器](https://docs.cloud.google.com/iam/docs/roles-permissions/logging?hl=zh-tw#logging.viewer) (`roles/logging.viewer`)
* 使用政策分析工具查詢有效的允許政策：目標組織或資料夾的[雲端資產檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/cloudasset?hl=zh-tw#cloudasset.viewer) (`roles/cloudasset.viewer`)
* 直接檢查分類和政策標記的允許政策：目標分類或政策標記的 [Data Catalog 檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog?hl=zh-tw#datacatalog.viewer) (`roles/datacatalog.viewer`)

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

如要進一步瞭解如何查看記錄，請參閱「[Cloud Logging 存取控管指南](https://docs.cloud.google.com/logging/docs/access-control?hl=zh-tw)」。

## 查看政策標記事件的記錄

呼叫 `PolicyTagManager.SetIamPolicy` 會產生管理員活動稽核記錄，預設為啟用。詳情請參閱「[管理員活動稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)」。

1. 前往 Google Cloud 控制台的「Logs Explorer」頁面。

   [前往「Logs Explorer」頁面](https://console.cloud.google.com/logs/query?hl=zh-tw)
2. 選用：如果查詢編輯器處於隱藏狀態，請開啟「Show query」(顯示查詢)。
3. 在查詢編輯器中輸入下列查詢，篩選政策標記和分類的 `SetIamPolicy` 事件：

   ```
   protoPayload.serviceName="datacatalog.googleapis.com"
   protoPayload.methodName="google.cloud.datacatalog.v1.PolicyTagManager.SetIamPolicy"
   ```

   如要同時納入 `v1` 和 `v1beta1` API 呼叫，請使用 `protoPayload.methodName:"PolicyTagManager.SetIamPolicy"`，而非完全比對方法。
4. 點選「執行查詢」。
5. 在查詢結果中，按一下記錄項目，即可查看 `SetIamPolicy` 呼叫的詳細資料。
6. 選用：如要將結果縮小至單一分類或政策標記，請按一下展開項目中的 `protoPayload.resourceName` 值，然後選取「Show matching entries」(顯示相符的項目)。
7. 展開下列欄位，查看呼叫結果、執行者和產生的允許政策繫結：

   * **`protoPayload.status`。**檢查呼叫是否傳回非零 `code` 錯誤。管理員活動稽核記錄也會記錄失敗的 `SetIamPolicy` 嘗試 (例如 `PERMISSION_DENIED` 或 `etag` 衝突)，其中 `protoPayload.request.policy.bindings` 仍會填入。
   * **`protoPayload.authenticationInfo.principalEmail`：**呼叫 `PolicyTagManager.SetIamPolicy` 的主體電子郵件地址。
   * **`protoPayload.response.bindings`。**呼叫成功時產生的 Identity and Access Management (IAM) 允許政策，包括主體和角色。如果呼叫失敗，系統會省略 `protoPayload.response`，且 Data Catalog 稽核記錄不含 `policyDelta` 欄位，因此未變更的繫結仍會顯示，而撤銷的主體則會省略。
8. 選用：如要判斷哪些主體獲得或撤銷存取權，請展開同一資源前一個成功的 `SetIamPolicy` 記錄項目。將其 `protoPayload.response.bindings` 欄位與較新的項目進行比較，或複製這兩個項目的 JSON 進行比較。

   如果在記錄保留期間內沒有更早的成功 `SetIamPolicy` 項目，則 `bindings` 中的所有主體都會在該呼叫中或保留期間之前取得存取權。詳情請參閱「[記錄檔保留期限](https://docs.cloud.google.com/logging/quotas?hl=zh-tw#logs_retention_periods)」。

## 稽核繼承的精細讀者存取權

如要讀取受政策標記保護的資料欄中未遮蓋的資料，主體必須具備**精細讀取者** (`roles/datacatalog.categoryFineGrainedReader`) 角色，或其他包含 `datacatalog.categories.fineGrainedGet` 權限的角色。詳情請參閱「[精細讀取者](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog?hl=zh-tw#datacatalog.categoryFineGrainedReader)」角色。

IAM 權限會沿用資源階層結構。即使稽核記錄顯示政策標記未直接授予權限，主體仍可從上層政策標記、分類、專案、資料夾或組織繼承 `roles/datacatalog.categoryFineGrainedReader`。

允許政策變更的記錄位置取決於資源層級：

* **上層政策標記和分類。**允許這些資源的政策變更顯示在 `datacatalog.googleapis.com` 稽核記錄中。
* **專案、資料夾和組織。**允許這些階層層級的政策變更顯示在 `cloudresourcemanager.googleapis.com` 稽核記錄中，而非 `datacatalog.googleapis.com`。

資料夾和組織層級的允許政策變更會記錄在資料夾 (`folders/FOLDER_ID/logs/...`) 或組織 (`organizations/ORGANIZATION_ID/logs/...`) 資源上，因此專案範圍的查詢會遺漏這些變更。

### 查詢專案、資料夾和組織稽核記錄

如要查看資料夾、組織或專案層級的 `SetIamPolicy` 稽核記錄，請選取下列其中一個選項：

### 控制台

1. 在 Google Cloud 控制台的資源選取器中，選取目標專案、資料夾或組織。
2. 前往「Logs Explorer」頁面。

   [前往「Logs Explorer」頁面](https://console.cloud.google.com/logs/query?hl=zh-tw)
3. 選用：如果查詢編輯器處於隱藏狀態，請開啟「Show query」(顯示查詢)。
4. 在查詢編輯器中輸入下列查詢，篩選專案、資料夾或組織層級的 `SetIamPolicy` 事件：

   ```
   protoPayload.serviceName="cloudresourcemanager.googleapis.com"
   protoPayload.methodName:"SetIamPolicy"
   ```
5. 點選「執行查詢」。
6. 在每個 Resource Manager `SetIamPolicy` 記錄項目中，檢查 `protoPayload.serviceData.policyDelta.bindingDeltas` 欄位，找出新增或移除的角色繫結。

### gcloud

1. 使用 `--project`、`--folder` 或 `--organization` 執行 `gcloud logging read` 指令 (如果貴組織集中轉送稽核記錄，則查詢匯總記錄檔接收器)：

   ```
   gcloud logging read \
       'protoPayload.serviceName="cloudresourcemanager.googleapis.com" AND protoPayload.methodName:"SetIamPolicy"' \
       --folder=FOLDER_ID \
       --freshness=30d
   ```

   將 `FOLDER_ID` 替換為資料夾 ID。

   如果是組織層級記錄，請將 `--folder=FOLDER_ID` 替換為 `--organization=ORGANIZATION_ID`。如果是專案層級記錄，請將 `--folder=FOLDER_ID` 替換為 `--project=PROJECT_ID`。根據預設，`gcloud logging read` 會傳回過去 24 小時 (`--freshness=1d`) 的項目，因此請調整 `--freshness` 或新增 `timestamp` 篩選器，以檢查較舊的記錄。詳情請參閱 [`gcloud logging read` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read?hl=zh-tw)。
2. 在傳回的每個 `SetIamPolicy` 項目中，檢查 `protoPayload.serviceData.policyDelta.bindingDeltas` 欄位，找出新增或移除的角色繫結。

### 使用政策分析工具檢查有效的允許政策

對於 `roles/datacatalog.categoryFineGrainedReader` 和 `datacatalog.categories.fineGrainedGet`，政策分析工具僅涵蓋專案、資料夾和組織層級的授權。政策分析工具不會檢查分類或政策標記的 IAM 繫結，您必須直接在 Data Catalog 中檢查。

如要檢查專案、資料夾和組織的有效允許政策，請在政策分析工具中選擇組織或資料夾範圍，並查詢 `roles/datacatalog.categoryFineGrainedReader` 或 `datacatalog.categories.fineGrainedGet` 權限。如需操作說明，請參閱「[判斷哪些主體具備特定角色或權限](https://docs.cloud.google.com/policy-intelligence/docs/analyze-iam-policies?hl=zh-tw#principal-query-all)」。

## 後續步驟

* 請參閱「[在 BigQuery 中使用政策標記的最佳做法](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags?hl=zh-tw)」。
* 查看 [BigQuery 資料政策稽核記錄](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging?hl=zh-tw)，稽核與動態資料遮蓋搭配使用的資料政策。
* 請參閱「[排解存取控管問題](https://docs.cloud.google.com/bigquery/docs/troubleshoot-access-control?hl=zh-tw)」，瞭解如何診斷權限錯誤。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-16 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-16 (世界標準時間)。"],[],[]]