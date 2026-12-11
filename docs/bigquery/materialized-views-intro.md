Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# materialized view 簡介

BigQuery materialized view (MV) 是預先運算的檢視表，會定期快取查詢結果，提高效能並降低頻繁、可預測工作負載的執行成本。當您使用週期性匯總或篩選模式查詢大型資料集時 (例如為 Looker 或其他商業智慧 (BI) 資訊主頁提供資料的查詢)，materialized view 可讓 BigQuery 讀取精簡的預先匯總資料，而不必在每次執行時掃描原始基礎資料表。舉例來說，如果週期性資訊主頁查詢每次執行時都會掃描 1 TB 的原始事件資料，將該查詢轉送至儲存 10 GB 每日匯總資料的預先匯總 materialized view，可減少 99% 的掃描位元組。具體化檢視表會自動將預先運算的資料與基礎資料表中的近期變更合併，因此不需手動建立資料管道，就能傳回最新的查詢結果。

本文適用於設計高效能數據分析管道的資料工程師、資料庫管理員和商業智慧開發人員。如要實作 materialized view，您應熟悉 BigQuery 資料集結構、GoogleSQL 匯總函式和查詢費用結構。

## materialized view 學習路徑

如要在實際工作環境中設計、部署及操作 materialized view，請按照下列三階段工作流程操作：

