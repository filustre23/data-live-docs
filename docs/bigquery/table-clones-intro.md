Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 資料表副本簡介

本文概略介紹 BigQuery 的資料表副本。適用於熟悉 [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw) 和 BigQuery [資料表](https://docs.cloud.google.com/bigquery/docs/tables-intro?hl=zh-tw)的使用者。

*資料表副本*是另一個資料表 (稱為*基礎資料表*) 的輕量可寫入副本。您只需支付資料表副本中與基礎資料表不同的資料儲存費用，因此一開始不會產生資料表副本的儲存費用。除了儲存空間的計費模式，以及基礎資料表的一些額外中繼資料之外，資料表副本與標準資料表類似，您可以查詢、複製、刪除等。

資料表副本的常見用途包括：

* 建立正式版資料表的副本，用於開發和測試。
* 為使用者建立沙箱，讓他們自行生成數據分析和資料操作，而不必實際複製所有正式環境資料。只有變更的資料會計費。

建立資料表副本後，該副本會獨立於基礎資料表。對基礎資料表或資料表副本所做的任何變更，都不會反映在另一方。

如果您需要唯讀、輕量的資料表副本，建議使用[資料表快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-intro?hl=zh-tw)。

## 資料表副本中繼資料

資料表副本的中繼資料與標準資料表相同，但會加上下列資訊：

* 資料表副本基礎資料表的專案、資料集和名稱。
* 資料表副本作業的時間。如果使用[時間旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)功能建立資料表副本，則此為時間旅行時間戳記。

詳情請參閱「[INFORMATION\_SCHEMA.TABLES](https://docs.cloud.google.com/bigquery/docs/information-schema-tables?hl=zh-tw)」。

## 資料表副本作業

一般來說，資料表副本的使用方式與[標準資料表](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw)相同，包括下列作業：

* 查詢
* 存取控管
* 取得中繼資料
* 分區與分群
* 使用結構定義
* 刪除中

不過，建立資料表副本的方式與建立標準資料表不同。詳情請參閱「[建立資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-create?hl=zh-tw)」。

## 儲存費用

資料表副本會產生[儲存費用](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)，但 BigQuery 只會針對資料表副本中尚未向其他資料表收費的資料收取費用：

* 建立資料表副本時，一開始不會產生儲存費用。
* 如果在資料表副本中新增或變更資料，則須支付新增或更新資料的儲存費用。
* 複製資料表時，複製版本的儲存空間類型與來源資料的儲存空間類型相同。舉例來說，如果您複製歸類為使用中儲存空間的資料表，則複製資料表的儲存空間類型會是使用中。同樣地，如果基礎資料表歸類為長期儲存空間，則複製資料表的儲存空間類型也會是長期。
* 如果刪除資料表副本中的資料，則不需支付刪除資料的儲存費用。
* 如果基礎資料表中的資料遭到變更或刪除，且資料表副本中也存在該資料，則您必須支付資料表副本儲存空間費用，用於儲存變更或刪除的資料。如果有多個複製項目包含變更或刪除的資料，則只有最舊的複製項目會產生儲存空間費用。
* 如果在建立資料表副本後，有資料新增至基礎資料表，則您不需支付資料表副本中該資料的儲存費用，但需支付基礎資料表中該資料的儲存費用。

下圖顯示基礎資料表和資料表副本的儲存費用差異：

資料表副本計費範例

**注意：**

* 由於 BigQuery 儲存空間是以資料欄為基礎，因此基礎資料表中的資料只要有微幅變更，資料表複製版本的儲存費用就可能大幅增加。
* 對基礎資料表進行某些變更，可能會導致系統向您收取資料表副本的完整儲存空間費用。舉例來說，如果您使用[分群](https://docs.cloud.google.com/bigquery/docs/manage-clustered-tables?hl=zh-tw#modifying-cluster-spec)修改基礎資料表，可能會導致自動重新分群。由於重新分群可能會重寫基礎資料表的儲存區塊，因此基礎資料表的儲存空間與其複製版本的儲存空間不再相同。這會導致基礎資料表最舊的複製版本，按照修改後分區的完整儲存空間用量計費。
* 分區有助於降低資料表副本的儲存空間費用。一般來說，BigQuery 只會複製分區內修改過的資料，而非整個資料表副本。

詳情請參閱「[BigQuery 儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。

## 限制

* 您可以在同一專案中的資料集之間，以及不同專案中的資料集之間複製資料表。不過，資料表副本的目的地資料集必須與要複製的資料表位於相同[區域](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)，且屬於相同[組織](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization?hl=zh-tw)。舉例來說，您無法將歐盟資料集中的資料表複製到美國資料集。您也無法將具有[外鍵限制](https://docs.cloud.google.com/bigquery/docs/primary-foreign-keys?hl=zh-tw#limitations)的資料表複製到其他專案。
* 您無法建立資料表資料的副本，因為該資料的時間早於資料表資料集的[時間旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)視窗。
* 您無法建立[檢視表](https://docs.cloud.google.com/bigquery/docs/views-intro?hl=zh-tw)或 [materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw) 的複製版本。
* 您無法建立[外部資料表](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)的複製版本。
* 如果複製的資料表在寫入最佳化儲存空間 ([最近串流資料列的串流緩衝區](https://docs.cloud.google.com/bigquery/docs/streaming-data-into-bigquery?hl=zh-tw#dataavailability)) 中有資料，則寫入最佳化儲存空間中的資料不會包含在資料表副本中。
* 如果您複製的資料表在[時間旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)中有資料，則時間旅行中的資料不會包含在資料表副本中。
* 在「Explorer」窗格中，資料表副本與標準資料表無法區分。不過，您可以[查看資料表詳細資料](https://docs.cloud.google.com/bigquery/docs/tables?hl=zh-tw#get_table_information_using_information_schema)，區分資料表副本和標準資料表。資料表副本詳細資料包含「Base Table Info」(基礎資料表資訊) 區段，標準資料表則沒有。
* 您無法使用複製作業將資料附加至現有資料表。舉例來說，您無法在同一個 [`bq cp`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_cp) 指令中，同時使用旗標設定 `--append_table=true` 和 `--clone=true`。如要在複製資料表時附加資料，請改用複製作業。
* 建立資料表副本時，名稱必須遵守與建立資料表相同的[命名規則](https://docs.cloud.google.com/bigquery/docs/tables?hl=zh-tw#table_naming)。
* 建立資料表副本時，須遵守 BigQuery 對複製工作的[限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#copy_jobs)。
* 由於基礎儲存空間是動態管理，BigQuery 建立資料表副本所需的時間可能會因執行作業而有顯著差異。

## 配額與限制

資料表副本與標準資料表適用相同的配額和限制。詳情請參閱「[資料表配額和限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#table_limits)」。此外，資料表副本也適用[資料表副本限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#table_clones)。

## 後續步驟

* [建立資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-create?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]