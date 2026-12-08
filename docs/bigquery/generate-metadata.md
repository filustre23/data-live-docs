Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 產生翻譯和評估的中繼資料

BigQuery 遷移擷取器工具可讓您從現有資料倉儲擷取中繼資料和查詢記錄檔，以便評估工作負載並遷移至 BigQuery。中繼資料檔案會說明來源系統中的 SQL 物件。

BigQuery 遷移服務會使用這項中繼資料，提高將 SQL 指令碼翻譯成 GoogleSQL 的準確度。此外，BigQuery 遷移作業評估會分析中繼資料和查詢記錄檔，協助您評估現有資料倉儲，並估算遷移至 BigQuery 的工作量。

## 總覽

您可以使用遷移擷取器工具，從要遷移至 BigQuery 的資料庫平台擷取中繼資料資訊。雖然翻譯作業不一定要使用遷移擷取器工具，但 BigQuery 遷移作業評估必須使用這項工具，因此強烈建議您在所有遷移工作中使用這項工具。

詳情請參閱「[建立中繼資料檔案](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw#create_metadata_files)」。

您可以使用遷移擷取器工具，從下列資料庫平台擷取中繼資料：

* Teradata 15 以上版本，以及地端部署 Teradata VantageCore
* Amazon Redshift
* Apache Hive
* Apache Impala
* Apache Spark
* Databricks Unity Catalog 和 Databricks 舊版 Apache Hive metastore
* Azure Synapse
* Greenplum
* SQL Server
* IBM Netezza
* Oracle
* PostgreSQL
* Snowflake
* Trino 或 PrestoSQL
* Vertica
* BigQuery

您也可以從大多數的資料庫擷取查詢記錄。

遷移擷取器工具會查詢系統資料表，收集與使用者和系統資料庫相關的資料定義語言 (DDL) 陳述式。不會查詢使用者資料庫的內容。這項工具會將系統資料表的中繼資料資訊儲存為 CSV 檔案，並壓縮成單一 ZIP 封存檔，然後將封存檔寫入 `--output` 目標 (Cloud Storage URI 或本機路徑)，以便翻譯或評估。

使用查詢記錄選項時，遷移擷取器工具會查詢系統資料表，找出與使用者和系統資料庫相關的 DDL 陳述式和查詢記錄。遷移擷取器工具的輸出內容會以 CSV 或 YAML 格式儲存，壓縮成 ZIP 封存檔，並寫入 `--output`。系統絕不會查詢使用者資料庫的內容。

您可以在 Windows、macOS 和 Linux 本機執行擷取指令，也可以在雲端中的臨時 Compute Engine VM 執行個體上執行。

如果您選擇不使用遷移擷取器工具進行翻譯，可以手動提供中繼資料檔案，方法是將來源系統中 SQL 物件的資料定義語言 (DDL) 陳述式，收集到個別的文字檔案中。

如要使用 BigQuery 遷移作業評估功能進行遷移作業評估，您必須提供使用工具擷取的中繼資料和查詢記錄。

## 法規遵循規定

`bqms` 元件會根據 [Apache 2.0 授權](https://github.com/google/dwh-migration-tools/blob/main/LICENSE)，封裝已編譯的擷取器二進位檔。為符合法規遵循要求，您可以稽核 [`dwh-migration-tools` GitHub 存放區](https://github.com/google/dwh-migration-tools/tree/main/dumper)中遷移擷取工具的原始碼，並編譯自己的二進位檔。

## 必要條件

### 安裝 Java

如要在本機電腦 (`--run-mode=local`) 上執行擷取指令，請安裝 Java 11 以上版本，並將其新增至 `PATH`。建議您使用最新版本的 Java，您可以從 [Java 下載](https://www.oracle.com/java/technologies/downloads/)頁面下載並安裝。

### 必要的角色

您指定用於連線至來源系統的使用者帳戶，必須具備從該系統讀取中繼資料的權限。確認這個帳戶具備適當的角色成員資格，可查詢平台可用的中繼資料資源。舉例來說，`INFORMATION_SCHEMA` 是多個平台通用的中繼資料資源。

在本機模式 (`--run-mode=local`) 下將輸出內容寫入 Cloud Storage bucket (`gs://BUCKET/PATH`) 時，bucket 必須屬於您的專案 (或指定的 `--expected-owner` 專案)，且必須禁止公開存取。將下列 Cloud Storage 角色授予您的帳戶：

* 專案 (或 `--expected-owner` 專案) 的 [Storage bucket 檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.bucketViewer) (`roles/storage.bucketViewer`)
* 值區的 [Storage 物件使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.objectUser) (`roles/storage.objectUser`) (或 [Storage 物件建立者](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.objectCreator) `roles/storage.objectCreator`，如果只寫入新的物件路徑)
* 值區的 [Storage 管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.admin) (`roles/storage.admin`)，除非值區強制執行[公開存取防護](https://docs.cloud.google.com/storage/docs/public-access-prevention?hl=zh-tw)

## 設定中繼資料擷取

如要設定 Google Cloud CLI 來擷取中繼資料和查詢記錄，請按照下列步驟操作：

1. [安裝並初始化 gcloud CLI](https://docs.cloud.google.com/sdk/docs/install?hl=zh-tw)。

   在本機模式 (`--run-mode=local`) 下執行時，如果尚未安裝 `bqms` 元件，gcloud CLI 會在首次使用時自動提示您安裝。如要預先安裝元件 (在自動化環境中執行擷取指令時必須安裝)，請執行 `gcloud components install bqms`。如果您是使用 `apt`、`dnf` 或 `yum` 等 OS 套件管理工具安裝 gcloud CLI，請改為安裝 `google-cloud-cli-bqms` 套件。
2. 如要在本機模式 (`--run-mode=local`) 執行時，直接將輸出內容寫入 Cloud Storage (`--output=gs://BUCKET/PATH`)，請設定應用程式預設憑證：

   ```
   gcloud auth application-default login
   ```

## 擷取中繼資料和查詢記錄

您可以使用下列 gcloud CLI 指令，擷取中繼資料和查詢記錄：

* 如要擷取中繼資料，請執行 [`gcloud alpha bq migration metadata extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/metadata/extract?hl=zh-tw) 指令：

  ```
  gcloud alpha bq migration metadata extract \
      --connector=CONNECTOR \
      --output=gs://BUCKET/PATH \
      -- \
      EXTRACTOR_ARGS
  ```

  更改下列內容：

  + `CONNECTOR`：來源平台的中繼資料連接器，例如 `teradata`、`redshift` 或 `snowflake`。
  + `BUCKET`：要儲存輸出 ZIP 檔案的 Cloud Storage bucket 名稱。
  + `PATH`：bucket 中輸出 ZIP 檔案的路徑，例如 `metadata.zip`。
  + `EXTRACTOR_ARGS`：來源平台的擷取器旗標，例如 `--host` 和 `--user`。
* 如要擷取查詢記錄，請執行 [`gcloud alpha bq migration query-logs extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract?hl=zh-tw) 指令：

  ```
  gcloud alpha bq migration query-logs extract \
      --connector=LOGS_CONNECTOR \
      --output=gs://BUCKET/PATH \
      -- \
      EXTRACTOR_ARGS
  ```

  更改下列內容：

  + `LOGS_CONNECTOR`：來源平台的查詢記錄連接器，例如 `teradata-logs` 或 `redshift-raw-logs`。
  + `BUCKET`：要儲存輸出 ZIP 檔案的 Cloud Storage bucket 名稱。
  + `PATH`：bucket 中輸出 ZIP 檔案的路徑，例如 `query-logs.zip`。
  + `EXTRACTOR_ARGS`：來源平台的擷取器旗標，例如 `--host` 和 `--user`。

在 `--` 分隔符號前傳遞 `--connector`、`--output` 和任何執行模式旗標，並在 `--` 後傳遞所有連接器專屬的擷取器旗標。

### 執行模式

您可以設定 `--run-mode`，在本機模式或雲端模式中執行遷移擷取工具：

* 本機模式 (`--run-mode=local`，預設)：在本機電腦上執行遷移擷取器工具，並將輸出封存寫入 `--output`，可以是 Cloud Storage URI (`gs://BUCKET/PATH`) 或本機檔案或目錄路徑。如要傳遞其他 JVM 選項 (例如堆積大小 (`-Xmx`))，請設定 `JAVA_OPTS` 環境變數。
* 雲端模式 (`--run-mode=cloud`)：在專案的臨時 Compute Engine VM 執行個體上執行擷取作業，並將輸出封存檔寫入 Cloud Storage。由於 VM 無法提示輸入，請在 `--` 後方加入連線憑證，例如 `--password`：

  ```
  gcloud alpha bq migration metadata extract \
    --connector=CONNECTOR \
    --output=gs://BUCKET/PATH \
    --run-mode=cloud \
    -- \
    EXTRACTOR_ARGS
  ```

  如要瞭解 VM 可用區、網路和服務帳戶旗標，請參閱 [`gcloud alpha bq migration metadata extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/metadata/extract?hl=zh-tw) 和 [`gcloud alpha bq migration query-logs extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract?hl=zh-tw) 參考文件。

**提示：**在 Windows PowerShell 中，請用雙引號括住 `-D` 旗標，例如 `"-Dteradata-logs.utility-logs-table=historicdb.ArchivedUtilityLogs"`。

### JDBC 驅動程式

在預設的本機模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時，自動從 Maven Central 下載必要的 JDBC 驅動程式、驗證其 SHA-256 核對和，並將其快取在本機的 `~/.cache/google-cloud-bqms/drivers/` (或 `$XDG_CACHE_HOME/google-cloud-bqms/drivers/`)，用於下列連接器及其 `-logs` 或 `-stats` 變體。自動下載功能僅適用於`--run-mode=local`：

* `postgresql` 和 `greenplum` (PostgreSQL JDBC 驅動程式)
* `snowflake` (Snowflake JDBC 驅動程式)
* `redshift` (Amazon Redshift JDBC 驅動程式，用於使用者名稱或密碼驗證)
* `oracle` (Oracle `ojdbc11` JDBC 驅動程式)
* `mysql` (MySQL Connector/J)
* `sqlserver` (Microsoft SQL Server JDBC 驅動程式)

如要覆寫自動下載的驅動程式，或在離線或實體隔離環境中執行，請按照下列步驟操作：

1. 請在 `--` 後方使用 `--driver PATH` 指定驅動程式的路徑，或將驅動程式 JAR 檔案放在 `./drivers/`、`<sdk_root>/platform/bqms/drivers/` 或 `BQMS_DRIVER_DIR` 環境變數指定的目錄中。任何明確提供的 `--driver` 路徑或本機驅動程式 JAR，都會優先於自動 Maven Central 下載。
2. 如要在實體隔離環境中完全停用自動網路下載，請設定 `BQMS_AUTO_DOWNLOAD_DRIVERS=false`，或將 `BQMS_MAVEN_MIRROR` 設為指向內部 Maven 存放區鏡像。

如果資料倉儲需要使用者提供專屬 JDBC 驅動程式，例如 **Teradata**、**IBM Netezza** 和 **Vertica**，請下載供應商驅動程式 JAR，並在 `--` 後面使用 `--driver` 指定其路徑。

`hiveql` 連接器會透過 Thrift 直接連線至 Apache Hive metastore，不需要 JDBC 驅動程式即可擷取中繼資料 (如要驗證遷移作業，請透過 JDBC 連線，並參閱[支援的資料倉儲](https://docs.cloud.google.com/bigquery/docs/migration/migration-validation?hl=zh-tw#supported-data-warehouses)，瞭解使用者提供的 Hive JDBC 驅動程式需求)。`databricks` 連接器不需要 JDBC 驅動程式，即可擷取 Unity Catalog。在本機模式下使用 `--warehouse` 擷取舊版 `hive_metastore` 中繼資料時，系統會自動下載 `com.databricks:databricks-jdbc` (在離線環境中從 `drivers/` 或 `BQMS_DRIVER_DIR` 解析，或透過設定 `-Ddatabricks.metadata.warehouse-transport=external-links` 略過)。

請按照下列操作說明，瞭解如何執行來源平台的遷移擷取工具。

### Teradata

**注意：**遷移評估支援 Teradata 15 以上版本，且僅支援地端部署版本的 Teradata VantageCore。不支援 Teradata VantageCloud。

如要將遷移擷取器工具連結至 Teradata，請前往 Teradata 的[下載頁面](https://downloads.teradata.com/download/connectivity/jdbc-driver)，下載 Teradata JDBC 驅動程式。

下表說明使用遷移擷取器工具擷取 Teradata 中繼資料和查詢記錄時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--assessment` |  | 在產生資料庫記錄或擷取中繼資料時，開啟評估模式。如要擷取中繼資料，遷移擷取器工具會產生 BigQuery 遷移作業評估所需的中繼資料統計資料。如果是查詢記錄，則會擷取額外資料欄，用於 BigQuery 遷移作業評估。 | 執行評估時必須提供，翻譯時則不必。 |
| `--connector` |  | 要使用的連接器名稱，在本例中，`teradata` 代表中繼資料，`teradata-logs` 代表查詢記錄。 | 是 |
| `--database` |  | 要擷取的資料庫清單，以半形逗號分隔。視 Teradata 伺服器設定而定，資料庫名稱可能區分大小寫。  如果這個旗標與 `teradata` 連接器搭配使用，遷移擷取工具會依據提供的資料庫清單，篩選中繼資料資料表和檢視表。`DatabasesV` 和 `RoleMembersV` 檢視表是例外狀況，遷移擷取工具會從這些檢視表擷取資料庫和使用者，不會依資料庫名稱篩選。  這個旗標不會與 `teradata-logs` 連接器搭配使用。系統一律會擷取所有資料庫的查詢記錄。 | 否 |
| `--driver` |  | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 是 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 如未指定，遷移擷取工具會使用安全提示要求提供。 |
| `--port` | 1025 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |
| `--query-log-alternates` |  | 僅適用於 `teradata-logs` 連接器。  如要從其他位置擷取查詢記錄，建議您改用 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標。  根據預設，系統會從 `dbc.DBQLogTbl` 和 `dbc.DBQLSQLTbl` 資料表擷取查詢記錄。如果使用 `--assessment` 旗標，系統會從檢視表 `dbc.QryLogV` 和資料表 `dbc.DBQLSQLTbl` 擷取查詢記錄。如需從其他位置擷取查詢記錄，可以使用 `--query-log-alternates` 旗標指定資料表或檢視表的完整名稱。第一個參數會參照 `dbc.DBQLogTbl` 資料表的替代項目，第二個參數則會參照 `dbc.DBQLSQLTbl` 資料表的替代項目。這兩個參數都是必要參數。   如果兩個資料表都有 `DATE` 類型的索引資料欄，可以使用 `-Dteradata-logs.log-date-column` 旗標來提高擷取效能。  範例： `--query-log-alternates historicdb.ArchivedQryLogV,historicdb.ArchivedDBQLSqlTbl` | 否 |
| `-Dteradata.tmode` |  | 連線的交易模式。支援的值如下：   * `ANSI`：ANSI 模式。這是預設模式 (如未指定旗標) * `TERA`：Teradata 交易模式 (BTET) * `DEFAULT`：使用資料庫伺服器上設定的預設交易模式 * `NONE`：未設定連線模式   範例 (Bash)：  `-Dteradata.tmode=TERA`  範例 (Windows PowerShell)：  `"-Dteradata.tmode=TERA"` | 否 |
| `-Dteradata-logs.log-date-column` |  | 僅適用於 `teradata-logs` 連接器。  如要提升 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標指定資料表的彙整效能，您可以在 `JOIN` 條件中加入 `DATE` 類型的額外資料欄。這個資料欄必須在兩個資料表中定義，且必須是分區主索引的一部分。  範例 (Bash)：  `-Dteradata-logs.log-date-column=ArchiveLogDate`  範例 (Windows PowerShell)：  `"-Dteradata-logs.log-date-column=ArchiveLogDate"` | 否 |
| `-Dteradata-logs.query-logs-table` |  | 僅適用於 `teradata-logs` 連接器。  根據預設，系統會從 `dbc.DBQLogTbl` 資料表擷取查詢記錄。如果使用 `--assessment` 旗標，系統會從檢視表 `dbc.QryLogV` 擷取查詢記錄。如需從其他位置擷取查詢記錄，可以使用這個旗標指定資料表或檢視表的完整名稱。  請參閱 `-Dteradata-logs.log-date-column` 標記，瞭解如何提升擷取效能。  範例 (Bash)：  `-Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV`  範例 (Windows PowerShell)：  `"-Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV"` | 否 |
| `-Dteradata-logs.sql-logs-table` |  | 僅適用於 `teradata-logs` 連接器。  根據預設，系統會從 `dbc.DBQLSqlTbl` 資料表擷取含有 SQL 文字的查詢記錄。如需從其他位置擷取，可以使用這個旗標指定資料表或檢視表的完整名稱。  請參閱 `-Dteradata-logs.log-date-column` 標記，瞭解如何提升擷取效能。  範例 (Bash)：  `-Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl`  範例 (Windows PowerShell)：  `"-Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl"` | 否 |
| `-Dteradata-logs.utility-logs-table` |  | 僅適用於 `teradata-logs` 連接器。  根據預設，公用程式記錄檔會從 `dbc.DBQLUtilityTbl` 資料表擷取。如需從其他位置擷取公用程式記錄，可以使用 `-Dteradata-logs.utility-logs-table` 旗標指定資料表的完整名稱。  範例 (Bash)：  `-Dteradata-logs.utility-logs-table=historicdb.ArchivedUtilityLogs`  範例 (Windows PowerShell)：  `"-Dteradata-logs.utility-logs-table=historicdb.ArchivedUtilityLogs"` | 否 |
| `-Dteradata-logs.res-usage-scpu-table` |  | 僅適用於 `teradata-logs` 連接器。  根據預設，SCPU 資源用量記錄會從 `dbc.ResUsageScpu` 資料表擷取。如需從其他位置擷取這些資料，可以使用 `-Dteradata-logs.res-usage-scpu-table` 旗標指定資料表的完整名稱。  範例 (Bash)：  `-Dteradata-logs.res-usage-scpu-table=historicdb.ArchivedResUsageScpu`  範例 (Windows PowerShell)：  `"-Dteradata-logs.res-usage-scpu-table=historicdb.ArchivedResUsageScpu"` | 否 |
| `-Dteradata-logs.res-usage-spma-table` |  | 僅適用於 `teradata-logs` 連接器。  根據預設，SPMA 資源用量記錄會從 `dbc.ResUsageSpma` 資料表擷取。如需從其他位置擷取這些記錄，可以使用 `-Dteradata-logs.res-usage-spma-table` 旗標指定資料表的完整名稱。  範例 (Bash)：  `-Dteradata-logs.res-usage-spma-table=historicdb.ArchivedResUsageSpma`  範例 (Windows PowerShell)：  `"-Dteradata-logs.res-usage-spma-table=historicdb.ArchivedResUsageSpma"` | 否 |
| `--query-log-start` |  | 要擷取的查詢記錄開始時間 (含此時間)。會截斷小時以後的資料。這個旗標僅適用於 **teradata-logs** 連接器。  範例：`--query-log-start "2023-01-01 14:00:00"` | 否 |
| `--query-log-end` |  | 要擷取的查詢記錄結束時間 (不含)。會截斷小時以後的資料。這個旗標僅適用於 **teradata-logs** 連接器。  範例：`--query-log-end "2023-01-15 22:00:00"` | 否 |
| `-Dteradata.metadata.tablesizev.max-rows` |  | 僅適用於 `teradata` 連接器。  限制從檢視表 `TableSizeV` 擷取的資料列數量。資料列會依 `DatabaseName`、`AccountName` 和 `TableName` 資料欄分組，然後依永久空間大小 (運算式 `SUM(CurrentPerm)`) 遞減排序。接著，系統會擷取指定數量的資料列。  範例 (Bash)：  `-Dteradata.metadata.tablesizev.max-rows=100000`  範例 (Windows PowerShell)：  `"-Dteradata.metadata.tablesizev.max-rows=100000"` | 否 |
| `-Dteradata.metadata.diskspacev.max-rows` |  | 僅適用於 `teradata` 連接器。  限制從檢視表 `DiskSpaceV` 擷取的資料列數量。系統會依永久空間大小 (`CurrentPerm` 欄) 遞減排序資料列，然後擷取指定數量的資料列。  範例 (Bash)：  `-Dteradata.metadata.diskspacev.max-rows=100000`  範例 (Windows PowerShell)：  `"-Dteradata.metadata.diskspacev.max-rows=100000"` | 否 |
| `-Dteradata.metadata.databasesv.users.max-rows` |  | 僅適用於 `teradata` 連接器。  限制從檢視表 `DatabasesV` 擷取代表使用者 (`DBKind='U'`) 的資料列數量。資料列會依「`PermSpace`」欄遞減排序，然後系統會擷取指定數量的資料列。  範例 (Bash)：  `-Dteradata.metadata.databasesv.users.max-rows=100000`  範例 (Windows PowerShell)：  `"-Dteradata.metadata.databasesv.users.max-rows=100000"` | 否 |
| `-Dteradata.metadata.databasesv.dbs.max-rows` |  | 僅適用於 `teradata` 連接器。  限制從檢視表 `DatabasesV` 擷取的資料庫 (`DBKind='D'`) 資料列數量。資料列會依「`PermSpace`」欄遞減排序，然後系統會擷取指定數量的資料列。  範例 (Bash)：  `-Dteradata.metadata.databasesv.dbs.max-rows=100000`  範例 (Windows PowerShell)：  `"-Dteradata.metadata.databasesv.dbs.max-rows=100000"` | 否 |
| `-Dteradata.metadata.max-text-length` |  | 僅適用於 `teradata` 連接器。  從 `TableTextV` 檢視表擷取資料時，文字欄的最大長度。如果文字長度超過定義的限制，就會分割成多列。允許的範圍：5000 到 32000 (含)。  範例 (Bash)：  `-Dteradata.metadata.max-text-length=10000`  範例 (Windows PowerShell)：  `"-Dteradata.metadata.max-text-length=10000"` | 否 |
| `-Dteradata-logs.max-sql-length` |  | 僅適用於 `teradata-logs` 連接器。  `DBQLSqlTbl.SqlTextInfo` 欄的長度上限。 如果查詢文字超過定義的長度上限，就會分割成多個資料列。允許的範圍：5000 到 31000 (含)。  範例 (Bash)：  `-Dteradata-logs.max-sql-length=10000`  範例 (Windows PowerShell)：  `"-Dteradata-logs.max-sql-length=10000"` | 否 |

#### 範例

以下範例說明如何在本機主機上，擷取兩個 Teradata 資料庫的中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=teradata \
    --output=gs://BUCKET/teradata-metadata.zip \
    -- \
    --user USER \
    --password PASSWORD \
    --database DATABASE_1,DATABASE_2 \
    --driver PATH/terajdbc4.jar
```

以下範例說明如何擷取查詢記錄，以便在本機主機上進行評估：

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --assessment \
    --user USER \
    --password PASSWORD \
    --driver PATH/terajdbc4.jar
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `USER`：資料庫連線的使用者名稱。
* `PASSWORD`：資料庫連線的密碼。
* `DATABASE_1` 和 `DATABASE_2`：要擷取的 Teradata 資料庫。
* `PATH`：Teradata JDBC 驅動程式 JAR 檔案的路徑。

#### 由遷移擷取工具擷取的資料表和檢視表

使用 `teradata` 連接器時，系統會擷取下列資料表和檢視表：

* `DBC.ColumnsV`
* `DBC.DatabasesV`
* `DBC.DBCInfo`
* `DBC.FunctionsV`
* `DBC.IndicesV`
* `DBC.PartitioningConstraintsV`
* `DBC.TablesV`
* `DBC.TableTextV`

使用 `teradata` 連接器搭配 `--assessment` 旗標時，系統會擷取下列額外資料表和檢視表：

* `DBC.All_RI_ChildrenV`
* `DBC.All_RI_ParentsV`
* `DBC.AllTempTablesVX`
* `DBC.DiskSpaceV`
* `DBC.RoleMembersV`
* `DBC.StatsV`
* `DBC.TableSizeV`

使用 `teradata-logs` 連接器時，系統會擷取下列資料表和檢視表：

* `DBC.DBQLogTbl` (如果使用 `--assessment` 旗標，則會變更為 `DBC.QryLogV`)
* `DBC.DBQLSqlTbl`

使用 `teradata-logs` 連接器搭配 `--assessment` 旗標時，系統會擷取下列額外資料表和檢視表：

* `DBC.DBQLUtilityTbl`
* `DBC.ResUsageScpu`
* `DBC.ResUsageSpma`

### Redshift

您可以搭配使用下列任一 Amazon Redshift 驗證和授權機制與遷移擷取器工具：

* 使用者名稱和密碼。
* AWS Identity and Access Management (Identity and Access Management (IAM)) 存取金鑰 ID 和私密金鑰。
* AWS IAM 設定檔名稱。

在本地模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時自動下載 Amazon Redshift JDBC 驅動程式 (`redshift-jdbc42`)，用於使用者名稱和密碼驗證。如要使用 AWS IAM 進行驗證，或在離線環境中覆寫驅動程式，請[下載 Amazon Redshift JDBC 驅動程式](https://docs.aws.amazon.com/redshift/latest/mgmt/jdbc20-download-driver.html)，並使用 `--driver` 指定路徑。AWS IAM 驗證也需要 AWS SDK 隨附的 Amazon Redshift JDBC 驅動程式。

下表說明使用遷移擷取器工具擷取 Amazon Redshift 中繼資料和查詢記錄時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--assessment` |  | 在產生資料庫記錄或擷取中繼資料時，開啟評估模式。 用於擷取中繼資料時，這項工具會產生 BigQuery 遷移作業評估所需的中繼資料統計資料。用於擷取查詢記錄時，會產生 BigQuery 遷移作業評估的查詢指標統計資料。 | 在評估模式下執行時為必要，翻譯時則非必要。 |
| `--connector` |  | 要使用的連接器名稱，在本例中，`redshift` 代表中繼資料，`redshift-raw-logs` 則代表查詢記錄。 | 是 |
| `--database` | 如未指定，Amazon Redshift 會使用 `--user` 值做為預設資料庫名稱。 | 要連線的資料庫名稱。 | 否 |
| `--driver` | 在本機模式下首次使用時會自動下載 (`redshift-jdbc42`，用於使用者名稱和密碼驗證)。 | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。如要進行 AWS IAM 驗證，則必須填寫這個欄位，且須使用 AWS SDK 隨附的 Amazon Redshift JDBC 驅動程式。 | 在本機模式下，使用者名稱和密碼驗證不需要這項資訊。AWS IAM 驗證的必要資訊。 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--iam-accesskeyid` |  | 用於驗證的 AWS IAM 存取金鑰 ID。存取金鑰是一串字元，例如 `AKIAIOSFODNN7EXAMPLE`。  與 `--iam-secretaccesskey` 旗標搭配使用。指定 `--iam-profile` 或 `--password` 旗標時，請勿使用這個旗標。 | 不一定要明確指定，但您必須透過下列其中一種方法提供驗證資訊：   * 這個旗標應與 `--iam-secretaccesskey` 旗標搭配使用。 * 使用 `--iam-profile` 旗標。 * 搭配使用 `--password` 旗標和 `--user` 旗標。 |
| `--iam-profile` |  | 用於驗證的 AWS IAM 設定檔。您可以檢查 `$HOME/.aws/credentials` 檔案或執行 `aws configure list-profiles`，擷取要使用的設定檔值。  請勿將這個旗標與 `--iam-accesskeyid`、`--iam-secretaccesskey` 或 `--password` 旗標搭配使用。 | 不一定要明確指定，但您必須透過下列其中一種方法提供驗證資訊：   * 使用這個旗標。 * 搭配使用 `--iam-accesskeyid` 旗標和 `--iam-secretaccesskey` 旗標。 * 搭配使用 `--password` 旗標和 `--user` 旗標。 |
| `--iam-secretaccesskey` |  | 用於驗證的 AWS IAM 密鑰存取金鑰。私密存取金鑰是一串字元，類似 `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`。  與 `--iam-accesskeyid` 旗標搭配使用。請勿將這個旗標與 `--iam-profile` 或 `--password` 旗標搭配使用。 | 不一定要明確指定，但您必須透過下列其中一種方法提供驗證資訊：   * 這個旗標應與 `--iam-accesskeyid` 旗標搭配使用。 * 使用 `--iam-profile` 旗標。 * 搭配使用 `--password` 旗標和 `--user` 旗標。 |
| `--password` |  | 資料庫連線要使用的密碼。 請勿將這個旗標與 `--iam-accesskeyid`、`--iam-secretaccesskey` 或 `--iam-profile` 旗標搭配使用。 | 不一定要明確指定，但您必須透過下列其中一種方法提供驗證資訊：   * 這個旗標應與 `--user` 旗標搭配使用。 * 搭配使用 `--iam-accesskeyid` 旗標和 `--iam-secretaccesskey` 旗標。 * 使用 `--password` 旗標。 |
| `--port` | 5439 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |
| `--query-log-start` |  | 要擷取的查詢記錄開始時間 (含此時間)。會截斷小時以後的資料。這個旗標僅適用於 **redshift-raw-logs** 連接器。  範例：`--query-log-start "2023-01-01 14:00:00"` | 否 |
| `--query-log-end` |  | 要擷取的查詢記錄結束時間 (不含)。會截斷小時以後的資料。這個旗標僅適用於 **redshift-raw-logs** 連接器。  範例：`--query-log-end "2023-01-15 22:00:00"` | 否 |

#### 範例

以下範例說明如何使用 AWS IAM 金鑰進行驗證，從指定主機上的 Amazon Redshift 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=redshift \
  --output=gs://BUCKET/redshift-metadata.zip \
  -- \
  --database database \
  --driver path/redshift-jdbc42-version.jar \
  --host host.region.redshift.amazonaws.com \
  --iam-accesskeyid access_key_ID \
  --iam-secretaccesskey secret_access-key \
  --user user
```

以下範例說明如何使用使用者名稱和密碼進行驗證，從預設主機上的 Amazon Redshift 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=redshift \
  --output=gs://BUCKET/redshift-metadata.zip \
  -- \
  --database database \
  --password password \
  --user user
```

以下範例說明如何使用 AWS IAM 設定檔進行驗證，從指定主機上的 Amazon Redshift 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=redshift \
  --output=gs://BUCKET/redshift-metadata.zip \
  -- \
  --database database \
  --driver path/redshift-jdbc42-version.jar \
  --host host.region.redshift.amazonaws.com \
  --iam-profile profile \
  --user user \
  --assessment
```

以下範例說明如何使用 AWS IAM 設定檔進行驗證，從指定主機上的 Amazon Redshift 資料庫擷取評估查詢記錄：

```
gcloud alpha bq migration query-logs extract \
  --connector=redshift-raw-logs \
  --output=gs://BUCKET/redshift-logs.zip \
  -- \
  --database database \
  --driver path/redshift-jdbc42-version.jar \
  --host 123.456.789.012 \
  --iam-profile profile \
  --user user \
  --assessment
```

#### 由遷移擷取工具擷取的資料表和檢視表

使用 `redshift` 連接器時，系統會擷取下列資料表和檢視表：

* `SVV_COLUMNS`
* `SVV_EXTERNAL_COLUMNS`
* `SVV_EXTERNAL_DATABASES`
* `SVV_EXTERNAL_PARTITIONS`
* `SVV_EXTERNAL_SCHEMAS`
* `SVV_EXTERNAL_TABLES`
* `SVV_TABLES`
* `SVV_TABLE_INFO`
* `INFORMATION_SCHEMA.COLUMNS`
* `PG_CAST`
* `PG_DATABASE`
* `PG_LANGUAGE`
* `PG_LIBRARY`
* `PG_NAMESPACE`
* `PG_OPERATOR`
* `PG_PROC`
* `PG_TABLE_DEF`
* `PG_TABLES`
* `PG_TYPE`
* `PG_VIEWS`

使用 `redshift` 連接器搭配 `--assessment` 旗標時，系統會擷取下列額外資料表和檢視表：

* `SVV_DISKUSAGE`
* `STV_MV_INFO`
* `STV_WLM_SERVICE_CLASS_CONFIG`
* `STV_WLM_SERVICE_CLASS_STATE`

使用 `redshift-raw-logs` 連接器時，系統會擷取下列資料表和檢視表：

* `STL_DDLTEXT`
* `STL_QUERY`
* `STL_QUERYTEXT`
* `PG_USER`

使用 `redshift-raw-logs` 連接器搭配 `--assessment` 旗標時，系統會擷取下列額外資料表和檢視表：

* `STL_QUERY_METRICS`
* `SVL_QUERY_QUEUE_INFO`
* `STL_WLM_QUERY`

如要瞭解 Redshift 的系統檢視表和資料表，請參閱「[Redshift 系統檢視表](https://docs.aws.amazon.com/redshift/latest/dg/c_intro_system_views.html)」和「[Redshift 系統目錄資料表](https://docs.aws.amazon.com/redshift/latest/dg/c_intro_catalog_views.html)」。

### Hive/Impala/Spark 或 Trino/PrestoSQL

遷移擷取器工具會透過 Thrift 直接連線至 Apache Hive metastore，不需要 JDBC 驅動程式。如要透過 JDBC 連線進行遷移驗證，請參閱[支援的資料倉儲](https://docs.cloud.google.com/bigquery/docs/migration/migration-validation?hl=zh-tw#supported-data-warehouses)，瞭解使用者提供的 Hive JDBC 驅動程式相關規定。

遷移擷取器工具僅支援透過 Kerberos 驗證 Apache Hive metastore。因此，請勿使用 `--user` 和 `--password` 旗標，改用 `--hive-kerberos-url` 旗標提供 Kerberos 驗證詳細資料。

下表說明使用遷移擷取器工具擷取 Apache Hive、Impala、Spark、Presto 或 Trino 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--assessment` |  | 擷取中繼資料時開啟評估模式。 用於擷取中繼資料時，遷移擷取器工具會產生 BigQuery 遷移作業評估所需的中繼資料統計資料。 | 評估作業的必要項目。不需翻譯。 |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `hiveql`。 | 是 |
| `--hive-metastore-dump-partition-metadata` | true | 讓遷移擷取器工具擷取分區中繼資料。如果正式版 metastore 有大量分區，建議您將這個旗標設為 `false`，因為 Thrift 用戶端效能可能會受到影響。這項設定可提升遷移擷取工具的效能，但會導致 BigQuery 端的分割區最佳化功能部分失效。  請勿搭配使用這個旗標和 `--assessment` 旗標，否則不會有任何效果。 | 否 |
| `--hive-metastore-version` | 2.3.6 | 執行遷移擷取工具時，工具會根據這個旗標的值，選取適當的 [Thrift](https://thrift.apache.org/) 規格，用於與 Apache Hive 伺服器通訊。如果遷移擷取工具沒有適當的 Thrift 規格，則會使用 2.3.6 用戶端，並向 `stdout` 發出警告。如果發生這種情況，請[與支援團隊聯絡](https://cloud.google.com/support-hub?hl=zh-tw)，並提供您要求的 Apache Hive 版本號碼。 | 否 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--port` | 9083 | 資料庫伺服器的通訊埠。 | 否 |
| `--hive-kerberos-url` |  | 用於驗證的 Kerberos 主體和主機。 | 如果叢集已啟用 Kerberos 驗證，則必須提供這項資訊。 |
| `-Dhiveql.rpc.protection` |  | RPC 保護設定層級。這會決定叢集與遷移擷取工具之間，簡易驗證和安全防護層 (SASL) 連線的保護品質 (QOP)。  必須等於叢集上 `/etc/hadoop/conf/core-site.xml` 檔案中 `hadoop.rpc.protection` 參數的值，且為下列其中一個值：   * `authentication` * `integrity` * `privacy`   範例 (Bash)：  `-Dhiveql.rpc.protection=privacy`  範例 (Windows PowerShell)：  `"-Dhiveql.rpc.protection=privacy"` | 如果叢集已啟用 Kerberos 驗證，則必須提供這項資訊。 |

#### 範例

以下範例說明如何擷取指定主機上 Hive 2.3.7 資料庫的中繼資料，不需驗證，並使用替代通訊埠連線：

```
gcloud alpha bq migration metadata extract \
    --connector=hiveql \
    --output=gs://BUCKET/hive-metadata.zip \
    -- \
    --hive-metastore-version 2.3.7 \
    --host HOST \
    --port PORT
```

如要使用 Kerberos 驗證，請以具備 Hive metastore 讀取的權限的使用者身分登入，並產生 Kerberos 票證。接著，使用下列指令在本機模式 (`--run-mode=local`) 下產生中繼資料 ZIP 檔案：

```
JAVA_OPTS="-Djavax.security.auth.useSubjectCredsOnly=false" \
    gcloud alpha bq migration metadata extract \
        --connector=hiveql \
        --output=gs://BUCKET/hive-metadata.zip \
        --run-mode=local \
        -- \
        --host HOST \
        --port PORT \
        --hive-kerberos-url PRINCIPAL/KERBEROS_HOST
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `HOST`：
  Hive metastore 伺服器的主機名稱或 IP 位址。
* `PORT`：Hive metastore 伺服器的通訊埠。
* `PRINCIPAL`：連線的 Kerberos 主體。
* `KERBEROS_HOST`：Kerberos 服務主機。

### Databricks

**預先發布版
- Databricks 連接器**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

您可以使用遷移擷取器工具，從下列 Databricks 目錄來源擷取結構定義中繼資料，用於 SQL 翻譯：

* **Databricks Unity Catalog**：透過 Databricks Java SDK 連線至 Databricks REST API，擷取目錄、結構定義、資料表、檢視表、資料欄、限制和分區中繼資料。
* **Databricks 舊版 Hive metastore**：指定 `--warehouse` 旗標，從工作區本機 `hive_metastore` 目錄擷取結構定義、資料表和檢視表中繼資料時，透過 Databricks Java SDK 連線至 Databricks SQL 倉儲。遷移擷取器工具不會從 `hive_metastore` 目錄擷取 UDF 中繼資料。如要提供自訂 UDF 簽章進行翻譯，請參閱「[UDF 規格](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation?hl=zh-tw#udf_specification)」。
* **自行管理或外部 Apache Hive Metastore**：使用 `hiveql` 連接器，直接連線至預設通訊埠 `9083` 上的 Hive Metastore Thrift 端點。

#### 必要的 Databricks 權限

遷移擷取器工具只會讀取目錄和資料表中繼資料，不會查詢資料表資料。對 Databricks Unity Catalog 執行遷移擷取工具前，請先授予驗證使用者或服務主體 metastore 管理員權限，或對要擷取的每個目錄授予下列權限：

* `USE CATALOG`
* `USE SCHEMA`
* `BROWSE`

如要驗證遷移擷取器工具，請傳遞 Databricks 個人存取權杖 (PAT) 或含有 `--password` 旗標的 OAuth 權杖。如果省略 `--password` 旗標，遷移擷取器工具會使用 Databricks SDK 預設驗證鏈結，讓您使用 `DATABRICKS_TOKEN` 等環境變數進行驗證。

#### 旗標

下表說明使用遷移擷取器工具擷取 Databricks 中繼資料的旗標。如要瞭解所有支援的旗標，請參閱「[全域旗標](#global_flags)」。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `databricks`。 如果是自行管理或外部 Hive Metastore，請改用 `hiveql`。 | 是 |
| `--database` | 所有可存取的使用者目錄 | 以半形逗號分隔的目錄清單，用於擷取中繼資料。 | 否 |
| `--password` | Databricks SDK 預設驗證鏈 | 用於驗證 Databricks 工作區的 Databricks PAT 或 OAuth 權杖。如果省略這個旗標，遷移擷取工具會改用 Databricks SDK 預設驗證鏈結，例如 `DATABRICKS_TOKEN` 環境變數。 | 否 |
| `--url` |  | Databricks 工作區的網址，例如 `https://WORKSPACE_HOST`。 | 是 |
| `--warehouse` |  | Databricks SQL 倉儲的 ID，用於查詢舊版 `hive_metastore` 目錄的中繼資料。如果省略這個旗標，遷移擷取器工具會略過 `hive_metastore` 目錄，只從 Unity Catalog 擷取中繼資料。如果同時傳遞 `--database` 和 `--warehouse`，請在 `--database` 清單中加入 `hive_metastore`，以便擷取 `hive_metastore`。 | 否 |

#### 範例

如要將 Unity Catalog 中繼資料從 Databricks 工作區擷取至 Cloud Storage，請傳遞 PAT 或 OAuth 權杖，並執行下列指令：

```
gcloud alpha bq migration metadata extract \
    --connector=databricks \
    --output=gs://BUCKET/databricks-metadata.zip \
    -- \
    --url https://WORKSPACE_HOST \
    --password DATABRICKS_TOKEN
```

如要在篩選 Unity Catalog 目錄時納入舊版 `hive_metastore` 目錄，並使用 `DATABRICKS_TOKEN` 環境變數進行驗證，請執行下列指令：

```
DATABRICKS_TOKEN=DATABRICKS_TOKEN \
    gcloud alpha bq migration metadata extract \
        --connector=databricks \
        --output=gs://BUCKET/databricks-metadata.zip \
        -- \
        --url https://WORKSPACE_HOST \
        --warehouse WAREHOUSE_ID \
        --database hive_metastore,CATALOG_1,CATALOG_2
```

如果 Databricks 環境使用自行管理的外部 Hive Metastore，請使用 `hiveql` 連接器擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=hiveql \
    --output=gs://BUCKET/hive-metadata.zip \
    -- \
    --host METASTORE_HOST \
    --port 9083
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `WORKSPACE_HOST`：Databricks 工作區的主機名稱。
* `DATABRICKS_TOKEN`：驗證使用者或服務主體的 Databricks PAT 或 OAuth 權杖。
* `WAREHOUSE_ID`：Databricks SQL 倉儲的 ID，用於從 `hive_metastore` 目錄擷取中繼資料。
* `CATALOG_1` 和 `CATALOG_2`：要擷取的 Unity Catalog 目錄名稱。與 `--warehouse` 一起篩選目錄時，請在 `--database` 中加入 `hive_metastore`，或省略 `--database`，擷取所有可存取的 Unity Catalog 目錄和 `hive_metastore`。
* `METASTORE_HOST`：自行管理的 Hive Metastore Thrift 伺服器主機名稱或 IP 位址。

#### 上傳中繼資料封存檔

如果您將中繼資料 ZIP 封存檔寫入本機路徑，而非使用 `--output` 直接寫入 Cloud Storage，請將該檔案上傳至包含 SQL 翻譯輸入檔案的 Cloud Storage bucket。如需操作說明，請參閱「[將輸入檔案上傳至 Cloud Storage](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw#upload-files)」。如要進一步瞭解翻譯工具如何使用擷取的 Databricks 中繼資料，請參閱「[擷取的 Databricks 中繼資料封存](https://docs.cloud.google.com/bigquery/docs/migration/databricks-sql?hl=zh-tw#schema-mapping-profile)」。

### Azure Synapse 或 Microsoft SQL Server

在本機模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時自動下載 Microsoft SQL Server JDBC 驅動程式 (`mssql-jdbc`)。如要覆寫驅動程式或在離線環境中執行，請從 Microsoft 的[下載頁面](https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server?view=sql-server-ver15)下載 JDBC 驅動程式，並使用 `--driver` 指定其路徑，或將驅動程式放在 `drivers/` 或 `BQMS_DRIVER_DIR` 中。

下表說明使用遷移擷取器工具擷取 Azure Synapse 或 Microsoft SQL Server 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `sqlserver`。 | 是 |
| `--database` |  | 要連線的資料庫名稱。 | 是 |
| `--driver` | 在本地模式中首次使用時會自動下載 (`mssql-jdbc`)。 | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 否 (本機模式) |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 是 |
| `--port` | 1433 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |

#### 範例

以下範例說明如何從指定主機上的 Azure Synapse 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=sqlserver \
  --output=gs://BUCKET/sqlserver-metadata.zip \
  -- \
  --database database \
  --host server_name.sql.azuresynapse.net \
  --password password \
  --user user
```

### Greenplum

在本機模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時自動下載 PostgreSQL JDBC 驅動程式。如要覆寫預設 PostgreSQL 驅動程式，或在離線環境中執行，請從 PostgreSQL 的[下載頁面](https://jdbc.postgresql.org/)下載驅動程式，並使用 `--driver` 指定路徑，或將驅動程式放在 `drivers/` 或 `BQMS_DRIVER_DIR` 中。如要改用 VMware Greenplum 的 DataDirect JDBC 驅動程式，請從 VMware Greenplum 的[下載頁面](https://docs.vmware.com/en/VMware-Greenplum/7/greenplum-database/datadirect-datadirect_jdbc.html)下載，並使用 `--driver` 明確指定其 JAR，以及視需要指定 `--jdbcDriverClass` 和 `--url`。

下表說明使用遷移擷取器工具擷取 Greenplum 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `greenplum`。 | 是 |
| `--database` |  | 要連線的資料庫名稱。 | 是 |
| `--driver` | 在本地模式中首次使用時會自動下載 (`postgresql`)。 | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 否 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 如未指定，遷移擷取工具會使用安全提示要求提供。 |
| `--port` | 5432 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |

#### 範例

以下範例說明如何擷取指定主機上 Greenplum 資料庫的中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=greenplum \
  --output=gs://BUCKET/greenplum-metadata.zip \
  -- \
  --database database \
  --host host \
  --password password \
  --user user
```

### Netezza

如要將遷移擷取器工具連結至 IBM Netezza，請取得 Netezza JDBC 驅動程式。您通常可以從 Netezza 設備主機上的 `/nz/kit/sbin` 目錄取得驅動程式。如果找不到，請向系統管理員尋求協助，或參閱 IBM Netezza 說明文件中的「[安裝及設定 JDBC](https://www.ibm.com/docs/en/psfa/latest?topic=configuration-installing-configuring-jdbc)」一節。

下表說明使用遷移擷取器工具擷取 IBM Netezza 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `netezza`。 | 是 |
| `--database` |  | 要擷取的資料庫清單，以半形逗號分隔。 | 是 |
| `--driver` |  | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 是 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 是 |
| `--port` | 5480 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |

#### 範例

以下範例說明如何為指定主機上的兩個 IBM Netezza 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=netezza \
    --output=gs://BUCKET/netezza-metadata.zip \
    -- \
    --database DATABASE1,DATABASE2 \
    --driver PATH/nzjdbc.jar \
    --host HOST \
    --password \
    --user USER
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASE1` 和 `DATABASE2`：要從中擷取中繼資料的資料庫。
* `PATH`：驅動程式 JAR 檔案的絕對或相對路徑。
* `HOST`：Netezza 伺服器的主機名稱或 IP 位址。
* `USER`：資料庫連線的使用者名稱。

### PostgreSQL

在本機模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時自動下載 PostgreSQL JDBC 驅動程式。如要覆寫驅動程式或在離線環境中執行，請從 PostgreSQL 的[下載頁面](https://jdbc.postgresql.org/)下載 JDBC 驅動程式，並使用 `--driver` 指定其路徑，或將驅動程式放在 `drivers/` 或 `BQMS_DRIVER_DIR` 中。

下表說明使用遷移擷取器工具擷取 PostgreSQL 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `postgresql`。 | 是 |
| `--database` |  | 要連線的資料庫名稱。 | 是 |
| `--driver` | 在本地模式中首次使用時會自動下載 (`postgresql`)。 | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 否 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 如未指定，遷移擷取工具會使用安全提示要求提供。 |
| `--port` | 5432 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |

#### 範例

以下範例說明如何為指定主機上的 PostgreSQL 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=postgresql \
  --output=gs://BUCKET/postgresql-metadata.zip \
  -- \
  --database database \
  --host host \
  --password password \
  --user user
```

### Oracle / Oracle Exadata

在本機模式 (`--run-mode=local`) 下，`bqms` 元件會在首次使用時自動下載 Oracle JDBC 驅動程式 (`ojdbc11`)。如要覆寫驅動程式或在離線環境中執行，請從 Oracle 的[下載頁面](https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html)下載 JDBC 驅動程式，並使用 `--driver` 指定路徑，或將驅動程式放在 `drivers/` 或 `BQMS_DRIVER_DIR` 中。

`oracle` 和 `oracle-stats` 連接器也支援 Oracle Exadata。

下表說明使用遷移擷取器工具擷取 Oracle 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `oracle`。 | 是 |
| `--driver` | 在本地模式中首次使用時會自動下載 (`ojdbc11`)。 | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 否 (本機模式) |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--oracle-service` |  | 連線要使用的 Oracle 服務名稱。 | 不一定要明確指定，但必須指定這個旗標或 `--oracle-sid` 旗標。 |
| `--oracle-sid` |  | 連線要使用的 Oracle 系統 ID (SID)。 | 不一定要明確指定，但必須指定這個旗標或 `--oracle-service` 旗標。 |
| `--password` |  | 資料庫連線要使用的密碼。 | 如未指定，遷移擷取工具會使用安全提示要求提供。 |
| `--port` | 1521 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。  您指定的使用者必須具備 `SELECT_CATALOG_ROLE` 角色，才能擷取中繼資料。如要查看使用者是否具備必要角色，請對 Oracle 資料庫執行 `select granted_role from user_role_privs;` 查詢。 | 是 |

#### 範例

以下範例說明如何使用 Oracle 服務進行連線，擷取指定主機上 Oracle 資料庫的中繼資料：

```
gcloud alpha bq migration metadata extract \
  --connector=oracle \
  --output=gs://BUCKET/oracle-metadata.zip \
  -- \
  --host host \
  --oracle-service service_name \
  --password password \
  --user user
```

### Snowflake

下表說明使用遷移擷取器工具擷取 Snowflake 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--assessment` |  | 在產生資料庫記錄或擷取中繼資料時，開啟評估模式。遷移擷取器工具用於擷取中繼資料時，會產生 BigQuery 遷移作業評估所需的中繼資料統計資料。用於查詢記錄時，這項工具會擷取額外資料欄，以便進行 BigQuery 遷移作業評估。 | 僅供評估。 |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `snowflake`。 | 是 |
| `--database` |  | 列出要擷取的資料庫名稱，並以半形逗號分隔。  評估模式不允許使用這個旗標。 | 僅用於翻譯。 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--private-key-file` |  | 用於驗證的 RSA 私密金鑰路徑。建議使用 [`SERVICE`](https://docs.snowflake.com/en/user-guide/admin-user-management#types-of-users) 使用者，並採用金鑰組驗證。這樣一來，您就能以安全的方式存取 Snowflake 資料平台，不必產生多重驗證權杖。  需要 `--run-mode=local` (預設)。 | 不會，如未提供，遷移擷取工具會使用密碼驗證。 |
| `--private-key-password` |  | 建立 RSA 私密金鑰時使用的密碼。 | 否，只有在私密金鑰經過加密時才需要。 |
| `--password` |  | 資料庫連線要使用的密碼。 | 如未指定，遷移擷取工具會使用安全提示要求提供。不過，建議您改用金鑰組驗證。 |
| `--query-log-start` |  | 要擷取的查詢記錄開始時間 (含此時間)。會截斷小時以後的資料。這個旗標僅適用於 `snowflake-logs` 連接器。  範例：`--query-log-start "2023-01-01 14:00:00"` | 否 |
| `--query-log-end` |  | 要擷取的查詢記錄結束時間 (不含)。會截斷小時以後的資料。這個旗標僅適用於 `snowflake-logs` 連接器。  範例：`--query-log-end "2023-01-15 22:00:00"` | 否 |
| `--role` |  | 用於授權的 Snowflake 角色。如果預設角色具備足夠權限，則技術上可不指定角色，但強烈建議您指定角色 (例如 `ACCOUNTADMIN`)，確保工作階段具備存取 `SNOWFLAKE.ACCOUNT_USAGE` 結構定義的必要權限。詳情請參閱「[使用大型 Snowflake 執行個體](#large-instance)」。 | 否，但強烈建議。 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |
| `--warehouse` |  | 用於處理中繼資料查詢的 Snowflake 倉儲。 | 是 |

#### 範例

以下範例說明如何擷取中繼資料進行評估：

```
gcloud alpha bq migration metadata extract \
    --connector=snowflake \
    --output=gs://BUCKET/snowflake-metadata.zip \
    -- \
    --assessment \
    --host "ACCOUNT.snowflakecomputing.com" \
    --role ROLE \
    --user USER \
    --private-key-file PRIVATE_KEY_FILE \
    --private-key-password PRIVATE_KEY_PASSWORD \
    --warehouse WAREHOUSE
```

以下範例說明如何為一般大小的 Snowflake 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=snowflake \
    --output=gs://BUCKET/snowflake-metadata.zip \
    -- \
    --database DATABASE \
    --host "ACCOUNT.snowflakecomputing.com" \
    --user USER \
    --private-key-file PRIVATE_KEY_FILE \
    --private-key-password PRIVATE_KEY_PASSWORD \
    --warehouse WAREHOUSE
```

以下範例說明如何為指定主機上的大型 Snowflake 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=snowflake \
    --output=gs://BUCKET/snowflake-metadata.zip \
    -- \
    --database DATABASE \
    --host "ACCOUNT.snowflakecomputing.com" \
    --role ROLE \
    --user USER \
    --private-key-file PRIVATE_KEY_FILE \
    --private-key-password PRIVATE_KEY_PASSWORD \
    --warehouse WAREHOUSE
```

或者，您也可以使用下列範例，透過密碼驗證擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=snowflake \
    --output=gs://BUCKET/snowflake-metadata.zip \
    -- \
    --database DATABASE \
    --host "ACCOUNT.snowflakecomputing.com" \
    --password PASSWORD \
    --user USER \
    --warehouse WAREHOUSE
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASE`：要擷取的資料庫名稱 (僅限翻譯)。
* `ACCOUNT`：Snowflake 帳戶 ID。
* `ROLE`：您的 Snowflake 角色。
* `USER`：您的 Snowflake 使用者名稱。
* `PRIVATE_KEY_FILE`：RSA 私密金鑰檔案的本機路徑 (需要 `--run-mode=local`)。
* `PRIVATE_KEY_PASSWORD`：加密私密金鑰的密碼。
* `WAREHOUSE`：Snowflake 倉儲。
* `PASSWORD`：Snowflake 密碼。

#### 使用大型 Snowflake 執行個體

遷移擷取器工具會從 Snowflake `INFORMATION_SCHEMA` 讀取中繼資料。不過，從 `INFORMATION_SCHEMA` 擷取的資料量有限。如果您執行遷移擷取工具並收到 `SnowflakeSQLException:
Information schema query returned too much data` 錯誤，請務必採取下列步驟，改為從 `SNOWFLAKE.ACCOUNT_USAGE` 結構定義讀取中繼資料：

1. 在 Snowflake 網頁介面中開啟「Shares」(共用) 選項。
2. 從 `SNOWFLAKE.ACCOUNT_USAGE` 共用區建立資料庫：

   ```
   -- CREATE DATABASE database FROM SHARE SNOWFLAKE.ACCOUNT_USAGE;
   ```
3. 建立角色：

   ```
   CREATE ROLE role;
   ```
4. 將新資料庫的 `IMPORTED` 權限授予角色：

   ```
   GRANT IMPORTED PRIVILEGES ON DATABASE database TO ROLE role;
   ```
5. 將角色授予您要用來執行遷移擷取器工具的使用者：

   ```
   GRANT ROLE role TO USER user;
   ```

### Vertica

如要將遷移擷取器工具連結至 Vertica，請前往 Vertica 的[下載頁面](https://www.vertica.com/download/vertica/client-drivers/)下載 Vertica JDBC 驅動程式。

下表說明使用遷移擷取器工具擷取 Vertica 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `vertica`。 | 是 |
| `--database` |  | 要連線的資料庫名稱。 | 是 |
| `--driver` |  | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。 | 是 |
| `--host` | localhost | 資料庫伺服器的主機名稱或 IP 位址。 | 否 |
| `--password` |  | 資料庫連線要使用的密碼。 | 是 |
| `--port` | 5433 | 資料庫伺服器的通訊埠。 | 否 |
| `--user` |  | 資料庫連線要使用的使用者名稱。 | 是 |

#### 範例

以下範例說明如何從本機主機上的 Vertica 資料庫擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=vertica \
    --output=gs://BUCKET/vertica-metadata.zip \
    -- \
    --driver PATH/vertica-jdbc.jar \
    --database DATABASE \
    --user USER \
    --password PASSWORD
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `PATH`：Vertica JDBC 驅動程式 JAR 檔案的路徑。
* `DATABASE`：要連線的資料庫名稱。
* `USER`：資料庫連線的使用者名稱。
* `PASSWORD`：資料庫連線的密碼。

### BigQuery

下表說明使用遷移擷取器工具擷取 BigQuery 中繼資料時，常用的旗標。如要瞭解所有支援的旗標，請參閱[全域旗標](#global_flags)。

| **名稱** | **預設值** | **說明** | **必要** |
| --- | --- | --- | --- |
| `--connector` |  | 要使用的連接器名稱，在本例中為 `bigquery`。 | 是 |
| `--database` | 有效的預設 BigQuery 專案 | 要從中擷取中繼資料和查詢記錄的專案清單，以半形逗號分隔。 | 否 |
| `--schema` | 所有可存取的資料集 | 要從中擷取中繼資料和查詢記錄的資料集清單，以半形逗號分隔。 | 否 |

#### 範例

以下範例說明如何從 BigQuery 專案和資料集擷取中繼資料：

```
gcloud alpha bq migration metadata extract \
    --connector=bigquery \
    --output=gs://BUCKET/bigquery-metadata.zip \
    -- \
    --database PROJECT1,PROJECT2 \
    --schema DATASET1,DATASET2
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `PROJECT1` 和 `PROJECT2`：要從中擷取中繼資料的專案 ID。
* `DATASET1` 和 `DATASET2`：要從中擷取中繼資料的資料集名稱。

## 通用標記

下表說明可與任何支援的來源平台搭配使用的旗標。在 `--` 之前傳遞 `--connector` 和 `--output`，並在 `--` 之後傳遞所有其他旗標。

| **名稱** | **說明** |
| --- | --- |
| `--connector` | 來源系統的連接器名稱 (在 `--` 之前傳遞)。 |
| `--database` | 使用方式因來源系統而異。 |
| `--driver` | 這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑，會覆寫自動下載的驅動程式。您可以指定多個驅動程式 JAR 檔案，並以半形逗號分隔。如果是使用者提供的專屬驅動程式 (例如 `teradata`、`netezza` 和 `vertica` 驅動程式)，則必須使用這個旗標。如果連接器的驅動程式[會在首次使用時自動下載](#jdbc-drivers)，則在本機模式中，這個旗標為選用，且會覆寫下載的驅動程式。 |
| `--dry-run`或`-n` | 顯示遷移擷取器工具會執行的動作，但不執行。 |
| `--help` | 顯示指令列說明。 |
| `--host` | 要連線的資料庫伺服器主機名稱或 IP 位址。 |
| `--jdbcDriverClass` | 可選擇覆寫供應商指定的 JDBC 驅動程式類別名稱。如果您有自訂 JDBC 用戶端，請使用這個選項。 |
| `--output` | 輸出 ZIP 檔案的寫入目標路徑 (在 `--` 之前傳遞)：Cloud Storage URI (`gs://BUCKET/PATH`)，或在本機模式 (`--run-mode=local`) 下，本機檔案或目錄路徑。 在本機模式下寫入 Cloud Storage 時，如要使用 Google Cloud 憑證進行驗證，請參閱「[設定應用程式預設憑證](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc?hl=zh-tw)」。 |
| `--password` | 資料庫連線要使用的密碼。 |
| `--port` | 資料庫伺服器的通訊埠。 |
| `--save-response-file` | 將擷取器旗標儲存在目前使用的目錄中名為 `dumper-response-file.json` 的 JSON 檔案，以便在本機模式 (`--run-mode=local`) 中重複使用。重複使用檔案前，請先移除 `connector` 和 `output` 項目，然後在 `--` 後方傳遞前置字元為 `@` 的路徑。 |
| `--schema` | 要擷取的結構定義清單，以半形逗號分隔。  Oracle 不會區分[結構定義](https://docs.oracle.com/cd/B19306_01/server.102/b14196/schema.htm#CFHHBEGH)和建立結構定義的資料庫使用者，因此您可以使用結構定義名稱或使用者名稱搭配 `--schema` 旗標。例如：`--schema schema1,user2,schema3`。 |
| `--thread-pool-size` | 為支援平行擷取的連接器 (`hiveql`、`redshift`、`redshift-raw-logs` 和 `hdfs`) 設定執行緒集區大小；在 `redshift-serverless-logs` 上，這項設定只會設定 JDBC 連線集區大小。預設值為 `32`。  如果遷移擷取工具速度緩慢或需要更多資源，您可以增加使用的執行緒數量。如果機器上的其他程序需要更多容量，您可以減少使用的執行緒數量。 |
| `--url` | 用於資料庫連線的網址，而非 JDBC 驅動程式產生的 URI。  在多數情況下，產生的 URI 應足以滿足需求。只有在需要使用來源平台專屬的 JDBC 連線設定，且該設定尚未由本表列出的任何旗標設定時，才應覆寫產生的 URI。 |
| `--user` | 資料庫連線要使用的使用者名稱。 |
| `--version` | 顯示產品版本。 |
| `--telemetry` | 收集執行作業效能特性的深入分析資訊，例如時間長度、執行次數和資源用量。這個選項預設為啟用。如要停用遙測功能，請將這個旗標設為 `false`。 |

## 疑難排解

以下各節說明遷移擷取器工具的一些常見問題和疑難排解技術。

### 「記憶體不足」錯誤

遷移擷取工具終端機輸出內容中的 `java.lang.OutOfMemoryError` 錯誤，通常與處理擷取資料時記憶體不足有關。如要解決這個問題，請增加可用記憶體或減少處理執行緒數量。

如要提高記憶體上限，請匯出 `JAVA_OPTS` 環境變數：

### Linux

```
export JAVA_OPTS="-Xmx4G"
```

### Windows

```
set JAVA_OPTS="-Xmx4G"
```

您可以加入 `--thread-pool-size` 旗標，減少處理執行緒數量 (預設為 32)。在 `hiveql`、`redshift`、`redshift-raw-logs` 和 `hdfs` 上，這個旗標會設定背景工作執行緒集區大小；在 `redshift-serverless-logs` 上，則只會設定 JDBC 連線集區大小：

```
gcloud alpha bq migration metadata extract \
    --connector=CONNECTOR \
    --output=gs://BUCKET/PATH \
    -- \
    --thread-pool-size=1
```

如果是查詢記錄連接器 (`redshift-raw-logs` 和 `redshift-serverless-logs`)，請使用 `gcloud alpha bq migration query-logs extract`，而非 `metadata extract`。

更改下列內容：

* `CONNECTOR`：來源系統的連接器名稱。
* `BUCKET`：Cloud Storage bucket 的名稱。
* `PATH`：bucket 中輸出 ZIP 檔案的路徑。

### 處理 `WARN...Task failed` 錯誤

有時，遷移擷取器工具終端機輸出內容可能會顯示 `WARN [main] o.c.a.d.MetadataDumper [MetadataDumper.java:107] Task failed: ...` 錯誤。遷移擷取器工具會向來源系統提交多個查詢，並將每個查詢的輸出內容寫入各自的檔案。如果看到這個問題，表示其中一項查詢失敗。不過，即使其中一項查詢失敗，其他查詢仍會執行。如果看到多個 `WARN` 錯誤，請查看問題詳細資料，確認是否需要修正任何問題，才能正確執行查詢。舉例來說，如果您在執行遷移擷取工具時指定的資料庫使用者沒有讀取所有中繼資料的權限，請改用具備正確權限的使用者再試一次。

### Teradata 查詢記錄擷取速度緩慢

如要提高彙整 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標指定資料表的效能，您可以在 `JOIN` 條件中加入 `DATE` 類型的額外資料欄。這個資料欄必須在兩個資料表中定義，且必須是分區主索引的一部分。如要加入這個資料欄，請使用 `-Dteradata-logs.log-date-column` 旗標。

下列範例說明如何使用 `-Dteradata-logs.log-date-column` 旗標：

### Bash

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV \
    -Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl \
    -Dteradata-logs.log-date-column=ArchiveLogDate
```

### Windows PowerShell

```
gcloud alpha bq migration query-logs extract `
    --connector=teradata-logs `
    --output=gs://BUCKET/teradata-logs.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV" `
    "-Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl" `
    "-Dteradata-logs.log-date-column=ArchiveLogDate"
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `PATH`：這個連線的驅動程式 JAR 檔案絕對或相對路徑。
* `HOST`：Teradata 伺服器的主機位址。
* `USER`：資料庫連線的使用者名稱。

### 超過 Teradata 資料列大小限制

Teradata 15 版的資料列大小上限為 64 KB。如果超過上限，遷移擷取工具會失敗，並顯示下列訊息：

```
[Error 9804] [SQLState HY000] Response Row size or Constant Row size overflow
```

如要解決這個錯誤，請將資料列大小上限提高至 1 MB，或將資料列拆分為多個資料列：

* 安裝並啟用 1 MB Perm 和 Response Rows 功能，以及目前的 TTU 軟體。詳情請參閱「[Teradata 資料庫訊息 9804](https://docs.teradata.com/r/Teradata-VantageCloud-Lake-Analytics-Database-Messages/Database-Messages/9804)」。
* 使用 `-Dteradata.metadata.max-text-length` 和 `-Dteradata-logs.max-sql-length` 旗標，將長查詢文字分割成多個資料列。

下列指令說明如何使用 `-Dteradata.metadata.max-text-length` 旗標，將長查詢文字分割成多個資料列，每列最多 10,000 個字元：

### Bash

```
gcloud alpha bq migration metadata extract \
    --connector=teradata \
    --output=gs://BUCKET/teradata.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata.metadata.max-text-length=10000
```

### Windows PowerShell

```
gcloud alpha bq migration metadata extract `
    --connector=teradata `
    --output=gs://BUCKET/teradata.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata.metadata.max-text-length=10000"
```

下列指令說明如何使用 `-Dteradata-logs.max-sql-length` 旗標，將長查詢文字分割成多個資料列，每個資料列最多 10,000 個字元：

### Bash

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata-logs.max-sql-length=10000
```

### Windows PowerShell

```
gcloud alpha bq migration query-logs extract `
    --connector=teradata-logs `
    --output=gs://BUCKET/teradata-logs.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata-logs.max-sql-length=10000"
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `PATH`：這個連線的驅動程式 JAR 檔案絕對或相對路徑。
* `HOST`：Teradata 伺服器的主機位址。
* `USER`：資料庫連線的使用者名稱。

### Oracle 連線問題

在常見情況下 (例如密碼或主機名稱無效)，遷移擷取工具會顯示有意義的錯誤訊息，說明根本問題。不過，在某些情況下，Oracle 伺服器傳回的錯誤訊息可能是一般訊息，難以調查。

其中一個問題是 `IO Error: Got minus one from a read call`。這項錯誤表示已與 Oracle 伺服器建立連線，但伺服器不接受用戶端，並關閉連線。這類問題通常會在伺服器僅接受 `TCPS` 連線時發生。根據預設，遷移擷取工具會使用 `TCP` 通訊協定。如要解決這個問題，您必須覆寫 Oracle JDBC 連線網址。

您可以提供 `url` 旗標，格式如下：`jdbc:oracle:thin:@tcps://HOST_NAME:PORT/ORACLE_SERVICE`，而不是提供 `oracle-service`、`host` 和 `port` 旗標。Oracle 伺服器使用的 `TCPS` 通訊埠編號通常是 `2484`。

以下範例說明如何在指令中指定連線網址：

```
gcloud alpha bq migration metadata extract \
    --connector=oracle-stats \
    --output=gs://BUCKET/oracle-stats.zip \
    -- \
    --url "jdbc:oracle:thin:@tcps://HOST_NAME:PORT/ORACLE_SERVICE" \
    --assessment \
    --user "USER" \
    --password
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `HOST_NAME`：：
  Oracle 伺服器的主機名稱或 IP 位址。
* `PORT`：Oracle 伺服器的 `TCPS` 通訊埠編號 (通常為 `2484`)。
* `ORACLE_SERVICE`：Oracle 服務名稱。
* `USER`：資料庫連線的使用者名稱。

除了將連線通訊協定變更為 `TCPS` 之外，您可能還需要提供驗證 Oracle 伺服器憑證所需的 trustStore SSL 設定。如果缺少 SSL 設定，系統會顯示 `Unable to find valid certification path` 錯誤訊息。如要在本機模式 (`--run-mode=local`) 解決這個問題，請設定 `JAVA_OPTS` 環境變數：

### Linux

```
export JAVA_OPTS='-Djavax.net.ssl.trustStore="JKS_FILE_LOCATION" -Djavax.net.ssl.trustStoreType=JKS -Djavax.net.ssl.trustStorePassword="PASSWORD"'
```

### Windows

```
set JAVA_OPTS=-Djavax.net.ssl.trustStore="JKS_FILE_LOCATION" -Djavax.net.ssl.trustStoreType=JKS -Djavax.net.ssl.trustStorePassword="PASSWORD"
```

視 Oracle 伺服器設定而定，您可能也需要提供 KeyStore 設定。如要進一步瞭解設定選項，請參閱 [Oracle Database JDBC 開發人員指南](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/client-side-security.html)。

### Databricks Unity Catalog 擷取作業傳回的資料表數量少於預期

從 Databricks Unity Catalog 擷取中繼資料時，遷移擷取器工具只會傳回驗證使用者或服務主體有權瀏覽的目錄、結構定義和資料表。

如要解決這個問題，請授予驗證主體 metastore 管理員權限，或針對要擷取的每個目錄授予 `USE CATALOG`、`USE SCHEMA` 和 `BROWSE` 權限，然後重新執行遷移擷取工具。如要進一步瞭解必要權限，請參閱「[必要 Databricks 權限](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#databricks-permissions)」。

### Databricks 擷取作業失敗，並顯示 HTTP 429 頻率限制錯誤

從大型 Databricks Unity Catalog 或舊版 Hive metastore 擷取中繼資料時，遷移擷取器工具可能會遇到 Databricks REST API 的 `HTTP 429 Too Many Requests` 回應。

根據預設，遷移擷取工具會限制要求，並以指數輪詢方式重試頻率受限的呼叫。如果擷取作業仍因 `HTTP 429` 錯誤而失敗，請在 API 活動較少的時段重新執行遷移擷取工具，或使用 `--database` 旗標篩選擷取作業，只擷取特定目錄。

## 後續步驟

遷移擷取器工具將輸出封存檔寫入 Cloud Storage 或本機路徑後，您可以使用封存檔執行下列任一工作：

* [建立結構定義對應，並翻譯中繼資料](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping?hl=zh-tw)
* [使用批次 SQL 翻譯器遷移程式碼](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw)
* [執行遷移作業評估](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-07 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-07 (世界標準時間)。"],[],[]]