1. **瞭解概念並選擇最佳化模式**。請參閱本文，瞭解 [materialized view 類型](#types)、[最佳化決策架構](#choose_pattern)，以及 [SQL 和版本限制](#limitations)。
2. **導入及查詢**。請按照「[使用 materialized view 加快數據分析速度](https://docs.cloud.google.com/bigquery/docs/materialized-views-tutorial?hl=zh-tw)」教學課程操作，[建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)，並[使用智慧微調功能加快查詢速度](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#smart_tuning)。
3. **監控與疑難排解**。使用 `INFORMATION_SCHEMA` 檢視表和 Cloud Monitoring 警告，[稽核智慧微調重寫和重新整理工作](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor?hl=zh-tw)，並按照「[排解 materialized view 問題](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)」一文解決錯誤。

## materialized view 的優點

下列用途突顯了 materialized view 的價值：

* **預先處理資料**。準備匯總、篩選器、彙整和叢集，提高查詢效能。
* **資訊主頁加速**。強化 Looker 等商業智慧工具，這類工具經常查詢相同的匯總指標，例如每日活躍使用者。
* **即時分析大量串流**。可針對接收高速串流資料的資料表，提供更快速的回應。
* **成本管理**。降低對大型資料集重複執行昂貴查詢的成本。

## materialized view 類型

materialized view 分為兩種：

* *漸進式 materialized view* 支援的功能有限。如要進一步瞭解 materialized view 支援的 SQL 語法，請參閱「[建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)」。只有增量 materialized view 才能使用[智慧微調](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#smart_tuning)功能。
* *非增量 materialized view* 支援增量 materialized view 不支援的大多數語法。

建立 materialized view 時，BigQuery 預設只允許根據「增量」查詢建立檢視表。如要建立非增量檢視表，您可以在 materialized view 的定義中指定 `allow_non_incremental_definition = true`。

最適合使用的 materialized view 類型取決於您的情況。下表比較累加式和非累加式 materialized view 的功能：

| 類別 | 異動項目 | 非增量 |
| --- | --- | --- |
| 支援查詢 | [受限](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#aggregate_requirements) | [大多數查詢](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#create-non-inc) |
| 維護成本 | 可降低常用查詢的費用。如要瞭解如何更新 materialized view，請參閱「[增量更新](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#incremental_updates)」。 | 每次重新整理都會執行完整查詢。 |
| 智慧微調支援 | 支援大多數檢視表查詢。 | 否 |
| 一律顯示最新結果 | 支援。即使基礎資料表在上次重新整理後有所變更，增量檢視表仍會傳回最新的查詢結果。 | 否 |

## 選擇合適的最佳化模式

建立 materialized view 前，請先評估哪種方式最適合您的工作負載：邏輯 view、增量 materialized view、非增量 materialized view、排定的查詢，或是分區和叢集基礎資料表。

下圖說明如何根據查詢頻率、匯總成本和 SQL 需求，選擇最佳化模式：

下表比較 BigQuery 的主要檢視表和資料表最佳化模式：

| 特性 | 邏輯 (標準) 檢視 | 漸進式 materialized view | 非增量 MV 或排定查詢 | 分區和分群資料表 |
| --- | --- | --- | --- | --- |
| 適用情境 | 零儲存空間邏輯抽象、資料欄層級或資料列層級安全性，以及臨時查詢。 | 高頻率商業智慧資訊主頁，以及對大型基礎資料表重複匯總。 | 定期重新整理或排定執行的複雜分析轉換作業 (例如 window 函式或多級式 join)。 | 最佳化基礎資料表的儲存空間版面配置，依日期、時間戳記或高基數索引鍵，刪除不必要的掃描作業。 |
| 實體儲存空間和維護費用 | 無須額外支付儲存空間或背景維護費用；查詢每次執行時都會掃描基礎資料表。 | 儲存預先運算的結果，並在基礎資料表變更時逐步更新。 | 儲存完整查詢輸出內容；每次重新整理都會重新執行完整查詢。 | 僅限基礎資料表儲存空間；自動背景重新分群不會產生額外費用。 |
| 資料更新間隔 | 一律為最新狀態 (在查詢時讀取基礎資料表)。 | 預設一律為最新狀態 (將預先運算的結果與基礎資料表差異合併)，或受 `max_staleness` 限制。 | 非增量 materialized view 的上限為 `max_staleness`；排定查詢則會反映上次排定執行時的資料。 | 一律為最新狀態 (直接儲存基礎資料表資料)。 |
| 自動重寫查詢 (智慧微調) | 不適用。 | 支援大多數檢視表查詢。對基礎資料表執行的查詢可自動重新轉送至 materialized view，您也可以直接查詢檢視表。 | 不支援。查詢必須直接參照檢視表或目的地資料表。 | 不適用 (查詢已指定基礎資料表)。 |
| SQL 語法支援 | 完整的 GoogleSQL 語法。 | [受限的增量 SQL 子集](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#query_limitations)。 | [大多數 GoogleSQL 查詢](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#create-non-inc)。 | 不適用。 |

如要詳細比較檢視表抽象化，請參閱「[邏輯和 materialized view 總覽](https://docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview?hl=zh-tw)」。

## 主要特性

materialized view 的主要特徵包括：

* **自動重新整理**：當基礎資料表變更時，BigQuery 會在背景預先運算 materialized view。BigQuery 會自動將基礎資料表的遞增資料變更，新增至 materialized view，使用者不需採取任何行動。
* **提供最新資料**。materialized view 會傳回最新資料。如果基礎資料表的變更可能導致 materialized view 無效，BigQuery 會直接從基礎資料表讀取資料。如果基礎資料表的變更不會導致 materialized view 失效，BigQuery 就會從 materialized view 讀取其餘資料，並只從基礎資料表讀取變更。

  下圖顯示用於合併即時資料變更的邏輯：
* **智慧微調**。如果對基礎資料表執行的查詢有任何部分可透過查詢 materialized view 解決，BigQuery 就會重新轉送查詢，改用 materialized view，以提高效能和效率。如要瞭解智慧微調功能如何及何時能改善查詢，請參閱「[使用 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#smart_tuning)」。

  下圖顯示智慧微調的查詢重新轉送工作流程：

## 授權 materialized view

您可以建立授權 materialized view，將來源資料集的部分資料，共用至次要資料集的 view。接著，您可以與特定使用者和群組 (主體) 共用這個檢視表。主體可以查詢您在檢視表中提供的資料，但無法直接存取來源資料集。

授權檢視表和授權 materialized view 的授權方式相同。詳情請參閱「[授權檢視表](https://docs.cloud.google.com/bigquery/docs/authorized-views?hl=zh-tw)」。

## 與其他 BigQuery 功能互動

下列 BigQuery 功能可與 materialized view 搭配使用：

* **[查詢計畫說明](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw)。**查詢計畫會顯示掃描了哪些 materialized view (如有)，以及從 materialized view 和基礎資料表讀取了多少位元組。
* **[查詢快取](https://docs.cloud.google.com/bigquery/docs/cached-results?hl=zh-tw)。**BigQuery 使用 materialized view 重寫的查詢結果可以快取，但須遵守一般限制，例如使用確定性函式，且沒有主動串流至基礎資料表。
* **[費用限制](https://docs.cloud.google.com/bigquery/docs/best-practices-costs?hl=zh-tw#restrict-bytes-billed)。**
  如果您指定計費位元組數上限，且查詢讀取的資料超出該上限，則無論查詢使用的是 materialized view、基礎資料表或兩者，查詢都會失敗，不會產生費用。
* **[使用模擬測試預估費用](https://docs.cloud.google.com/bigquery/docs/best-practices-costs?hl=zh-tw#perform-dry-run)。**
  模擬測試會使用可用的 materialized view 重複查詢重寫邏輯，並提供費用預估。您可以使用這項功能，測試特定查詢是否使用任何 materialized view。
* **[跨區域資料複製](https://docs.cloud.google.com/bigquery/docs/data-replication?hl=zh-tw)。**
  您可以針對已啟用跨區域複製功能的 BigQuery 資料表建立 materialized view，但只能在主要區域建立。如果使用次要區域，可能會看到下列錯誤訊息：`The dataset replica of the cross region dataset {PROJECT}:{DATASET} in region {REGION} is read-only because it's not the primary replica.`

除了這些功能之外，您也可以在具有特定功能的資料表上建立 materialized view，詳情請參閱下列各節。

### 已啟用變更資料擷取功能的資料表

您可以對已啟用[變更資料擷取](https://docs.cloud.google.com/bigquery/docs/change-data-capture?hl=zh-tw) (CDC) 的資料表建立 materialized view，這種模式可用於持續擷取資料庫或資料表變更。這些 materialized view 的運作方式與 BigQuery 資料表的 materialized view 類似，包括自動重新整理的優點。materialized view 無法執行[執行階段合併查詢](https://docs.cloud.google.com/bigquery/docs/change-data-capture?hl=zh-tw#query-max-staleness)，因此您必須為 materialized view 設定足夠的 `max_staleness`，以免執行階段合併工作。詳情請參閱「[對啟用變更資料擷取的資料表使用 materialized view 的限制](#cdc_limits)」。

### 啟用 BigLake 中繼資料快取的資料表

[啟用 BigLake 中繼資料快取的資料表](https://docs.cloud.google.com/bigquery/docs/biglake-intro?hl=zh-tw#metadata_caching_for_performance)，其 materialized view 可參照儲存在 Cloud Storage 和 Amazon Simple Storage Service (Amazon S3) 的結構化資料。這些 materialized view 的運作方式與 BigQuery 代管儲存空間資料表的 materialized view 類似，包括自動重新整理和智慧微調等優點。其他優點包括預先匯總、預先篩選及預先彙整儲存在 BigQuery 外部的資料。BigLake 資料表的 materialized view 儲存在 [BigQuery 代管儲存空間](https://docs.cloud.google.com/bigquery/docs/storage_overview?hl=zh-tw)中，並具備該儲存空間的所有特性。

**注意：**如果 BigLake 資料表含有快取中繼資料，當您重新整理該資料表的 materialized view 時，materialized view 的快取資料會包含外部資料表的所有更新內容，直到最近一次建立中繼資料快取為止。

在 Amazon S3 BigLake 資料表建立 materialized view 時，該檢視表中的資料無法與 BigQuery 資料彙整。如要將 materialized view 中的 Amazon S3 資料用於 join，請建立 materialized view 的[副本](https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer?hl=zh-tw#materialized_view_replicas)。您只能透過[已授權的 materialized view](https://docs.cloud.google.com/bigquery/docs/authorized-views?hl=zh-tw) 建立 materialized view 副本。

## 限制

BigQuery materialized view 須遵守下列各節所述的功能和操作限制。

### SQL 和語法限制

* **Dialect**。僅支援 GoogleSQL 方言。
* **SQL 語法**在這個方塊中輸入查詢。materialized view 使用受限的 SQL 語法和一組有限的匯總函式。詳情請參閱「[Materialized view 查詢支援](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#query_limitations)」。
* **系統變數**。materialized view 不支援[系統變數](https://docs.cloud.google.com/bigquery/docs/reference/system-variables?hl=zh-tw)，例如 `@@session_id` 系統變數。
* **參數化資料類型**。materialized view 無法繼承或明確定義[參數化資料類型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types?hl=zh-tw#parameterized_data_types) (例如 `STRING(n)`)，因為參數化資料類型僅適用於基礎資料表資料欄和指令碼變數。
* **資料欄說明**。您可以為 materialized view 設定說明，但無法為 materialized view 中的個別資料欄設定說明。
* **查詢修改**。materialized view 建立後，就無法更新查詢。
* **資料修改**。您無法使用 `COPY`、`EXPORT`、`LOAD`、`WRITE` 等作業或資料操弄語言 (DML) 陳述式，直接更新或操弄 materialized view 資料。
* **CPU 密集運算子**。如果採用按需求計費模式，CPU 密集型運算子 (例如 `UNPIVOT` 或繁重的 `UNNEST` 轉換作業) 可能會導致重新整理失敗。如要解決這個問題，您可以改用按處理能力計費模式、在建立檢視表前將基礎資料表中的轉換資料具體化，或使用[排定的查詢](https://docs.cloud.google.com/bigquery/docs/scheduling-queries?hl=zh-tw)。

### 基礎資料表和巢狀結構限制

* **巢狀結構**。您無法在其他 materialized view 上建立巢狀 materialized view。
* **系統檢視畫面**。您無法在 [`INFORMATION_SCHEMA` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-intro?hl=zh-tw)上建立 materialized view。如要保留歷來中繼資料快照，請設定[排定的查詢](https://docs.cloud.google.com/bigquery/docs/scheduling-queries?hl=zh-tw)，寫入標準 BigQuery 資料表。如要瞭解錯誤詳情和解決方法，請參閱「[參照 `INFORMATION_SCHEMA` 檢視畫面](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw#information_schema_views)」。
* **來源類型**。materialized view 無法查詢外部資料表 (BigLake 資料表除外)、萬用字元資料表、邏輯檢視表1或快照。
* **刪除行為**。如果未先刪除 materialized view 就刪除基礎資料表，materialized view 的查詢和重新整理作業會失敗。如果重新建立基礎資料表，也必須重新建立 materialized view。
* **Spanner 外部資料集**。只有非增量 materialized view 才能有 [Spanner 外部資料集基礎資料表](https://docs.cloud.google.com/bigquery/docs/spanner-external-datasets?hl=zh-tw)。如果非增量 materialized view 的上次重新整理時間超出 `max_staleness` 間隔，查詢就會讀取基礎 Spanner 外部資料集資料表。詳情請參閱「[建立 Spanner 外部資料集的 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#spanner)」。
* **使用 Spanner 快取**。如果查詢是針對參照 [Spanner 外部資料集資料表](https://docs.cloud.google.com/bigquery/docs/spanner-external-datasets?hl=zh-tw)的非漸進式 materialized view 執行，BigQuery 不會快取查詢結果。

### 範圍和區域限制

* **組織邊界**。materialized view 必須與基礎資料表位於相同的專案或組織區塊。
* **過時程度設定**。`max_staleness` 選項的值必須介於 30 分鐘至 3 天 (含) 之間。
* **資源查詢**。基礎資料表參照數量可能有限制，也可能須遵守其他限制。詳情請參閱「[配額與限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#materialized_view_limits)」。

1 邏輯檢視參考資料支援功能目前處於[預先發布版](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)階段。詳情請參閱「[參考邏輯檢視畫面](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#reference_logical_views)」。

### 對已啟用 CDC 的資料表使用 materialized view 的限制

如果 materialized view 的基礎資料表已啟用變更資料擷取 (CDC)，則有下列限制：

* 如果 materialized view 的基礎資料表已啟用[異動資料擷取](https://docs.cloud.google.com/bigquery/docs/change-data-capture?hl=zh-tw)功能，則在查詢中參照該 materialized view 時，就無法參照該資料表。
* 如果資料表已啟用變更資料擷取功能，您在該資料表上建立 materialized view 時，materialized view 無法執行基礎 CDC 資料表的執行階段合併工作。將 materialized view 的 [`max_staleness` 值](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#max_staleness)設為基礎資料表 `max_staleness` 值的至少兩倍。如果基礎 CDC 資料表的目前版本比 materialized view `max_staleness` 舊，對 materialized view 執行的查詢就會失敗。
* 如果資料表已啟用異動資料擷取功能，則無法對該資料表的 materialized view 使用智慧微調。

### BigLake 資料表 materialized view 的限制

BigLake 資料表的 materialized view 有下列限制：

* 您無法對 materialized view 進行分區。基礎資料表可以使用 Apache Hive 分區，但您無法在 BigLake 資料表中，對 materialized view 儲存空間進行分區。這表示只要刪除基礎資料表中的任何內容，materialized view 就會全面重新整理。詳情請參閱「[增量更新](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#incremental_updates)」。
* materialized view 的 [`max_staleness` 選項](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#max_staleness)值必須大於 BigLake 基礎資料表的值，但仍須在 materialized view 的 3 天過時上限內。
* 您無法在單一 materialized view 定義中，彙整 BigQuery 代管資料表和 BigLake 資料表。
* BigQuery BI Engine (快速的記憶體內分析服務) 不支援加速 BigLake 資料表的 materialized view。

## materialized view 定價和 BigQuery 版本

如要瞭解 BigQuery 定價，請參閱「[BigQuery 定價](https://docs.cloud.google.com/bigquery/pricing?hl=zh-tw)」。

materialized view 的費用計算方式如下：

* 查詢 materialized view。
* 維護 materialized view，例如重新整理 materialized view。自動重新整理的費用會計入檢視表所在的專案。手動重新整理的費用會計入執行手動重新整理工作的專案。如要進一步瞭解如何控管維護費用，請參閱「[重新整理工作維護](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw#refresh)」。
* 儲存 materialized view 資料表。

下表列出 materialized view 的計價項目：

| 元件 | 以量計價 | 按處理能力計費 |
| --- | --- | --- |
| 查詢 | materialized view 和基礎資料表任何必要部分處理的位元組數。1 | 運算單元會在查詢期間消耗。 |
| 維護 | 重新整理期間處理的位元組數。 | 重新整理時會耗用運算單元。 |
| 儲存空間 | 儲存在 materialized view 的位元組數。 | 儲存在 materialized view 的位元組數。 |

1BigQuery 會盡可能只讀取自上次重新整理檢視表後的變更。詳情請參閱「[增量更新](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw#incremental_updates)」。

### BigQuery 版本支援和背景重新整理功能

是否支援建立、重新整理及自動將查詢重新轉送至 materialized view，取決於您的定價模式和 [BigQuery 版本預留項目](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)。

下表匯總了不同定價模式的 materialized view 功能和背景重新整理行為：

| 定價模式或版本 | 建立 materialized view | 自動和手動重新整理 | 查詢和智慧微調 | 背景重新整理版位行為 |
| --- | --- | --- | --- | --- |
| 隨選 | 支援 | 支援 | 支援直接查詢和智慧微調 | 使用隨選運算資源，以批次優先順序執行；依處理的位元組數計費。 |
| 標準 | 不支援 | 不支援 | 僅直接查詢現有的 materialized view，不支援智慧微調 | 不適用；不支援自動重新整理或 `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` 預留項目指派作業。 |
| Enterprise | 支援 | 支援 | 支援直接查詢和智慧微調 | 如果已設定，則在 `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` 預留項目指派作業中以批次優先順序執行；否則會改用 `QUERY` 預留項目指派作業或隨選運算資源。 |
| Enterprise Plus | 支援 | 支援 | 支援直接查詢和智慧微調 | 如果已設定，則在 `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` 預留項目指派作業中，以批次優先順序執行；否則會改用 `QUERY` 預留項目指派作業或隨選容量。 |

### 儲存空間費用詳細資料

BigQuery 儲存特定匯總值的方式會影響儲存空間大小的計算方式。對於 materialized view 中的 `AVG`、`ARRAY_AGG` 和 `APPROX_COUNT_DISTINCT` 匯總值，最終值不會直接儲存。相反地，BigQuery 會在內部將 materialized view 儲存為中繼*草圖*，用於產生最終值。

舉例來說，假設您使用下列指令建立 materialized view：

```
CREATE MATERIALIZED VIEW `PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME` AS
SELECT date, AVG(net_paid) AS avg_paid
FROM `PROJECT_ID.DATASET_ID.BASE_TABLE_ID`
GROUP BY date;
```

雖然 `avg_paid` 欄會顯示為 `NUMERIC` 或 `FLOAT64`，但內部會儲存為 `BYTES`，其內容是以專屬格式呈現的中繼草圖。在[資料大小計算](https://docs.cloud.google.com/bigquery/pricing?hl=zh-tw#data)中，資料欄會視為 `BYTES`。

## 後續步驟

* [建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)
* [使用 materialized view 加快數據分析速度](https://docs.cloud.google.com/bigquery/docs/materialized-views-tutorial?hl=zh-tw)
* [邏輯檢視表和 materialized view 總覽](https://docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview?hl=zh-tw)
* [使用 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw)
* [管理 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage?hl=zh-tw)
* [監控 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor?hl=zh-tw)
* [疑難排解 materialized view 問題](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]