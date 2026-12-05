Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 最佳化儲存空間，提高查詢效能

您可以最佳化 BigQuery 儲存空間，提升查詢效能，並減少查詢掃描的資料量，[以最具成本效益的方式儲存資料](https://docs.cloud.google.com/bigquery/docs/best-practices-costs?hl=zh-tw#control-storage-cost)。採用儲存空間最佳做法 (例如分群、分區、設定到期政策，以及匯總長期資料)，即可最佳化使用 BigQuery 儲存空間的資料表和外部資料表。

## 儲存格式和監控

BigQuery 會以資料欄格式儲存資料。資料欄導向資料庫經過最佳化，適合用於匯總大量記錄資料的分析工作負載。由於資料欄通常比資料列有更多備援，因此這項特性可讓您使用執行長度編碼等技術，大幅壓縮資料。如要進一步瞭解 BigQuery 如何儲存資料，請參閱「[BigQuery 儲存空間總覽](https://docs.cloud.google.com/bigquery/docs/storage_overview?hl=zh-tw)」。最佳化 BigQuery 儲存空間可提升[查詢效能](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute?hl=zh-tw)並[控管成本](https://docs.cloud.google.com/bigquery/docs/best-practices-costs?hl=zh-tw)。

BigQuery 會提供資源儲存空間用量的詳細資料。如要查看資料表儲存空間中繼資料，請查詢下列 `INFORMATION_SCHEMA` 檢視表：

* [`INFORMATION_SCHEMA.TABLE_STORAGE`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage?hl=zh-tw)
* [`INFORMATION_SCHEMA.TABLE_STORAGE_BY_ORGANIZATION`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage-by-organization?hl=zh-tw)
* [`INFORMATION_SCHEMA.TABLE_STORAGE_USAGE_TIMELINE`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage-usage?hl=zh-tw)
* [`INFORMATION_SCHEMA.TABLE_STORAGE_USAGE_TIMELINE_BY_ORGANIZATION`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage-usage-by-organization?hl=zh-tw)

## 分群資料表資料

**最佳做法：**建立分群資料表。

如要針對查詢最佳化儲存空間，請先將資料表資料分群。將常用資料欄分群，可減少查詢掃描的資料總量。如要瞭解如何建立叢集，請參閱「[建立及使用分群資料表](https://docs.cloud.google.com/bigquery/docs/creating-clustered-tables?hl=zh-tw)」。

## 分區資料表資料

**最佳做法：**將大型資料表分割成多個分區。

您可以透過分區，依據一組定義的資料欄特徵 (例如整數欄、時間單位欄或擷取時間) 將資料分組及排序。分區可減少查詢讀取的位元組數，進而提升查詢效能並控管費用。

如要進一步瞭解分區，請參閱「[分區資料表簡介](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw)」。

## 使用資料表和分區到期設定

**最佳做法：**如要最佳化儲存空間，請設定[資料集](https://docs.cloud.google.com/bigquery/docs/updating-datasets?hl=zh-tw#table-expiration)、[資料表](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw#updating_a_tables_expiration_time)和[分區資料表](https://docs.cloud.google.com/bigquery/docs/managing-partitioned-tables?hl=zh-tw#partition-expiration)的預設到期設定。

您可以為資料集當中新建立的資料表設定預設資料表到期時間，藉此控管儲存空間費用並為儲存空間進行最佳化處理。資料表到期後，系統會刪除資料表和其中包含的所有資料。如果在建立資料集時設定這項屬性，則在資料集中建立的任何資料表都會在到期後刪除。如果在建立資料集後設定屬性，則只有新資料表會在到期後刪除。

舉例來說，如果將預設資料表到期時間設為七天，系統會在一週後自動刪除舊資料。

如果您只需要存取近期資料，這個選項就可以派上用場。如果您正在實驗資料，且不需要保留資料，這項功能也很有用。

如果您的資料表是按日期分區，則各分區都會套用資料集的預設資料表到期時間。您也可以使用 bq 指令列工具中的 `time_partitioning_expiration` 旗標，或 API 中的 `expirationMs` 設定，控管分區到期時間。分區到期後，分區中的資料會遭到刪除，但分區資料表不會遭到捨棄，即使資料表為空白也一樣。

舉例來說，下列指令會在三天後將分區設為過期：

```
bq mk \
--time_partitioning_type=DAY \
--time_partitioning_expiration=259200 \
project_id:dataset.table
```

## 匯總長期資料

**最佳做法：**判斷是否需要長期儲存資料列層級資料，如果不需要，則只長期儲存匯總資料。

在許多情況下，交易或資料列層級資料中包含的詳細資料在短期內很有用，但長期來看較少參考。在這種情況下，您可以建立匯總查詢，計算並儲存與這類資料相關聯的指標，然後使用資料表或分區到期功能，系統性地移除資料列層級資料。這樣可以降低儲存費用，同時保留指標供長期使用。

## 後續步驟

* 瞭解如何[最佳化成本](https://docs.cloud.google.com/bigquery/docs/best-practices-costs?hl=zh-tw)。
* 瞭解如何[最佳化查詢](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute?hl=zh-tw)。
* 瞭解如何[最佳化函式](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-functions?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]