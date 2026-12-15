Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# BigQuery 管道簡介

您可以使用 BigQuery 管道，自動執行並簡化 BigQuery 資料處理程序。您可以透過管道，依序排定及執行程式碼資產，提高效率並減少人工作業。

## 總覽

管道採用 [Dataform](https://docs.cloud.google.com/dataform/docs/overview?hl=zh-tw) 技術。除了執行程式碼資產外，Dataform 也會自動更新 Knowledge Catalog 中，在管道內建立的資料表中繼資料。

管道包含下列一或多個程式碼資產：

* [Notebooks](https://docs.cloud.google.com/bigquery/docs/programmatic-analysis?hl=zh-tw)
* [SQL 查詢](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw)
* [資料準備](https://docs.cloud.google.com/bigquery/docs/data-prep-introduction?hl=zh-tw)
* [屬性圖](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs?hl=zh-tw) ([預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages))
* SQLX 工作，包括資料表、檢視表、來源和資料品質測試

您可以使用管道，排定程式碼資產的執行時間。舉例來說，您可以排定每日執行 SQL 查詢，並使用最新的來源資料更新資料表，然後將資料表用於資訊主頁。

在具有多個程式碼資產的管道中，您可以定義執行順序。舉例來說，如要訓練機器學習模型，您可以建立工作流程，先透過 SQL 查詢準備資料，再由後續的筆記本使用該資料訓練模型。

觸發管道執行作業時，BigQuery 會按照依附元件定義的順序執行動作。BigQuery 會針對每項動作執行下列步驟：

1. 在 BigQuery 中執行編譯後的 SQL。
2. 更新執行記錄中的動作狀態。
3. 成功完成動作後，Dataform 會自動啟動中繼資料同步至 Knowledge Catalog。這項充實程序會使用 SQLX 設定中定義的語意中繼資料，更新 Knowledge Catalog。同步處理作業會以非同步方式進行，並採用重試機制，確保 Dataplex API 暫時無法使用時，中繼資料更新不會影響管道延遲時間，或導致工作流程失敗。

## 功能

您可以在管道中執行下列操作：

* [建立新項目或匯入現有項目](https://docs.cloud.google.com/bigquery/docs/create-pipelines?hl=zh-tw#add_a_pipeline_task)：將 SQL 查詢、筆記本、資料準備、屬性圖或 SQLX 工作匯入管道。
* [排定管道](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines?hl=zh-tw)，在指定時間和頻率自動執行。
* 與指定的使用者或群組[共用管道](https://docs.cloud.google.com/bigquery/docs/create-pipelines?hl=zh-tw#share_a_pipeline)。
* [分享管道連結](https://docs.cloud.google.com/bigquery/docs/create-pipelines?hl=zh-tw#share_a_link_to_a_pipeline)。

## 限制

管道有下列限制：

* 管道僅適用於 Google Cloud 控制台。
* 管道建立後，就無法變更儲存區域。
* 您可以將所選管道的存取權授予使用者或群組，但無法授予管道內個別工作的存取權。
* 如果排定的管道執行作業未在下一次排定的執行作業開始前完成，系統會略過下一次排定的執行作業，並標示錯誤。

## 設定程式碼資產的預設區域

Google Cloud 專案中的所有新程式碼資產都會使用預設區域。資產建立後，就無法變更區域。

**重要事項：**如果在建立程式碼資產時變更區域，該區域會成為後續所有程式碼資產的預設區域。現有程式碼資產不受影響。

如要設定新程式碼資產的預設區域，請按照下列步驟操作：

1. 前往「BigQuery」頁面

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在左側窗格中，按一下「folder Files」(檔案)，開啟檔案瀏覽器：
3. 按一下專案名稱旁的 more\_vert「View files panel actions」(查看檔案面板動作) >「Switch code region」(切換程式碼區域)。
4. 選取要設為預設值的程式碼區域。
5. 按一下「儲存」。

如需支援的地區清單，請參閱「[BigQuery Studio 位置](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw#bqstudio-loc)」。

所有程式碼資產都會儲存在[程式碼資產的預設區域](#set_the_default_region_for_code_assets)。更新預設區域後，之後建立的所有程式碼資產都會變更區域。

## 配額與限制

BigQuery 管道須遵守 [Dataform 配額和限制](https://docs.cloud.google.com/dataform/docs/quotas?hl=zh-tw)。

## 定價

執行 BigQuery 管道工作時，會產生 BigQuery 運算和儲存費用。詳情請參閱「[BigQuery 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw)」一文。

如果 pipeline 含有筆記本，系統會根據[預設機器類型](https://docs.cloud.google.com/colab/docs/runtimes?hl=zh-tw#default_runtime_specifications)收取 Colab Enterprise 執行階段費用。如需定價詳細資料，請參閱「[Colab Enterprise 定價](https://cloud.google.com/colab/pricing?hl=zh-tw)」。

每次執行 BigQuery 管道時，系統都會使用 [Cloud Logging](https://docs.cloud.google.com/logging/docs?hl=zh-tw) 記錄。BigQuery 管道執行作業會自動啟用記錄功能，這可能會產生 Cloud Logging 帳單費用。詳情請參閱 [Cloud Logging 定價](https://cloud.google.com/logging/pricing?hl=zh-tw)。

## 後續步驟

* 瞭解如何[建立管道](https://docs.cloud.google.com/bigquery/docs/create-pipelines?hl=zh-tw)。
* 瞭解如何[管理管道](https://docs.cloud.google.com/bigquery/docs/manage-pipelines?hl=zh-tw)。
* 瞭解如何[排定管道](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-14 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-14 (世界標準時間)。"],[],[]]