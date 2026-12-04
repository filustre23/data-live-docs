Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 資料表簡介

BigQuery 資料表可讓您儲存及查詢資料，資料會以資料列的形式整理成個別記錄，每筆記錄則由資料欄 (也稱為「欄位」) 組成。每個資料表都由結構定義定義，其中描述資料欄名稱、資料類型和其他資訊。

本文說明 BigQuery 的資料表類型、如何使用分區和分群功能整理資料表儲存空間，以及資料表限制、配額、定價和安全性。

## 資料表類型

以下各節說明 BigQuery 支援的資料表類型。

* [標準 BigQuery 資料表](#standard-tables)：儲存在 BigQuery 儲存空間中的結構化資料。
* [外部資料表](#external_tables)：參照儲存在 BigQuery 外部資料的資料表。
* [檢視表](#views)：使用 SQL 查詢建立的邏輯資料表。

您可以在建立資料表時指定結構定義，也可以建立不含結構定義的資料表，並在首次填入資料的查詢工作或載入工作中宣告結構定義。

使用 GoogleSQL 時，請採用 `projectname.datasetname.tablename` 格式來完整限定資料表名稱；使用 bq 指令列工具時，請採用 `projectname:datasetname.tablename` 格式來完整限定資料表名稱。

### 標準 BigQuery 資料表

標準 BigQuery 資料表包含結構化資料，並以資料欄格式儲存在 BigQuery 儲存空間中。您也可以使用符合 [`ObjectRef`](https://docs.cloud.google.com/bigquery/docs/work-with-objectref?hl=zh-tw) 格式的 struct 資料欄，在標準資料表中儲存非結構化資料的參照。如要進一步瞭解如何使用 `ObjectRef` 值，請參閱「[在資料表結構定義中指定 ObjectRef 欄](https://docs.cloud.google.com/bigquery/docs/objectref-columns?hl=zh-tw)」。

BigQuery 包含下列資料表類型：

* 資料表：具有結構定義，且結構定義中的每個資料欄都有資料類型。

  如要瞭解如何建立資料表，請參閱「[建立資料表](https://docs.cloud.google.com/bigquery/docs/tables?hl=zh-tw#create-table)」。
* [資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw)：BigQuery 資料表的輕量可寫入副本。BigQuery 只會儲存資料表副本與基礎資料表之間的差異。

  如要瞭解如何建立資料表副本，請參閱「[建立資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-create?hl=zh-tw)」。
* [資料表快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-intro?hl=zh-tw)：資料表的時間點副本。資料表快照為唯讀，但您可以從資料表快照還原資料表。BigQuery 會儲存快照與基礎資料表之間不同的位元組，因此資料表快照通常會比資料表的完整副本使用較少的儲存空間。

  如要瞭解如何建立資料表快照，請參閱「[建立資料表快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-create?hl=zh-tw)」。

### 外部資料表

外部資料表儲存在 BigQuery 儲存空間外部，並參照儲存在 BigQuery 外部的資料。詳情請參閱「[外部資料來源簡介](https://docs.cloud.google.com/bigquery/docs/external-data-sources?hl=zh-tw)」。外部資料表包含下列類型：

* [BigLake 資料表](https://docs.cloud.google.com/bigquery/docs/biglake-intro?hl=zh-tw)：參照儲存在 Cloud Storage、Amazon Simple Storage Service (Amazon S3) 和 Azure Blob Storage 等資料儲存庫中的結構化資料。這些資料表可讓您在資料表層級強制執行精細的安全性。

  如要瞭解如何建立 BigLake 資料表，請參閱下列主題：

  + [Cloud Storage](https://docs.cloud.google.com/bigquery/docs/query-cloud-storage-using-biglake?hl=zh-tw)
  + [Amazon S3](https://docs.cloud.google.com/bigquery/docs/omni-aws-create-external-table?hl=zh-tw)
  + [Blob 儲存空間](https://docs.cloud.google.com/bigquery/docs/omni-azure-create-external-table?hl=zh-tw)
* [物件資料表](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw)：參照儲存在 Cloud Storage 等資料儲存庫中的非結構化資料。

  如要瞭解如何建立物件資料表，請參閱「[建立物件資料表](https://docs.cloud.google.com/bigquery/docs/object-tables?hl=zh-tw)」。
* [非 BigLake 外部資料表](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)：參照儲存在 Cloud Storage、Google 雲端硬碟和 Bigtable 等資料儲存庫中的結構化資料。與 BigLake 資料表不同，這些資料表無法在資料表層級強制執行精細的安全防護機制。

  如要瞭解如何建立非 BigLake 外部資料表，請參閱下列主題：

  + [Cloud Storage](https://docs.cloud.google.com/bigquery/docs/external-data-cloud-storage?hl=zh-tw)
  + [Google 雲端硬碟](https://docs.cloud.google.com/bigquery/docs/external-data-drive?hl=zh-tw)
  + [Bigtable](https://docs.cloud.google.com/bigquery/docs/external-data-bigtable?hl=zh-tw)

### 瀏覽次數

檢視表是由 SQL 查詢定義的邏輯資料表。包括以下類型：

* [檢視表](https://docs.cloud.google.com/bigquery/docs/views-intro?hl=zh-tw)：使用 SQL 查詢定義的邏輯資料表。每次查詢檢視表時，系統都會執行定義檢視表的查詢。

  如要瞭解如何建立檢視表，請參閱「[建立檢視表](https://docs.cloud.google.com/bigquery/docs/views?hl=zh-tw)」。
* [materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw)：預先運算的 view，會定期快取 view 查詢的結果。快取結果會儲存在 BigQuery 儲存空間中。

  如要瞭解如何建立 materialized view，請參閱「[建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)」。

## 資料表分區和分群

分區和分群並非獨立的資料表類型，您可以將這些儲存空間屬性套用至資料表，控管 BigQuery 實際整理資料表資料的方式。這兩項功能都能讓篩選特定資料欄的查詢掃描較少資料，進而提升查詢效能並降低查詢成本。您可以單獨套用任一功能，也可以在同一個資料表上合併使用這兩項功能。

如要瞭解如何建立分區資料表，請參閱「[建立分區資料表](https://docs.cloud.google.com/bigquery/docs/creating-partitioned-tables?hl=zh-tw)」。

如要瞭解如何建立分群資料表，請參閱「[建立分群資料表](https://docs.cloud.google.com/bigquery/docs/creating-clustered-tables?hl=zh-tw)」。

### 依資料表類型支援分區和分群

視資料表類型而定，可用的分區和分群選項如下：

* **標準 BigQuery 資料表**。您可以對標準資料表進行分區、分群，或同時進行分區和分群。
* **資料表副本和資料表快照。**支援方式與標準資料表相同。資料表快照為唯讀，會保留基礎資料表的分區和分群。分區也有助於降低複製項目和快照的儲存成本，因為 BigQuery 只會複製分區內修改過的資料，而非整個資料表。如果對已設定分區到期時間的分區資料表建立快照，快照不會保留分區到期時間。詳情請參閱「[資料表副本簡介](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw)」和「[資料表快照簡介](https://docs.cloud.google.com/bigquery/docs/table-snapshots-intro?hl=zh-tw)」。
* **外部資料表。**外部資料表 (包括 BigLake 資料表) 不支援叢集。這類資料表支援有限的分區功能：如果外部資料使用 Apache Hive 分區版面配置或 Apache Iceberg 分區規格，BigQuery 就能在您篩選分區資料欄時，剪除分區。詳情請參閱「[管理外部 Hive 分區資料](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries?hl=zh-tw)」。
* **檢視畫面。**檢視表是邏輯資料表，不會儲存資料，因此您無法對檢視表進行分區或分群。不過，如果對檢視表或檢視表定義的查詢，是依分區或分群資料欄篩選，則對檢視表執行的查詢仍可受益於基礎資料表的分區和分群。
* **materialized view。**materialized view 會將預先運算的結果儲存在 BigQuery 儲存空間，因此您可以將其分群及分區，以便與分區基礎資料表保持一致。如果 BigLake 資料表已啟用中繼資料快取，則無法對其建立分區 materialized view，但如果 Iceberg 外部資料表已分區，則可建立分區相符的 materialized view。詳情請參閱「[建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)」。

## 資料表限制

BigQuery 資料表有以下限制：

* 各資料集中的資料表名稱不得重複。
* 匯出 BigQuery 資料表資料時，唯一支援的目的地是 Cloud Storage。
* 使用 API 呼叫時，如果資料集中的資料表數量接近 50,000 個，列舉效能就會降低。
* Google Cloud 控制台最多可顯示每個資料集的 50,000 個資料表。

如要瞭解分區資料表、分群資料表和外部資料表的限制，請參閱下列文章：

* [分區資料表的限制](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw#limitations)
* [分群資料表限制](https://docs.cloud.google.com/bigquery/docs/clustered-tables?hl=zh-tw#limitations)
* [BigLake 資料表限制](https://docs.cloud.google.com/bigquery/docs/biglake-intro?hl=zh-tw#limitations)
* [物件資料表限制](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw#limitations)
* [外部資料表限制](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw#limitations)

## 資料表配額

配額和限制適用於可對資料表執行的不同類型工作，包括下列配額：

* [將資料載入資料表](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#load_jobs) (載入工作)
* [從資料表匯出資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#export_jobs) (擷取工作)
* [查詢資料表資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#query_jobs) (查詢工作)
* [複製資料表](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#copy_jobs) (複製工作)

如要進一步瞭解所有配額和限制，請參閱「[配額與限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)」。

如要進一步瞭解如何排解配額問題，請參閱「[排解配額和限制錯誤](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas?hl=zh-tw)」。

下列配額錯誤僅適用於資料表：

* [資料表匯入或查詢附加配額錯誤](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas?hl=zh-tw#ts-table-import-quota)
* [Too many DML statements outstanding against table](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas?hl=zh-tw#ts-too-many-dml-statements-against-table-quota)

## 資料表價格

您在 BigQuery 中建立及使用資料表時，系統會根據儲存在資料表和分區中的資料量，以及您對資料表資料執行的查詢量計算費用：

* 如要瞭解儲存空間定價，請參閱「[儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。
* 如要瞭解查詢定價，請參閱「[查詢定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#analysis_pricing_models)」。

許多資料表作業都是免費的，包括載入、複製及匯出資料。
雖然這些作業免費，但仍須遵守 BigQuery 的[配額和限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)。如要瞭解所有免費作業，請參閱定價頁面的「[免費作業](https://cloud.google.com/bigquery/pricing?hl=zh-tw#free)」一節。

## 資料表安全性

如要控管 BigQuery 資料表的存取權，請參閱「[使用 IAM 控管資源存取權](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)」。

## 後續步驟

* 瞭解如何[建立及使用資料表](https://docs.cloud.google.com/bigquery/docs/tables?hl=zh-tw)。
* 瞭解如何[管理表格](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw)。
* 瞭解如何[修改資料表結構定義](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas?hl=zh-tw)。
* 瞭解如何[使用表格資料](https://docs.cloud.google.com/bigquery/docs/managing-table-data?hl=zh-tw)。
* 進一步瞭解[分區資料表](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw)和[分群資料表](https://docs.cloud.google.com/bigquery/docs/clustered-tables?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]