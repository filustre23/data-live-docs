Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 使用互動式 SQL 翻譯器翻譯查詢

BigQuery 互動式 SQL 翻譯器可讓您使用 [Google Cloud 控制台](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui?hl=zh-tw)、Google Cloud CLI 或 [BigQuery 遷移服務 MCP 伺服器](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp?hl=zh-tw)，將其他 SQL 方言的查詢翻譯成 GoogleSQL 查詢。使用互動式 SQL 翻譯器，可減少將工作負載遷移至 BigQuery 所需的時間和心力，您也可以使用[翻譯規則功能](#customize)自訂翻譯。

如要建構自訂軟體整合、自動化 CI/CD 管道或其他程式輔助工作流程，請參閱 [BigQuery Migration API 指南](https://docs.cloud.google.com/bigquery/docs/api-sql-translator?hl=zh-tw)。如要瞭解支援的方言和處理位置，請參閱「[支援的 SQL 方言](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#supported_sql_dialects)」和「[位置](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#locations)」。

## 事前準備

提交翻譯工作前，請先完成下列步驟。

### 啟用 SQL 翻譯

啟用必要的 API，並取得使用 BigQuery SQL 翻譯器所需的權限。詳情請參閱「[啟用 SQL 翻譯](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#enable_sql_translations)」。

### 所需權限

如要取得使用互動式翻譯工具、Translation API 或批次 SQL 翻譯工具建立翻譯工作所需的權限，請要求管理員授予您 `parent` 資源的下列 IAM 角色：

* 查看及監控遷移工作：[MigrationWorkflow 檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquerymigration?hl=zh-tw#bigquerymigration.viewer) (`roles/bigquerymigration.viewer`)
* 提交遷移工作：[MigrationWorkflow 編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquerymigration?hl=zh-tw#bigquerymigration.editor) (`roles/bigquerymigration.editor`)
* 存取 Cloud Storage bucket 以取得輸入內容和檔案：Storage 物件管理員 (`roles/storage.objectAdmin`) - 位於來源和目的地 Cloud Storage bucket。

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

這些預先定義的角色具備所需權限，可透過互動式翻譯器、翻譯 API 或批次 SQL 翻譯器建立翻譯工作。如要查看確切的必要權限，請展開「Required permissions」(必要權限) 部分：

#### 所需權限

如要使用互動式翻譯工具、Translation API 或批次 SQL 翻譯工具建立翻譯工作，必須具備下列權限：

* `bigquerymigration.workflows.create`
* `bigquerymigration.workflows.get`
* `bigquerymigration.workflows.list`
* `bigquerymigration.workflows.delete`
* `bigquerymigration.subtasks.get`
* `bigquerymigration.subtasks.list`
* `storage.objects.get`
* `storage.objects.list`
* `storage.objects.create`

您或許還可透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)取得這些權限。

如要限制組織中的特定翻譯工作流程設定，例如不允許 Gemini AI 建議或限制翻譯輸出類型，請設定 [BigQuery Migration Service 的自訂組織政策](https://docs.cloud.google.com/bigquery/docs/migration-custom-org-policies?hl=zh-tw#example_constraints)。

## 使用輔助 UDF 處理不支援的 SQL 函式

將 SQL 從來源方言翻譯成 BigQuery 時，某些函式可能沒有直接對應的函式。為解決這個問題，BigQuery 遷移服務 (和更廣泛的 BigQuery 社群) 提供輔助 user-defined function (UDF)，可複製這些不支援的來源方言函式行為。

這些 UDF 通常位於 `bqutil` 公開資料集，因此翻譯後的查詢一開始會使用 `bqutil.<dataset>.<function>()` 格式參照這些 UDF。例如：`bqutil.fn.cw_count()`。

### 正式環境的重要注意事項：

雖然 `bqutil` 可讓您輕鬆存取這些輔助 UDF，進行初步翻譯和測試，但基於以下原因，不建議直接依賴 `bqutil` 處理正式環境工作負載：

1. 版本管控：`bqutil` 專案會託管這些 UDF 的最新版本，這表示其定義可能會隨時間變更。如果 UDF 的邏輯更新，直接依賴 `bqutil` 可能會導致非預期的行為，或破壞正式版查詢。
2. 依附元件隔離：將 UDF 部署至自己的專案，可將正式環境與外部變更隔離。
3. 自訂：您可能需要修改或最佳化這些 UDF，以更符合特定商業邏輯或效能需求。但前提是這些資源必須位於您的專案中。
4. 安全性與管理：貴組織的安全性政策可能會限制直接存取公開資料集 (例如 `bqutil`)，以處理正式環境資料。將 UDF 複製到受控環境符合這類政策。

### 將輔助 UDF 部署至專案：

為確保正式環境穩定可靠，請將這些輔助 UDF 部署至您自己的專案和資料集。這樣一來，您就能完全掌控版本、自訂和存取權。如要瞭解如何部署這些 UDF，請參閱 [GitHub 上的 UDF 部署指南](https://github.com/GoogleCloudPlatform/bigquery-utils/tree/master/udfs#deploying-the-udfs)。本指南提供必要的指令碼和步驟，協助您將 UDF 複製到環境中。

## 位置

互動式 SQL 翻譯器僅適用於特定處理位置。詳情請參閱「[位置](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#locations)」。

[Gemini 翻譯設定](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw#ai_yaml_guidelines)僅適用於特定處理位置。詳情請參閱「[Google 模型端點位置](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/locations?hl=zh-tw#google_model_endpoint_locations)」

## 將查詢轉譯為 GoogleSQL

您可以使用 Google Cloud 控制台、gcloud CLI 或 BigQuery Migration Service MCP 伺服器翻譯查詢。選取下列其中一個選項：

### 控制台

請按照下列步驟，將查詢翻譯成 GoogleSQL：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在「編輯器」窗格中，依序點選「工具」>「翻譯設定」。
3. 在「Source dialect」(來源方言) 中，選取要翻譯的 SQL 方言。
4. 選用。在「Processing location」(處理位置) 中，選取要執行翻譯工作的位置。舉例來說，如果您位於歐洲，且不希望資料跨越任何位置限制範圍，請選取 `eu` 區域。
5. 按一下「儲存」。
6. 在「Editor」(編輯器) 窗格中，依序點選「Tools」(工具) >「Enable SQL translation」(啟用 SQL 翻譯)。

   「Editor」窗格會分割成兩個窗格。
7. 在左側窗格中，輸入要翻譯的查詢。
8. 按一下「Translate」(翻譯)。

   BigQuery 會將查詢轉譯為 GoogleSQL，並顯示在右側窗格中。舉例來說，下列螢幕截圖顯示翻譯後的 Teradata SQL：
9. 選用：如要執行翻譯後的 GoogleSQL 查詢，請按一下「執行」。
10. 選用步驟：如要返回 SQL 編輯器，請依序點選「More」(更多) >「Disable SQL translation」(停用 SQL 翻譯)。

    「編輯器」窗格會恢復為單一窗格。

### gcloud

**預覽**

這項產品或功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前的產品和功能是按照「原樣」提供，支援範圍可能有限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要使用 Google Cloud CLI 翻譯查詢，請執行 [`gcloud alpha bq migration translate` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/translate?hl=zh-tw)：

```
gcloud alpha bq migration translate \
  --source-dialect=SOURCE_DIALECT \
  --target-dialect=TARGET_DIALECT \
  --location=LOCATION \
  --input-file=INPUT_FILE
```

更改下列內容：

* `SOURCE_DIALECT`：要翻譯的 SQL 方言，例如 `teradata`。`SparkSQL` 方言值適用於 Databricks SQL 和 Apache Spark SQL 工作負載。如要查看支援的值，請參閱「[支援的 SQL 方言](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#supported_sql_dialects)」。
* `TARGET_DIALECT`：查詢要翻譯成的語言。例如：`bigquery`。
* `LOCATION`：要執行翻譯工作的[位置](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#locations)。舉例來說，如果您位於歐洲，且不希望資料跨越任何位置限制範圍，請指定 `eu` 區域。
* `INPUT_FILE`：本機檔案，內含要翻譯的查詢。

指令會將翻譯後的查詢輸出至 gcloud CLI。如要將翻譯後的查詢寫入檔案，請新增 `--output-file` 旗標。

如要翻譯查詢而不建立檔案，請透過標準輸入內容傳送查詢，並省略 `--input-file` 旗標：

```
echo 'SELECT 1;' | gcloud alpha bq migration translate \
  --source-dialect=teradata \
  --target-dialect=bigquery \
  --location=us
```

如要套用原本會在「Translation settings」(翻譯設定) 中設定的自訂項目，請使用下列旗標：

* `--translation-config-files`：以半形逗號分隔的[設定 YAML 檔案](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw)清單。檔案名稱結尾必須是 `.config.yaml` 或 `.ai_config.yaml`。
* `--metadata-gcs-uri`：中繼資料 ZIP 檔案的 Cloud Storage URI。

### MCP

如要翻譯 AI 應用程式或代理的查詢，請將 MCP 用戶端連至 BigQuery Migration Service MCP 伺服器。如需設定操作說明和必要角色，請參閱「[設定 MCP 用戶端，以便使用 BigQuery Migration Service MCP 伺服器](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp?hl=zh-tw#configure-client)」。

提示 MCP 用戶端翻譯查詢：

```
Translate this query from DIALECT: QUERY. Use PROJECT_NUMBER and LOCATION.
```

更改下列內容：

* `DIALECT`：要翻譯的 SQL 查詢方言，例如 `Teradata`。如需支援的值，請參閱「[支援的 SQL 方言](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#supported_sql_dialects)」。
* `QUERY`：要翻譯的 SQL 查詢。
* `PROJECT_NUMBER`：您的 Google Cloud[專案編號](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects?hl=zh-tw#before_you_begin)。
* `LOCATION`：要執行翻譯工作的[位置](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations?hl=zh-tw#locations)，例如 `us` 或 `eu`。

使用這則提示時，MCP 用戶端會呼叫 [`translate_query` 工具](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/translate_query?hl=zh-tw)，然後定期呼叫 [`get_translation` 工具](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/get_translation?hl=zh-tw)，直到翻譯狀態為 `SUCCEEDED` 或 `FAILED`，並顯示翻譯後的查詢和任何翻譯記錄。

您也可以要求 MCP 用戶端在翻譯中加入[中繼資料 ZIP 檔案](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)或[設定 YAML 檔案](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw)、使用 [`explain_translation` 工具](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/explain_translation?hl=zh-tw)說明翻譯，或使用 [`generate_ddl_suggestion`](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/generate_ddl_suggestion?hl=zh-tw) 和 [`fetch_ddl_suggestion`](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/fetch_ddl_suggestion?hl=zh-tw) 工具推論來源 DDL 陳述式。如需更多提示範例，請參閱「[使用 BigQuery Migration Service MCP 伺服器](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp?hl=zh-tw#sample-prompts)」。

## 探索翻譯輸出內容

視您提供的設定檔而定，翻譯查詢可能會產生翻譯後的 SQL、依 `SOURCE_SQL` 規則重寫的來源 SQL、依 `TARGET_SQL` 規則重寫的目標 SQL，以及翻譯說明。詳情請參閱「[使用 YAML 轉換 SQL 翻譯](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw)」。

如要查看各項翻譯輸出內容，請選取下列其中一個選項：

### 控制台

在 Google Cloud 控制台的 SQL 編輯器中，您可以在下列位置找到各項輸出內容：

* 翻譯後的 SQL：點選「Translate」(翻譯) 後，SQL 編輯器的右側窗格。
* 重寫的來源 SQL：執行翻譯後，或在左側窗格中依序點選「Assist」(輔助) >「View suggestions」(查看建議) 後，會顯示「Preview suggested changes」(預覽建議的變更) 對話方塊。詳情請參閱「[建立及套用 Gemini 強化翻譯規則](#create-apply-rules)」。
* 重寫的目標 SQL：在右側窗格中，依序點選「Assist」>「View suggestions」。詳情請參閱「[建立及套用 Gemini 強化翻譯規則](#create-apply-rules)」。
* 翻譯說明：依序點選「輔助」>「分析這段譯文」。詳情請參閱「[說明翻譯](#explain_a_translation)」。
* 查詢最佳化建議 ([預先發布版](https://docs.cloud.google.com/products?hl=zh-tw#product-launch-stages))：在「Translation results」(翻譯結果) 窗格中，按一下「Log messages」(記錄訊息) 分頁標籤，然後點選「Action」(動作) 欄中的「View optimization」(查看最佳化)。詳情請參閱「[最佳化 GoogleSQL 查詢](#optimize-translated-queries)」。

### gcloud

**預覽**

這項產品或功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前的產品和功能是按照「原樣」提供，支援範圍可能有限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

根據預設，`gcloud alpha bq migration translate` 指令會將翻譯後的 SQL、任何重寫的來源 SQL，以及任何重寫的目標 SQL 列印至標準輸出內容。如要將各項輸出內容寫入本機檔案，請改用下列旗標：

* `--output-file`：本機檔案，用於接收翻譯引擎在套用 `*.config.yaml` 檔案中的任何規則後，產生的翻譯 SQL。
* `--source-sql-suggestion-output-file`：本機檔案，用於接收 Gemini 在翻譯前產生的重寫來源 SQL，方法是將 `*.ai_config.yaml` 檔案中的 `SOURCE_SQL` 規則套用至輸入 SQL。
* `--target-sql-suggestion-output-file`：本機檔案，用於接收 Gemini 產生的重寫目標 SQL。Gemini 會將 `*.ai_config.yaml` 檔案中的 `TARGET_SQL` 規則套用至翻譯後的 SQL，產生重寫目標 SQL。
* `--explanation-output-file`：本機檔案，用於接收 Gemini 生成的翻譯說明。只有在指定這個旗標時，指令才會產生說明，且不會將說明輸出至標準輸出內容。

## 最佳化 GoogleSQL 查詢

**預覽**

這項產品或功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前的產品和功能是按照「原樣」提供，支援範圍可能有限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

**注意：**如要尋求支援，或針對這項功能提供意見回饋，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

您可以在Google Cloud 控制台使用互動式 SQL 翻譯器，最佳化 BigQuery 中現有的 GoogleSQL 查詢。對 GoogleSQL 查詢執行互動式翻譯時，互動式 SQL 翻譯器會建議選用的確定性 SQL 轉換，減少運算單元用量和掃描的位元組。支援的最佳化範例如下：

* 將重複的一般資料表運算式 (CTE) 具體化為臨時資料表。
* 將獨立純量純量子查詢或複雜常數擷取至 `DECLARE` 變數，以改善分區和叢集剪除。
* 將函式包裝的日期或時間戳記篩選器，重寫為連續範圍篩選器，以便進行分區剪枝。

每項轉換對效能的影響，取決於資料分布和工作負載。在部署至正式環境前，請先根據原始查詢評估建議的 SQL。

### 必要條件和目錄中繼資料

如果您先前未使用過互動式 SQL 翻譯器，請[啟用 SQL 翻譯並取得必要權限](#before_you_begin)。

查詢最佳化建議會針對您選取 **GoogleSQL** 做為來源方言的指定查詢。如未設定[翻譯中繼資料 ZIP 檔案](#translate-with-additional-configs)，互動式 SQL 翻譯器會自動從 BigQuery 載入目錄中繼資料。

如要自動載入目錄中繼資料，您必須具備參照資料集、資料表或常式的 `bigquery.tables.get` 和 `bigquery.routines.get` 權限。預先定義的 [BigQuery 中繼資料檢視者角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.metadataViewer) (`roles/bigquery.metadataViewer`) 包含這些權限。

### 查看並套用最佳化建議

如要在Google Cloud 控制台中查看及套用查詢最佳化建議，請按照下列步驟操作：

1. 如果尚未啟用 SQL 轉譯功能，請在**「Editor」(編輯器)** 窗格中，
   依序點選**「Tools」(工具)>「Enable SQL translation」(啟用 SQL 轉譯)**。
2. 在「Translating from」(翻譯來源) 清單中，選取「GoogleSQL」。
3. 在左側窗格中輸入 GoogleSQL 查詢，然後按一下「Translate」(翻譯)。如需完整的互動式翻譯操作說明，請參閱「[將查詢翻譯成 GoogleSQL](#translate_a_query_into_standard_sql)」。
4. 在「Translation results」(翻譯結果) 窗格中，按一下「Log messages」(記錄訊息) 分頁標籤。
5. 找出「類別」欄中含有 `OptimizationTransform`、訊息開頭為 `Potential optimization available: RULE_NAME`，且「動作」欄中含有「查看最佳化建議」的資料列。

   在訊息中，`RULE_NAME` 是最佳化名稱，例如 `REWRITE_CTE_TO_TEMP_TABLE`。如果沒有相符的資料列，表示查詢不適用任何支援的最佳化功能。您可以授予翻譯工具[目錄中繼資料存取權](#optimize-prerequisites)，增加最佳化機會。
6. 在該列中，按一下「查看最佳化建議」。

   系統會開啟「Query optimization suggestions」(查詢最佳化建議) 對話方塊，並預先選取該規則，其他偵測到的規則則會列在「Available Optimizations」(可用的最佳化建議) 窗格中。
7. 在「可用的最佳化功能」窗格中，選取或清除最佳化規則。

   「Translated query (Current)」(翻譯查詢 (目前)) 和「Optimized query (Proposed)」(最佳化查詢 (建議)) 窗格的並排比較會自動更新。如要閱讀規則說明，請將游標懸停在規則旁的 help\_outline「Show optimization description」(顯示最佳化說明)。您也可以先在「Optimized query (Proposed)」(最佳化查詢 (建議)) 窗格中直接編輯查詢，再點選「Apply」(套用)。
8. 如要將編輯器中的翻譯查詢替換為最佳化 GoogleSQL 查詢，請按一下「Apply」(套用)。

   如果重新開啟相同翻譯的對話方塊，先前套用的規則仍會保持選取狀態，且無法清除，但您可以選取其他要套用的規則。
9. 選用：如要測試最佳化查詢，請按一下「執行」。

   如要比較運算單元用量與原始查詢，請參閱「[查詢計畫和時間軸](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw)」。

### 限制

Google Cloud 控制台中的查詢最佳化建議有下列限制：

* 「Query optimization suggestions」(查詢最佳化建議) 對話方塊只會從 BigQuery 目錄載入中繼資料，不會使用 Cloud Storage 中[設定的翻譯中繼資料](#translate-with-additional-configs)。
* 如果是其他來源方言，當 BigQuery 中沒有參照的資料表時，可能無法套用結構定義相關規則，且未知的資料欄類型可能會降低輸出品質。
* 建議只會套用所選的查詢層級轉換，並排除 DDL 轉換，例如 `REWRITE_ZERO_SCALE_NUMERIC_AS_INTEGER` 和 `APPROXIMATE_RANGE_PARTITIONS` 規則。
* 建議不接受自訂參數，且一律會以預設參數值執行。

如要使用完整的最佳化功能，包括其他來源方言、DDL 轉換和自訂參數，您可以在翻譯期間，使用設定 YAML 檔案中的最佳化工具規則。詳情請參閱「[最佳化及提升翻譯 SQL 的效能](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw#optimize_and_improve_the_performance_of_translated_sql)」。

## 搭配使用 Gemini 和互動式 SQL 翻譯器

您可以設定互動式 SQL 翻譯器，調整互動式 SQL 翻譯器翻譯來源 SQL 的方式。您可以透過 YAML 設定檔提供自己的規則，以便與 Gemini 搭配使用，或提供包含 SQL 物件中繼資料或物件對應資訊的設定 YAML 檔案。

### 建立及套用 Gemini 強化翻譯規則

**注意：**如要取得支援及提供預先發布版功能的意見回饋，請傳送電子郵件至 [ai-sql-translation-help@google.com](mailto:ai-sql-translation-help@google.com)。

您可以建立翻譯規則，自訂互動式 SQL 翻譯器翻譯 SQL 的方式。互動式 SQL 翻譯器會根據您指派的 Gemini 強化 SQL 翻譯規則調整翻譯，讓您根據遷移需求自訂翻譯結果。

如要建立 Gemini 強化 SQL 轉譯規則，可以在控制台建立，也可以建立設定 YAML 檔案並上傳至 Cloud Storage。

### 控制台

如要為輸入 SQL 建立 Gemini 強化 SQL 轉譯規則，請在查詢編輯器中編寫輸入 SQL 查詢，然後依序點選「ASSIST」(協助) >「Customize」(自訂)。([預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages))

同樣地，如要為輸出 SQL 建立 Gemini 強化 SQL 翻譯規則，請執行互動式翻譯，然後依序點選「ASSIST」(協助) >「Customize this translation」(自訂這項翻譯)。

「自訂」選單出現後，請繼續執行下列步驟。

1. 使用下列其中一或兩項提示建立翻譯規則：

   * 在「Find and replace a pattern」(尋找並取代模式) 提示中，在「Replace」(取代) 欄位指定要取代的 SQL 模式，並在「With」(取代為) 欄位指定要取代的 SQL 模式。

     SQL 模式可以包含 SQL 指令碼中的任意數量的陳述式、子句或函式。使用這類提示建立規則時，Gemini 強化 SQL 轉譯功能會找出 SQL 查詢中該 SQL 模式的所有例項，並動態替換成其他 SQL 模式。舉例來說，您可以使用這則提示建立規則，將所有 `months_between (X,Y)` 替換為 `date_diff(X,Y,MONTH)`。
   * 在「Describe a change to the output」(說明輸出內容的變更) 欄位中，以自然語言輸入 SQL 翻譯輸出內容的變更。

     使用這則提示建立規則時，Gemini 強化版 SQL 轉譯功能會辨識要求，並對 SQL 查詢進行指定變更。
2. 按一下「預覽」。
3. 在「Suggestions generated by Gemini」(Gemini 生成的建議) 對話方塊中，查看 Gemini 強化版 SQL 轉譯功能根據規則對 SQL 查詢所做的變更。
4. 選用：如要新增這項規則，以便用於日後的翻譯作業，請勾選「Save this prompt...」(儲存這項提示...) 核取方塊。

   規則會儲存在預設設定 YAML 檔案或 `__default.ai_config.yaml` 中。這個設定 YAML 檔案會儲存至 Cloud Storage 資料夾，如[轉譯設定](#translate-with-additional-configs)的「Translation Configuration Source Location」(轉譯設定來源位置) 欄位所指定。如果尚未設定**轉譯設定來源位置**，系統會顯示資料夾瀏覽器，讓您選取位置。設定 YAML 檔案須遵守[設定檔大小限制](#config-limitations)。
5. 如要將建議的變更套用至 SQL 查詢，請按一下「套用」。

### YAML

如要建立 Gemini 強化 SQL 轉譯規則，您可以建立 Gemini 設定 YAML 檔案，並上傳至 Cloud Storage。詳情請參閱「[建立 Gemini 設定 YAML 檔案](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw#ai_yaml_guidelines)」。

上傳 Gemini 強化 SQL 轉譯規則至 Cloud Storage 後，請按照下列步驟套用規則：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中，依序點選「工具」>「翻譯設定」。
3. 在「Translation Configuration Source Location」(翻譯設定來源位置) 欄位中，指定儲存在 Cloud Storage 資料夾中的 Gemini 型 YAML 檔案路徑。
4. 按一下「儲存」。

   儲存後，請執行互動式翻譯。互動式翻譯工具會根據設定 YAML 檔案 (如有) 中的規則，建議您變更翻譯。

如果 Gemini 根據您的規則，為輸入內容提供建議，系統會顯示「Preview suggested changes」(預覽建議的變更) 對話方塊，並顯示可能對翻譯輸入內容進行的變更。([預覽](https://cloud.google.com/products?hl=zh-tw#product-launch-stages))

如果 Gemini 可根據規則提供輸出內容建議，程式碼編輯器會顯示通知橫幅。如要查看及套用這些建議，請按照下列步驟操作：

1. 在程式碼編輯器任一側，依序點選「Assist」>「View suggestions」，即可重新查看對應查詢的建議變更。
2. 在「Suggestions generated by Gemini」(Gemini 生成的建議) 對話方塊中，查看 Gemini 根據轉譯規則對 SQL 查詢所做的變更。
3. 如要將建議變更套用至翻譯輸出內容，請按一下「套用」。

#### 更新 Gemini 設定 YAML 檔案

如要更新現有的設定 YAML 檔案，請按照下列步驟操作：

1. 在「Suggestions generated in Gemini」(Gemini 生成的建議) 對話方塊中，按一下「View Gemini rule config file」(查看 Gemini 規則設定檔)。
2. 設定編輯器顯示後，選取要編輯的設定 YAML 檔案。
3. 進行變更，然後按一下「儲存」。
4. 按一下「完成」，關閉 YAML 編輯器。
5. 執行互動式轉譯，套用更新後的規則。

### 說明譯文

**預覽**

這項產品或功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前的產品和功能是按照「原樣」提供，支援範圍可能有限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

**注意：**透過 Gemini 強化 SQL 翻譯功能，您可以使用 Gemini 模型生成指令碼的文字說明。Gemini 強化 SQL 翻譯功能可免付費使用 Gemini，但有額度限制。這個用量足以應付大多數遷移專案。如要申請提高這項限制，或針對這項預先發布版功能尋求支援及提供意見回饋，請傳送電子郵件至 [ai-sql-translation-help@google.com](mailto:ai-sql-translation-help@google.com)。

執行互動式翻譯後，您可以要求 Gemini 生成文字說明。生成的文字包含翻譯 SQL 查詢的摘要。Gemini 也會找出來源 SQL 查詢和轉譯後的 GoogleSQL 查詢之間的轉譯差異和不一致之處。

如要取得 Gemini 生成的 SQL 翻譯說明，請按照下列步驟操作：

1. 如要建立 Gemini 生成的 SQL 翻譯說明，請依序點選「Assist」(協助) 和「Explain this translation」(說明這項翻譯)。

### 使用批次翻譯設定 ID 翻譯

您可以提供批次翻譯設定 ID，執行與批次翻譯工作具有相同翻譯設定的互動式查詢。

1. 在查詢編輯器中，依序點選「工具」>「翻譯設定」。
2. 在「Translation Configuration ID」(翻譯設定 ID) 欄位中，提供批次翻譯設定 ID，套用已完成 BigQuery 批次遷移工作的相同翻譯設定。

   如要找出工作的批次翻譯設定 ID，請在「SQL translation」(SQL 翻譯) 頁面中選取批次翻譯工作，然後按一下「Translation Configuration」(翻譯設定) 分頁標籤。批次翻譯設定 ID 會列為「Resource name」(資源名稱)。
3. 按一下「儲存」。

### 使用其他設定翻譯

您可以指定儲存在 Cloud Storage 資料夾中的設定 YAML 檔案，透過其他翻譯設定執行互動式查詢。翻譯設定可能包含來源資料庫的 SQL 物件中繼資料或物件對應資訊，可提升翻譯品質。舉例來說，您可以加入來源資料庫的 DDL 資訊或結構定義，提升互動式 SQL 翻譯品質。

如要指定翻譯設定，請提供翻譯設定來源檔案的位置，步驟如下：

1. 在查詢編輯器中，依序點選「工具」>「翻譯設定」。
2. 在「Translation Configuration Source Location」(翻譯設定來源位置) 欄位中，指定儲存在 Cloud Storage 資料夾中的翻譯設定檔路徑。

   BigQuery 互動式 SQL 翻譯器支援包含[翻譯中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)和[物件名稱對應](https://docs.cloud.google.com/bigquery/docs/output-name-mapping?hl=zh-tw)的中繼資料 ZIP 檔案。如要瞭解如何將檔案上傳至 Cloud Storage，請參閱「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。
3. 按一下「儲存」。

### 設定檔大小限制

使用 BigQuery 互動式 SQL 翻譯工具搭配翻譯設定檔時，壓縮的中繼資料檔案或 YAML 設定檔必須小於 50 MB。如果檔案大小超過 50 MB，互動式轉譯器會在轉譯期間略過該設定檔，並產生類似下列的錯誤訊息：

`CONFIG ERROR: Skip reading file "gs://metadata-file.zip". File size (150,000,000 bytes)
exceeds limit (50 MB).`

如要縮減中繼資料檔案大小，其中一個方法是使用 `--database` 或 `--schema` 旗標，只擷取與翻譯輸入查詢相關的資料庫或結構定義中繼資料。如要進一步瞭解如何在[產生中繼資料檔案](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)時使用這些旗標，請參閱「[全域旗標](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#global_flags)」。

## 排解翻譯錯誤

以下各節說明使用互動式 SQL 翻譯器時常見的錯誤。

### `RelationNotFound` 或 `AttributeNotFound` 翻譯問題

使用[互動式 SQL 翻譯器](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator?hl=zh-tw#translate_a_query_into_standard_sql)翻譯查詢後，您可能會遇到翻譯失敗，並出現 `RelationNotFound` 或 `AttributeNotFound` 錯誤。

如要找出失敗的翻譯，請前往 Google Cloud 控制台 BigQuery 的「Translation details」(翻譯詳細資料) 頁面，然後開啟「Log Messages」(記錄訊息) 分頁。

為確保翻譯結果最準確，您可以先輸入查詢中使用的任何資料表的資料定義語言 (DDL) 陳述式，再輸入查詢本身。舉例來說，如要翻譯 Amazon Redshift 查詢 `select table1.field1, table2.field1 from table1, table2 where table1.id = table2.id;`，請在互動式 SQL 翻譯器中輸入下列 SQL 陳述式：

```
create table schema1.table1 (id int, field1 int, field2 varchar(16));
create table schema1.table2 (id int, field1 varchar(30), field2 date);

select table1.field1, table2.field1
from table1, table2
where table1.id = table2.id;
```

#### 使用 Gemini 修正翻譯問題

**預覽**

這項產品或功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前的產品和功能是按照「原樣」提供，支援範圍可能有限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

**注意：**如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

如要修正失敗的翻譯工作，並解決 `RelationNotFound` 或 `AttributeNotFound` 錯誤，您也可以使用 Gemini 解決這些問題：

1. 在 Google Cloud 控制台的 BigQuery 中，前往「Translation details」(翻譯詳細資料) 頁面，然後開啟「Log Messages」(記錄訊息) 分頁。
2. 在「Category」(類別) 欄中，按一下含有 `RelationNotFound` 或 `AttributeNotFound` 訊息的查詢。
3. 按一下「建議修正」。
4. 按一下「套用」。
5. 如要重新翻譯查詢，請點選「Translate」(翻譯)。

## 定價

使用互動式 SQL 翻譯器無須付費。不過，儲存輸入和輸出檔案的儲存空間會產生一般費用。詳情請參閱「[儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。

## 後續步驟

進一步瞭解資料倉儲遷移作業的下列步驟：

* [遷移作業總覽](https://docs.cloud.google.com/bigquery/docs/migration/migration-overview?hl=zh-tw)
* [遷移評估](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw)
* [結構定義與資料移轉總覽](https://docs.cloud.google.com/bigquery/docs/migration/schema-data-overview?hl=zh-tw)
* [批次 SQL 翻譯](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw)
* [使用 BigQuery Migration Service MCP 伺服器](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp?hl=zh-tw)
* [資料管道](https://docs.cloud.google.com/bigquery/docs/migration/pipelines?hl=zh-tw)
* [資料安全性與管理](https://docs.cloud.google.com/bigquery/docs/data-governance?hl=zh-tw)
* [資料驗證工具](https://github.com/GoogleCloudPlatform/professional-services-data-validator#data-validation-tool)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]