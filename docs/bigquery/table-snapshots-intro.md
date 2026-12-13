Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 資料表快照簡介

本文將介紹 BigQuery 資料表快照。這是一系列文件的第一篇，說明如何使用 BigQuery 資料表快照，包括如何建立、還原、更新、取得相關資訊及查詢資料表快照。這組文件適用於熟悉 [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw) 和 BigQuery [資料表](https://docs.cloud.google.com/bigquery/docs/tables-intro?hl=zh-tw)的使用者。

## 資料表快照

BigQuery 資料表快照會保留資料表 (稱為「基礎資料表」) 在特定時間點的內容。您可以儲存目前資料表的快照，也可以針對過去七天內的任一時間點建立資料表的快照。資料表快照可以設定到期時間。在資料表快照建立後，如果經過設定的時間，BigQuery 就會刪除資料表快照。您可以像查詢標準資料表一樣，查詢資料表快照。資料表快照為唯讀，但您可以從資料表快照建立 (*還原*) 標準資料表，然後修改還原的資料表。

使用資料表快照的好處包括：

* **保留記錄超過七天。**使用 BigQuery [時光旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)功能，您只能存取七天前或更近期的資料表資料。有了資料表快照，您就能無限期保留特定時間點的資料表資料。
* **盡可能降低儲存空間成本。**BigQuery 只會儲存快照和基礎資料表之間不同的位元組，因此資料表快照使用的儲存空間通常比資料表的完整副本少。

如需可變動的輕量資料表副本，建議使用[資料表副本](https://docs.cloud.google.com/bigquery/docs/table-clones-intro?hl=zh-tw)。

## 資料表快照的存取控管

資料表快照的存取控管與資料表的存取控管類似。詳情請參閱「[使用 IAM 控管資源存取權](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)」。

## 查詢資料表快照

查詢資料表快照資料的方式，與查詢其他類型的 BigQuery 資料表相同。詳情請參閱「[查詢 BigQuery 資料](https://docs.cloud.google.com/bigquery/docs/query-overview?hl=zh-tw)」。

## 儲存費用

資料表快照會產生[儲存費用](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)，但 BigQuery 只會針對尚未向其他資料表收費的資料表快照資料收費：

* 建立資料表快照時，一開始不會產生資料表快照的儲存費用。
* 如果在建立資料表快照後，有新資料新增至基礎資料表，您就不必支付資料表快照中該資料的儲存費用。
* 建立快照時，快照的儲存空間類型與來源資料的儲存空間類型相同。舉例來說，如果您為分類為使用中儲存空間的資料表建立快照，則該快照的儲存空間類型為使用中。同樣地，如果基礎資料表歸類為長期儲存空間，則快照的儲存空間類型為長期。
* 如果基礎資料表中的資料有所變更或刪除，且資料表快照中也存在該資料，則會產生下列費用：

  + 系統會根據已變更或刪除資料的資料表快照儲存空間計費。
  + 如果基礎資料表是以實體儲存空間計費，則不會產生時光旅行和安全防護費用。刪除快照後，系統會收取時光旅行和防故障功能的費用。
  + 如果有多個快照包含變更或刪除的資料，您只需支付最舊快照使用的儲存空間費用。
* 在同一區域內，或從某個區域/多區域複製資料表快照或複製資料表至其他區域時，系統會建立資料表的完整副本。這會產生額外的[儲存空間費用](https://cloud.google.com/bigquery/pricing?hl=zh-tw)。

下圖顯示基礎資料表和資料表快照儲存空間費用的差異：

**注意：**

* 由於 BigQuery 儲存空間是以資料欄為基礎，因此基礎資料表中的資料只要有微幅變更，資料表快照的儲存費用就會大幅增加。
* 對基礎資料表進行某些變更，可能會導致系統向您收取資料表快照的完整儲存空間費用。舉例來說，如果您使用[分群](https://docs.cloud.google.com/bigquery/docs/manage-clustered-tables?hl=zh-tw#modifying-cluster-spec)修改基礎資料表，可能會導致自動重新分群。由於重新分群可能會重寫基礎資料表的儲存區塊，因此基礎資料表的儲存空間與快照的儲存空間不再相同。這可能會導致基礎資料表最舊的快照，產生高達修改後分區完整儲存空間量的費用。
* 分區有助於降低資料表快照的儲存費用。一般來說，BigQuery 只會複製分區中修改過的資料，而非整個資料表快照。

詳情請參閱「[BigQuery 儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。

## 限制

* 資料表快照必須與基礎資料表位於相同的[區域](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)和[組織](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization?hl=zh-tw)。如果您選取其他區域的資料集，BigQuery 會在該區域的目標資料集中建立資料表副本。
* 如果基礎資料表有[外鍵限制](https://docs.cloud.google.com/bigquery/docs/primary-foreign-keys?hl=zh-tw#limitations)，您就無法在其他專案中建立資料表快照。
* 資料表快照為唯讀，除非您從快照建立標準資料表，然後更新資料，否則無法更新資料表快照中的資料。您只能更新資料表快照的中繼資料，例如說明、到期日和存取權政策。
* 由於[時間旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)有七天的限制，您只能擷取資料表在七天內或更近期的資料快照。
* 您無法建立檢視表或 materialized view 的快照。
* 您無法建立[外部資料表](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)的快照。
* 建立資料表快照時，無法覆寫現有資料表或資料表快照。
* 如果資料表在[寫入最佳化儲存空間 (串流緩衝區)](https://docs.cloud.google.com/bigquery/docs/write-api-rest?hl=zh-tw#dataavailability) 中有資料，則對該資料表建立快照時，寫入最佳化儲存空間中的資料不會包含在資料表快照中。
* 如果您為[時間旅行](https://docs.cloud.google.com/bigquery/docs/time-travel?hl=zh-tw)中含有資料的資料表建立快照，時間旅行中的資料不會包含在資料表快照中。
* 如果為已設定[分區到期時間](https://docs.cloud.google.com/bigquery/docs/managing-partitioned-tables?hl=zh-tw#partition-expiration)的分區資料表建立快照，快照不會保留分區到期時間資訊。快照資料表會改用目的地資料集的預設分區到期時間。如要保留分區到期資訊，請改為[複製資料表](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw#copy-table)。

## 配額與限制

如要瞭解資料表快照適用的配額和限制，請參閱「[資料表快照配額和限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#table_snapshots)」。

## 後續步驟

* [建立資料表快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-create?hl=zh-tw)。
* [還原資料表快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-restore?hl=zh-tw)。
* [更新資料表快照的說明、到期日或存取權政策](https://docs.cloud.google.com/bigquery/docs/table-snapshots-update?hl=zh-tw)。
* [使用執行排定查詢的服務帳戶，建立資料表的每月快照](https://docs.cloud.google.com/bigquery/docs/table-snapshots-scheduled?hl=zh-tw)。
* [在資料集層級自動建立快照](https://github.com/GoogleCloudPlatform/bigquery-utils/tree/master/tools/cloud_functions/bq_table_snapshots)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]