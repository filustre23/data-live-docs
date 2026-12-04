Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 遷移評估

BigQuery 遷移作業評估可讓您規劃及評估將現有資料倉儲遷移至 BigQuery 的作業。您可以執行評估作業，估算儲存空間費用、找出工作負載最佳化方式，並產生遷移計畫，概述遷移所需的時間和人力。

## 事前準備

如要準備及執行 BigQuery 遷移作業評估，請按照下列步驟操作：

1. 請確認您熟悉[Google Cloud 控制台](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui?hl=zh-tw)和[批次 SQL 轉譯器](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw)。
2. 在[支援的位置](#supported_locations)[建立 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)，例如單一區域或 `US` 或 `EU` 多區域。BigQuery 遷移作業評估工作流程會在這個 bucket 的位置執行。

   **注意：**[請使用 `--pap` 旗標](https://docs.cloud.google.com/sdk/gcloud/reference/storage/buckets/create?hl=zh-tw#FLAGS)，防止 Cloud Storage bucket 資料公開存取。
3. 從資料倉儲[擷取中繼資料和查詢記錄](#extract-metadata-logs)。
4. [將中繼資料和查詢記錄上傳](#upload)至 Cloud Storage bucket。
5. [執行遷移評估](#run-migration-assessment)。
6. [查看數據分析報表](#review_the_data_studio_report)，或與 Google 帳戶團隊聯絡，取得 TCO 預估值。
7. 選用：[查詢評估結果](#query_assessment_output)，找出詳細或特定的評估資訊。

## 從資料倉儲擷取中繼資料和查詢記錄

您必須同時提供中繼資料和查詢記錄，才能準備評估作業和建議。

如要擷取執行評估所需的中繼資料和查詢記錄，請選取資料倉儲：

### Databricks

### 需求條件

您必須先完成下列事項，才能從 Databricks 環境擷取中繼資料：

* 您必須在已啟用 Unity Catalog 的工作區中，設定一個採用「專屬」存取模式的有效 Databricks 代管叢集。請勿使用無伺服器運算或共用存取模式，因為必須在代管叢集上使用專屬存取模式，才能擷取資料表儲存空間指標。
* 如果工作區在 Google Cloud上的 Databricks 執行，叢集必須搭載 Databricks Runtime 11.3 以上版本。
* 使用 [Databricks 服務主體](https://docs.databricks.com/aws/en/admin/users-groups/service-principals) (建議) 或[個人存取權杖 (PAT)](https://docs.databricks.com/aws/en/dev-tools/auth/pat) 設定筆記本的驗證機制。
* 為已驗證的身分授予帳戶管理員和 metastore 管理員權限，或下列精細權限：
  + 在匯入的擷取筆記本中，`CAN RUN`和`CAN VIEW`。
  + Databricks 叢集上的 `CAN ATTACH TO`。
  + 在所有工作區的所有物件上，具備 `CAN VIEW` 權限，才能執行擷取作業。
  + `system` 目錄上的 `USE CATALOG`，以及所有系統資料表上的 `USE SCHEMA` 和 `SELECT`。
  + `USE CATALOG`、`USE SCHEMA` 和 `SELECT`，適用於附加至工作區的所有目錄。
  + `WRITE VOLUME` 位於設為匯出目標的 Unity Catalog 磁碟區 (`EXPORT_VOLUME_PATH`)。
* 您必須擁有 Google Cloud 帳戶，並具備 Cloud Storage bucket，才能儲存擷取的封存檔，以及在相容位置儲存評估結果的空白 BigQuery 資料集。

規劃擷取作業時，請考量下列範圍限制：

* **單一區域範圍：**筆記本會擷取單一區域的中繼資料。如果是多區域 Databricks 部署作業，請在各區域分別執行筆記本。
* **Workspace 目錄瀏覽權限：**筆記本只會探索附加至目前 Workspace 的目錄，且這些目錄必須是已驗證身分可查看的目錄。如要在執行擷取作業前，將獨立目錄繫結至目前的工作區，可以執行 `discovery.zip` 內含的選用 `add_permissions.ipynb` 設定筆記本。
* **回溯期：**將回溯期設為 30 到 60 天，以便擷取具代表性的使用模式，同時確保擷取作業的執行時間在可控範圍內。

### 下載擷取工具

擷取作業是使用 `discovery_notebook` 執行，並匯入至來源 Databricks 環境。這項工具會從 Unity Catalog (UC) 系統資料表、工作區 API 和 MLflow API 擷取資訊，探索功能為唯讀，不會自動將任何資料傳輸至 Google。所有擷取結果都會儲存在本機，供使用者查看。

Databricks 的中繼資料擷取作業會使用 Discovery Notebook 封存檔 (`discovery.zip`)，其中包含唯讀擷取筆記本 (`discovery_notebook.ipynb`)、選用的預檢權限筆記本 (`add_permissions.ipynb`)，以及支援的 Python 公用程式指令碼。

您可以透過下列任一方式下載 `discovery.zip`：

* **直接下載：**直接下載 [Databricks Discovery Notebook 封存檔](https://storage.googleapis.com/assessment_databricks/discovery.zip) (`discovery.zip`)，不需驗證。
* **透過 Google Cloud 控制台：**

  1. 前往 Google Cloud 控制台的「Assessment」(評估) 頁面。

     [前往評估](https://console.cloud.google.com/bigquery/migrations/assessment?hl=zh-tw)
  2. 按一下「Start assessment」。
  3. 在「Start assessment」(開始評估) 頁面的資訊窗格中，按一下「Discovery Notebook」下載 `discovery.zip`。

### 匯入及設定擷取工具

下載探索筆記本封存檔 (`discovery.zip`) 後，請將其匯入 Databricks 工作區，並按照下列步驟設定工具：

1. 使用 Databricks UI 將 `discovery.zip` 封存檔[匯入](https://docs.databricks.com/aws/en/notebooks/notebook-export-import) Databricks 工作區。匯入時，系統會自動解壓縮封存檔。請務必匯入整個封存檔，因為擷取筆記本依附於隨附的 Python 輔助模組。
2. 選用：如果您尚未透過 Terraform 或 Databricks 管理控制台，佈建跨工作區瀏覽權限和目錄權限，請開啟 `add_permissions.ipynb`，在擷取前設定存取權。在「Configuration」(設定) 儲存格中，只設定所需的布林值旗標 (所有旗標預設為 `False`)，然後執行 `add_permissions.ipynb`：
   * `GRANT_WORKSPACE_ADMIN`：將工作區管理員角色指派給服務主體，涵蓋同一區域中的所有工作區，讓擷取筆記本可以讀取工作、叢集、筆記本和端點。必須具備帳戶管理員權限的服務主體。
   * `ATTACH_CATALOGS`：探索各工作區的目錄，並將獨立目錄繫結至目前的工作區，以便資料表大小調整功能掃描這些目錄。必須具備帳戶管理員和 metastore 管理員權限的服務主體，或具備 metastore 管理員和工作區管理員權限的 PAT。
   * `GRANT_CATALOG_ACCESS`：將所有附加目錄的讀取權限，授予執行筆記本的使用者。必須具備 metastore 管理員權限。
3. 開啟擷取筆記本 (`discovery_notebook.ipynb`，僅限唯讀)，並完成所有標示為「Configuration」的儲存格，包括目標 Unity Catalog 磁碟區路徑 (`EXPORT_VOLUME_PATH`)、回溯期和驗證憑證。

   建議您盡可能使用服務主體進行驗證，而非 PAT。根據預設，`DATA_TO_EXTRACT` 中的 `data_volume` 會設為 `"on"`，這會擷取依熱門程度排序的資料表樣本大小，用於 TCO 分析。如要擷取所有資料表的儲存空間大小，且不限制資料列數量，可以將 `data_volume` 設為 `"planning"`。

### 執行擷取筆記本

將設定好的擷取筆記本附加至代管叢集，然後按一下「Run all」(全部執行)。

在約有 50,000 個資料表的典型環境中，擷取作業會在 1 小時內完成。如果環境非常大，最多可能需要 24 小時。

### 選用：監控擷取進度

擷取筆記本會在每個擷取器執行時，記錄進度和錯誤詳細資料。查看輸出訊息，瞭解正在擷取的中繼資料類別。

由於筆記本執行作業不會因非嚴重錯誤而停止，因此請在執行作業完成後，按照下列兩個步驟驗證執行作業：

1. 檢查筆記本結尾的摘要輸出內容，查看錯誤計數或缺少的資料警告 (例如發現的資料表或工作區數量少於預期)。如果摘要顯示預期的涵蓋率，您可以略過下一個步驟。
2. 複製儲存在 `EXPORT_VOLUME_PATH` 指定 Unity Catalog 磁碟區中的記錄檔，並儲存起來，以便排解問題。

### 下載擷取的資料

擷取完成後，筆記本會將擷取的中繼資料封裝成 ZIP 封存檔，並儲存在 `EXPORT_VOLUME_PATH` 指定的 Unity Catalog 磁碟區。此外，它也會將從系統資料表擷取的資料，以原始 Parquet 檔案的形式寫入同一個磁碟區。

將 Unity Catalog 目標磁碟區中產生的檔案下載到本機電腦。您可以檢查擷取的資料，並上傳至 Cloud Storage。

### Snowflake

### 需求條件

您必須符合下列規定，才能從 Snowflake 擷取中繼資料和查詢記錄：

* 可連線至 Snowflake 執行個體的機器。
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料。
* 用於儲存結果的空白 BigQuery 資料集。或者，您也可以使用 Google Cloud 控制台 UI 建立評估工作，同時建立 BigQuery 資料集。
* 對資料庫 `Snowflake` 具有 `IMPORTED PRIVILEGES` 存取權的 Snowflake 使用者。建議您建立 [`SERVICE`](https://docs.snowflake.com/en/user-guide/admin-user-management#types-of-users) 使用者，並採用金鑰組驗證機制。這樣一來，您就能安全存取 Snowflake 資料平台，不必產生多重驗證權杖。
  + 如要建立新的服務使用者，請按照[官方 Snowflake 指南](https://docs.snowflake.com/en/user-guide/key-pair-auth#configuring-key-pair-authentication)操作。您必須產生 RSA 金鑰組，並將公開金鑰指派給 Snowflake 使用者。
  + 服務使用者應具備 `ACCOUNTADMIN` 角色，或由帳戶管理員[授予對資料庫 `Snowflake` 具有 `IMPORTED PRIVILEGES` 權限的角色](https://docs.snowflake.com/en/sql-reference/account-usage#enabling-snowflake-database-usage-for-other-roles)。
  + 除了金鑰組驗證，您也可以使用密碼驗證。不過，自 2025 年 8 月起，Snowflake 會對所有使用密碼的使用者強制執行多重驗證。因此，使用遷移擷取工具時，您必須核准多重驗證推播通知。

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取器工具，從 Snowflake 資料倉儲擷取記錄和中繼資料，並儲存為兩個 ZIP 檔案。在可存取來源資料倉儲和私密金鑰檔案 `PRIVATE_KEY_PATH` 的機器上，執行下列指令：使用 `--private-key-file` 進行金鑰組驗證時，需要 `--run-mode=local`。

產生中繼資料 ZIP 檔案：

```
gcloud alpha bq migration metadata extract \
    --connector=snowflake \
    --output=gs://BUCKET/FOLDER/snowflake-metadata.zip \
    -- \
    --host HOST_NAME \
    --user USER_NAME \
    --role ROLE_NAME \
    --warehouse WAREHOUSE \
    --assessment \
    --private-key-file PRIVATE_KEY_PATH \
    --private-key-password PRIVATE_KEY_PASSWORD
```

產生含有查詢記錄的 ZIP 檔案：

```
gcloud alpha bq migration query-logs extract \
    --connector=snowflake-logs \
    --output=gs://BUCKET/FOLDER/snowflake-logs.zip \
    -- \
    --host HOST_NAME \
    --user USER_NAME \
    --role ROLE_NAME \
    --warehouse WAREHOUSE \
    --query-log-start STARTING_DATE \
    --query-log-end ENDING_DATE \
    --assessment \
    --private-key-file PRIVATE_KEY_PATH \
    --private-key-password PRIVATE_KEY_PASSWORD
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `FOLDER`：Cloud Storage bucket 中用於儲存兩個輸出檔案的資料夾。
* `HOST_NAME`：Snowflake 執行個體的主機名稱。
* `USER_NAME`：用於資料庫連線的使用者名稱，使用者必須具備[需求條件一節](#requirements-snowflake)詳述的存取權限。
* `ROLE_NAME`：(選用，但強烈建議) 執行遷移擷取工具時的使用者角色，例如 `ACCOUNTADMIN`。如果預設角色具備足夠權限，則不一定要指定角色，但指定角色可確保工作階段能存取 `SNOWFLAKE.ACCOUNT_USAGE` 結構定義。
* `WAREHOUSE`：用於執行擷取查詢的倉儲。如果您有多個虛擬倉儲，可以指定任何倉儲來執行這項查詢。使用[需求條件一節](#requirements-snowflake)詳述的存取權限執行這項查詢，即可擷取這個帳戶中的所有倉儲構件。
* `STARTING_DATE`：(選用) 用於指出查詢記錄日期範圍的開始日期，格式為 `YYYY-MM-DD`。
* `ENDING_DATE`：(選用) 用於指出查詢記錄日期範圍的結束日期，格式為 `YYYY-MM-DD`。
* `PRIVATE_KEY_PATH`：用於驗證的 RSA 私密金鑰路徑。
* `PRIVATE_KEY_PASSWORD`：(選用) 建立 RSA 私密金鑰時使用的密碼。只有在私密金鑰經過加密時，才需要提供這個值。

您也可以產生多個 ZIP 檔案，其中包含不重疊期間的查詢記錄，並提供所有檔案進行評估。

### Hadoop / Cloudera

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

**注意：**從 Cloudera Manager 擷取中繼資料時，會擷取叢集層級的使用率，以及 Apache Hadoop YARN 和 Apache Spark 工作負載，但不會擷取 Apache Hive 資料表結構定義或 SQL 查詢記錄。如果 Cloudera 叢集執行 Hive 工作負載，您也必須完成中繼資料和查詢記錄擷取步驟。詳情請參閱「[在 Cloudera 叢集中使用 Hive](#use-hive-cloudera)」。

### 需求條件

您必須具備下列條件，才能從 Cloudera 擷取中繼資料：

* 可連線至 Cloudera Manager API 的機器。
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料。
* 用於儲存結果的空白 BigQuery 資料集。或者，您也可以在建立評估工作時，建立 BigQuery 資料集。

### 擷取中繼資料和查詢記錄

1. [設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。
2. 使用遷移擷取器工具，將中繼資料和效能統計資料擷取至 ZIP 檔案：

   ```
   gcloud alpha bq migration metadata extract \
       --connector=cloudera-manager \
       --output=gs://BUCKET/cloudera-metadata.zip \
       -- \
       --user USER_NAME \
       --password PASSWORD \
       --url URL_PATH \
       --yarn-application-types "APP_TYPES" \
       --spark-history-service-names "SPARK_HISTORY_SERVICE_NAMES" \
       --pagination-page-size PAGE_SIZE \
       --start-date START_DATE \
       --end-date END_DATE \
       --assessment
   ```

   更改下列內容：

   * `BUCKET`：Cloud Storage bucket 的名稱。
   * `USER_NAME`：要連線至 Cloudera Manager 執行個體的使用者名稱。
   * `PASSWORD`：Cloudera Manager 執行個體的密碼。
   * `URL_PATH`：Cloudera Manager API 的網址路徑，例如 `https://localhost:7183/api/v55/`。
   * `APP_TYPES` (選用)：從叢集擷取的 YARN 應用程式類型，以半形逗號分隔。預設值為 `MAPREDUCE,SPARK,Oozie Launcher`。
   * `SPARK_HISTORY_SERVICE_NAMES` (選用)：Spark 記錄伺服器的服務名稱清單 (以半形逗號分隔)，用於透過 Apache Knox 查詢 Spark 事件記錄，以擷取應用程式中繼資料。如未提供，預設值為 `sparkhistory,spark3history`。
   * `PAGE_SIZE` (選用)：每個 Cloudera 回應的記錄數量。預設值為 `1000`。
   * `START_DATE` (選用)：歷來資料擷取的開始日期，採用 ISO 8601 格式，例如 `2025-05-29`。預設值為目前日期前 90 天。
   * `END_DATE` (選用)：歷來資料擷取的結束日期，採用 ISO 8601 格式，例如 `2025-05-30`。預設值為目前日期。

#### 擷取 HDFS 儲存空間中繼資料

您也可以在可存取 HDFS NameNode 的節點上，執行遷移擷取工具和 `hdfs` 連接器，分析 Apache Hadoop 分散式檔案系統 (HDFS) 的儲存空間用量、目錄結構和檔案權限。

```
gcloud alpha bq migration metadata extract \
    --connector=hdfs \
    --output=gs://BUCKET/hdfs-metadata.zip \
    -- \
    --host HDFS_NAMENODE_HOST \
    --port 8020 \
    --kerberos-auth-for-hadoop \
    --hadoop-core-site-xml CORE_SITE_XML_PATH \
    --hadoop-hdfs-site-xml HDFS_SITE_XML_PATH \
    --assessment
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱，其中包含 Cloudera Manager 中繼資料 ZIP 檔案。
* `HDFS_NAMENODE_HOST`：使用中 HDFS NameNode 的主機名稱或 IP 位址。預設通訊埠為 `8020`。
* `CORE_SITE_XML_PATH`：叢集 `core-site.xml` 檔案的路徑。例如：`/etc/hadoop/conf/core-site.xml`。
* `HDFS_SITE_XML_PATH`：叢集 `hdfs-site.xml` 檔案的路徑。例如：`/etc/hadoop/conf/hdfs-site.xml`。

#### 在 Cloudera 叢集使用 Oozie

如果您在 Cloudera 叢集中使用 Oozie，可以使用 Oozie 連接器擷取 Oozie 工作記錄。您可以搭配使用 Oozie 與 Kerberos 驗證或基本驗證。

如要進行 Kerberos 驗證，請執行下列指令：

```
kinit
gcloud alpha bq migration metadata extract \
    --connector=oozie \
    --output=gs://BUCKET/oozie-metadata.zip \
    -- \
    --url URL_PATH \
    --assessment
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `URL_PATH` (選用)：Oozie 伺服器網址路徑。如未指定網址路徑，系統會從 `OOZIE_URL` 環境變數擷取。

如要進行基本驗證，請執行下列指令：

```
gcloud alpha bq migration metadata extract \
    --connector=oozie \
    --output=gs://BUCKET/oozie-metadata.zip \
    -- \
    --user USER_NAME \
    --password PASSWORD \
    --url URL_PATH \
    --assessment
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `USER_NAME`：Oozie 使用者的名稱。
* `PASSWORD`：使用者密碼。
* `URL_PATH` (選用)：Oozie 伺服器網址路徑。如未指定網址路徑，系統會從 `OOZIE_URL` 環境變數擷取。

#### 在 Cloudera 叢集中使用 Airflow

如果您在 Cloudera 叢集中使用 Airflow，可以使用 Airflow 連接器擷取 DAG 記錄：

```
gcloud alpha bq migration metadata extract \
    --connector=airflow \
    --output=gs://BUCKET/airflow-metadata.zip \
    -- \
    --user USER_NAME \
    --password PASSWORD \
    --url URL \
    --driver "DRIVER_PATH" \
    --start-date START_DATE \
    --end-date END_DATE \
    --assessment
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `USER_NAME`：Airflow 使用者名稱。
* `PASSWORD`：使用者密碼。
* `URL`：Airflow 資料庫的 JDBC 字串。
* `DRIVER_PATH`：JDBC 驅動程式的路徑。
* `START_DATE` (選用)：擷取記錄的開始日期，採用 ISO 8601 格式。
* `END_DATE` (選用)：擷取記錄的結束日期，採用 ISO 8601 格式。

#### 在 Cloudera 叢集中使用 Hive

如果 Cloudera 叢集執行 Hive 工作負載，請完成「Hive」分頁中的步驟，擷取 Hive metastore 結構定義 (`--connector=hiveql`) 和查詢記錄 (`hadoop-migration-assessment` 記錄掛鉤)。

### Teradata

### 需求條件

* 連線至來源 Teradata 資料倉儲的機器。遷移評估支援 Teradata 15 以上版本，且僅支援地端部署版本的 Teradata VantageCore。不支援 Teradata VantageCloud。
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料
* 用於儲存結果的空白 BigQuery 資料集
* 資料集的讀取權限，以便查看結果
* 建議：使用遷移擷取工具存取系統資料表時，具備來源資料庫的管理員層級存取權

#### 需求：啟用記錄功能

遷移擷取器工具會擷取三種記錄：查詢記錄、公用程式記錄和資源用量記錄。您必須啟用下列類型的記錄，才能查看更詳盡的洞察資訊：

* **查詢記錄：**從檢視表 `dbc.QryLogV` 和資料表 `dbc.DBQLSqlTbl` 擷取。[指定 `WITH SQL` 選項](https://docs.teradata.com/r/Enterprise_IntelliFlex_VMware/Database-Administration/Tracking-Query-Behavior-with-Database-Query-Logging-Operational-DBAs/SQL-Statements-to-Control-Logging/WITH-Logging-Options)，啟用記錄功能。
* **公用程式記錄：**從 `dbc.DBQLUtilityTbl` 資料表擷取。[指定 `WITH UTILITYINFO` 選項](https://docs.teradata.com/r/Enterprise_IntelliFlex_VMware/Database-Administration/Tracking-Query-Behavior-with-Database-Query-Logging-Operational-DBAs/SQL-Statements-to-Control-Logging/WITH-Logging-Options)，啟用記錄功能。
* **資源用量記錄：**從 `dbc.ResUsageScpu` 和 `dbc.ResUsageSpma` 資料表擷取。為這兩個資料表[啟用 RSS 記錄功能](https://docs.teradata.com/r/Enterprise_IntelliFlex_VMware/Resource-Usage-Macros-and-Tables/Resource-Usage-and-Procedures/Enabling-RSS-Logging)。

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何設定及使用遷移擷取器工具，請參閱「[產生用於翻譯和評估的中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取工具，從 Teradata 資料倉儲擷取記錄和中繼資料，並儲存為兩個 ZIP 檔案。在可存取來源資料倉儲的機器上執行下列指令，即可產生檔案。

產生中繼資料 ZIP 檔案：

```
gcloud alpha bq migration metadata extract \
    --connector=teradata \
    --output=gs://BUCKET/teradata-metadata.zip \
    -- \
    --database DATABASES \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --assessment \
    --user USER \
    --password
```

**注意：**`teradata` 連接器可視需要使用 `--database` 旗標。如果省略，系統會擷取所有資料庫的中繼資料。這個旗標僅適用於 `teradata` 連接器，不適用於 `teradata-logs`。

產生含有查詢記錄的 ZIP 檔案：

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --assessment \
    --user USER \
    --password
```

**注意：**使用 `teradata-logs` 連接器擷取查詢記錄時，不會使用 `--database` 旗標。系統一律會擷取所有資料庫的查詢記錄。

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASES`：(選用) 要擷取的資料庫名稱清單，以半形逗號分隔。如未提供，系統會擷取所有資料庫。
* `PATH`：這個連線要使用的驅動程式 JAR 檔案絕對或相對路徑。
* `HOST`：主機位址。
* `USER`：用於資料庫連線的使用者名稱。

在本機模式 (`--run-mode=local`) 下執行時，`--password` 會提示您輸入密碼，但不會將密碼顯示在終端機上。

根據預設，系統會從檢視表 `dbc.QryLogV` 和資料表 `dbc.DBQLSqlTbl` 擷取查詢記錄。如需從其他位置擷取查詢記錄，可以使用 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標指定資料表或檢視表的名稱。

**提示：**如要提升 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標指定資料表的彙整效能，您可以在 `JOIN` 條件中加入 `DATE` 類型的額外資料欄。這個資料欄必須在兩個資料表中定義，且必須是分區主索引的一部分。如要加入這個資料欄，請使用 `-Dteradata-logs.log-date-column` 旗標。

根據預設，公用程式記錄會從資料表 `dbc.DBQLUtilityTbl` 擷取。如要從其他位置擷取公用程式記錄，可以使用 `-Dteradata-logs.utility-logs-table` 旗標指定資料表名稱。

根據預設，系統會從 `dbc.ResUsageScpu` 和 `dbc.ResUsageSpma` 資料表擷取資源用量記錄。如需從其他位置擷取資源用量記錄，可以使用 `-Dteradata-logs.res-usage-scpu-table` 和 `-Dteradata-logs.res-usage-spma-table` 旗標指定資料表名稱。

例如：

### Bash

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --assessment \
    --user USER \
    --password \
    -Dteradata-logs.query-logs-table=pdcrdata.QryLogV_hst \
    -Dteradata-logs.sql-logs-table=pdcrdata.DBQLSqlTbl_hst \
    -Dteradata-logs.log-date-column=LogDate \
    -Dteradata-logs.utility-logs-table=pdcrdata.DBQLUtilityTbl_hst \
    -Dteradata-logs.res-usage-scpu-table=pdcrdata.ResUsageScpu_hst \
    -Dteradata-logs.res-usage-spma-table=pdcrdata.ResUsageSpma_hst
```

### Windows PowerShell

```
gcloud alpha bq migration query-logs extract `
    --connector=teradata-logs `
    --output=gs://BUCKET/teradata-logs.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --assessment `
    --user USER `
    --password `
    "-Dteradata-logs.query-logs-table=pdcrdata.QryLogV_hst" `
    "-Dteradata-logs.sql-logs-table=pdcrdata.DBQLSqlTbl_hst" `
    "-Dteradata-logs.log-date-column=LogDate" `
    "-Dteradata-logs.utility-logs-table=pdcrdata.DBQLUtilityTbl_hst" `
    "-Dteradata-logs.res-usage-scpu-table=pdcrdata.ResUsageScpu_hst" `
    "-Dteradata-logs.res-usage-spma-table=pdcrdata.ResUsageSpma_hst"
```

根據預設，遷移擷取器工具會擷取過去七天的查詢記錄。Google 建議您提供至少兩週的查詢記錄，以便查看更詳盡的洞察資料。您可以使用 `--query-log-start` 和 `--query-log-end` 旗標指定自訂時間範圍。例如：

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --assessment \
    --user USER \
    --password \
    --query-log-start "2023-01-01 00:00:00" \
    --query-log-end "2023-01-15 00:00:00"
```

您也可以產生多個 ZIP 檔案，其中包含涵蓋不同期間的查詢記錄，並提供所有檔案進行評估。

### Redshift

### 需求條件

* 連線至來源 Amazon Redshift 資料倉儲的機器
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料
* 用於儲存結果的空白 BigQuery 資料集
* 資料集的讀取權限，以便查看結果
* 建議：使用遷移擷取工具存取系統資料表時，請以超級使用者身分存取資料庫

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取器工具，從 Amazon Redshift 資料倉儲擷取記錄和中繼資料，並儲存為兩個 ZIP 檔案。在可存取來源資料倉儲的機器上執行下列指令，即可產生檔案。

產生中繼資料 ZIP 檔案：

```
gcloud alpha bq migration metadata extract \
    --connector=redshift \
    --output=gs://BUCKET/redshift-metadata.zip \
    -- \
    --database DATABASE \
    --host HOST.REGION.redshift.amazonaws.com \
    --assessment \
    --user USER \
    --password
```

產生含有查詢記錄的 ZIP 檔案：

```
gcloud alpha bq migration query-logs extract \
    --connector=redshift-raw-logs \
    --output=gs://BUCKET/redshift-logs.zip \
    -- \
    --database DATABASE \
    --host HOST.REGION.redshift.amazonaws.com \
    --assessment \
    --user USER \
    --password
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASE`：要連線的資料庫名稱。
* `HOST`：Amazon Redshift 叢集端點主機前置字串。
* `REGION`：Amazon Redshift 叢集的 AWS 區域。
* `USER`：用於資料庫連線的使用者名稱。

根據預設，Amazon Redshift 會儲存三到五天的查詢記錄。

根據預設，遷移擷取器工具會擷取過去七天的查詢記錄。

Google 建議您提供至少兩週的查詢記錄，以便查看更詳盡的洞察資料。您可能需要在兩週內執行遷移擷取工具數次，才能獲得最佳結果。您可以使用 `--query-log-start` 和 `--query-log-end` 旗標指定自訂範圍。例如：

```
gcloud alpha bq migration query-logs extract \
    --connector=redshift-raw-logs \
    --output=gs://BUCKET/redshift-logs.zip \
    -- \
    --database DATABASE \
    --host HOST.REGION.redshift.amazonaws.com \
    --assessment \
    --user USER \
    --password \
    --query-log-start "2023-01-01 00:00:00" \
    --query-log-end "2023-01-02 00:00:00"
```

您也可以產生多個 ZIP 檔案，其中包含涵蓋不同期間的查詢記錄，並提供所有檔案進行評估。

**注意：**在本機模式 (`--run-mode=local`) 執行 `--password` 時，系統會提示您輸入密碼，但不會在終端機顯示密碼。查看報表時，請確認叢集大小詳細資料，因為使用 `--password` 擷取資料時，不會從 AWS API 收集叢集設定中繼資料。

### Redshift Serverless

**預先發布版：**Amazon Redshift Serverless 的 BigQuery 遷移作業評估功能目前處於[預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages)階段。如要使用這項功能，您必須加入許可清單。如要申請存取權，請填寫[申請表](https://docs.google.com/forms/d/e/1FAIpQLScr8inhgfdAFg5phMFjs9TQRTDuucmQ3vACzKgtRGmjmqlzdA/viewform?hl=zh-tw)，或傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

### 需求條件

* 一部機器，已連結至來源 Amazon Redshift Serverless 資料倉儲
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料
* 用於儲存結果的空白 BigQuery 資料集
* 資料集的讀取權限，以便查看結果
* 建議：使用遷移擷取工具存取系統資料表時，請以超級使用者身分存取資料庫

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取器工具，從 Amazon Redshift Serverless 命名空間擷取用量記錄和中繼資料，並儲存為兩個 ZIP 檔案。在可存取來源資料倉儲的機器上執行下列指令，即可產生檔案。

生成中繼資料 ZIP 檔案 (對 Amazon Redshift Serverless 執行 `--connector=redshift` 時，請省略 `--assessment`)：

```
gcloud alpha bq migration metadata extract \
    --connector=redshift \
    --output=gs://BUCKET/redshift-metadata.zip \
    -- \
    --database DATABASE \
    --host HOST.REGION.redshift-serverless.amazonaws.com \
    --user USER \
    --password
```

產生含有查詢記錄的 ZIP 檔案：

```
gcloud alpha bq migration query-logs extract \
    --connector=redshift-serverless-logs \
    --output=gs://BUCKET/redshift-serverless-logs.zip \
    -- \
    --database DATABASE \
    --host HOST.REGION.redshift-serverless.amazonaws.com \
    --assessment \
    --user USER \
    --password
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASE`：要連線的資料庫名稱。
* `HOST`：Amazon Redshift Serverless 端點主機前置字串。
* `REGION`：Amazon Redshift Serverless 工作群組的 AWS 區域。
* `USER`：用於資料庫連線的使用者名稱。

在本機模式 (`--run-mode=local`) 下執行時，`--password` 會提示您輸入密碼，但不會將密碼顯示在終端機上。

Amazon Redshift Serverless 會將用量記錄保留七天。如果需要更廣的範圍，Google 建議您在較長的時間內多次擷取資料。

### Oracle / Oracle Exadata

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

### 需求條件

您必須符合下列規定，才能從 Oracle 和 Oracle Exadata 擷取中繼資料和查詢記錄：

* Oracle 資料庫必須是 11g R1 以上版本。
* 可連線至 Oracle 執行個體的機器。
* Java 11 以上版本。
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料。
* 用於儲存結果的空白 BigQuery 資料集。或者，您也可以使用 Google Cloud 控制台 UI 建立評估工作，同時建立 BigQuery 資料集。
* 具備 SYSDBA 權限的 Oracle 一般使用者。

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取器工具，將中繼資料和效能統計資料擷取至 ZIP 檔案。根據預設，系統會從 Oracle AWR 擷取統計資料，這需要 Oracle Tuning and Diagnostics Pack。如果無法取得這項資料，遷移擷取器工具會改用 STATSPACK。`oracle-stats` 連接器也支援 Oracle Exadata。

如果是多租戶資料庫，則必須在根容器中執行遷移擷取器工具。如果在其中一個可插式資料庫中執行，會導致缺少其他可插式資料庫的效能統計資料和中繼資料。

產生中繼資料 ZIP 檔案：

```
gcloud alpha bq migration metadata extract \
    --connector=oracle-stats \
    --output=gs://BUCKET/oracle-stats.zip \
    -- \
    --host HOST_NAME \
    --port PORT \
    --oracle-service SERVICE_NAME \
    --assessment \
    --user USER_NAME \
    --password
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `HOST_NAME`：Oracle 執行個體的主機名稱。
* `PORT`：連線通訊埠編號。預設值為 1521。
* `SERVICE_NAME`：連線要使用的 Oracle 服務名稱。
* `USER_NAME`：用於連線至 Oracle 執行個體的使用者名稱。使用者必須具備[需求條件一節](#requirements-oracle)詳述的存取權限。

### Apache Hive

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

### 需求條件

* 一部連至來源 Apache Hive 資料倉儲的機器 (BigQuery 遷移作業評估支援 Tez 和 MapReduce 上的 Hive，以及 2.2 至 3.1 之間的 Apache Hive 版本)
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料
* 用於儲存結果的空白 BigQuery 資料集
* 資料集的讀取權限，以便查看結果
* 來源 Apache Hive 資料倉儲的存取權，以便設定查詢記錄擷取作業
* 最新的資料表、分區和資料欄統計資料

BigQuery 遷移作業評估會使用資料表、分區和資料欄統計資料，進一步瞭解 Apache Hive 資料倉儲，並提供詳盡的洞察資訊。如果來源 Apache Hive 資料倉儲中的 `hive.stats.autogather` 設定設為 `false`，Google 建議您先啟用這項設定或手動更新統計資料，再執行遷移擷取工具。

### 擷取中繼資料和查詢記錄

開始之前，請先[設定中繼資料擷取](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#install-dumper)。如要進一步瞭解如何使用遷移擷取器工具，請參閱「[產生翻譯和評估中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

使用遷移擷取器工具，從 Hive 資料倉儲產生中繼資料，並儲存為 ZIP 檔案。

#### 不需驗證

如要產生中繼資料 ZIP 檔案，請在可存取來源資料倉儲的機器上執行下列指令：

```
gcloud alpha bq migration metadata extract \
    --connector=hiveql \
    --output=gs://BUCKET/hive-metadata.zip \
    -- \
    --database DATABASE \
    --host hive.cluster.host \
    --port 9083 \
    --assessment
```

#### 使用 Kerberos 驗證

如要向 metastore 進行驗證，請以有權存取 Apache Hive metastore 的使用者身分登入，並產生 Kerberos 票證。接著，使用下列指令在本機模式 (`--run-mode=local`) 產生中繼資料 ZIP 檔案：

```
JAVA_OPTS="-Djavax.security.auth.useSubjectCredsOnly=false" \
    gcloud alpha bq migration metadata extract \
        --connector=hiveql \
        --output=gs://BUCKET/hive-metadata.zip \
        --run-mode=local \
        -- \
        --database DATABASE \
        --host hive.cluster.host \
        --port 9083 \
        --hive-kerberos-url PRINCIPAL/HOST \
        -Dhiveql.rpc.protection=HADOOP_RPC_PROTECTION \
        --assessment
```

更改下列內容：

* `BUCKET`：Cloud Storage bucket 的名稱。
* `DATABASE` (選用)：以半形逗號分隔的資料庫名稱清單，例如 `--database db1,db2`。您可以省略 `--database` 旗標，擷取叢集中的所有資料庫。擷取整個叢集目錄，可確保擷取所有資料表和跨資料庫依附元件，讓您執行更全面的遷移評估。
* `PRINCIPAL`：票證核發對象的 Kerberos 主體。
* `HOST`：票證核發對象的 Kerberos 主機名稱。
* `HADOOP_RPC_PROTECTION`：簡易驗證和安全防護層 (SASL) 設定層級的保護品質 (QOP)，等於 `/etc/hadoop/conf/core-site.xml` 檔案中 `hadoop.rpc.protection` 參數的值，可為下列其中一個值：

  + `authentication`
  + `integrity`
  + `privacy`

### 使用 `hadoop-migration-assessment` 記錄掛鉤擷取查詢記錄

`hadoop-migration-assessment` 記錄掛鉤 (`MigrationAssessmentLoggingHook`) 會在查詢即時執行時攔截並記錄查詢。不會擷取安裝記錄掛鉤前執行的歷史查詢。

* 如要進行初始測試或產生報表，建議您執行記錄掛鉤幾個小時，確認 `.avro` 檔案已在設定的基本目錄中產生，例如 `hdfs://tmp/logs/` 或 `/tmp/logs/hive/`。
* 如要評估正式環境遷移作業，建議您執行記錄掛鉤一到兩週，擷取完整的業務週期 (包括每週或月底批次工作)，以便準確瞭解工作負載並行、查詢頻率和運算規模。

如要擷取查詢記錄，請按照下列步驟操作：

1. [上傳 `hadoop-migration-assessment` 記錄掛鉤](#upload-hadoop-hive-hook)。
2. [設定記錄掛鉤屬性](#configure-properties)。
3. [驗證記錄掛鉤](#verify-hive-hook)。

#### 上傳 `hadoop-migration-assessment` 記錄掛鉤

1. 下載 [`hadoop-migration-assessment` 查詢記錄擷取記錄掛鉤](https://github.com/google/hadoop-migration-assessment-tools/releases/latest)，其中包含 Hive 記錄掛鉤 JAR 檔案。
2. 解壓縮 JAR 檔案。

   如需稽核工具，確保符合法規遵循要求，請查看 [`hadoop-migration-assessment` 記錄掛鉤 GitHub 存放區](https://github.com/google/hadoop-migration-assessment-tools)中的原始碼，並自行編譯二進位檔。
3. 將 JAR 檔案複製到所有要啟用查詢記錄的叢集上的輔助程式庫資料夾。視供應商而定，您必須在叢集設定中找到輔助程式庫資料夾，並將 JAR 檔案轉移至 Hive 叢集上的輔助程式庫資料夾。
4. 設定 `hadoop-migration-assessment` 記錄掛鉤的設定屬性。視 Hadoop 供應商而定，您可能需要使用 UI 控制台編輯叢集設定。請修改 `/etc/hive/conf/hive-site.xml` 檔案，或使用設定管理員套用設定。

#### 設定屬性

如果下列設定鍵已有其他值，請使用半形逗號 (`,`) 附加設定。如要設定 `hadoop-migration-assessment` 記錄掛鉤，必須進行下列設定：

* `hive.exec.failure.hooks`：`com.google.cloud.bigquery.dwhassessment.hooks.MigrationAssessmentLoggingHook`
* `hive.exec.post.hooks`：`com.google.cloud.bigquery.dwhassessment.hooks.MigrationAssessmentLoggingHook`
* `hive.exec.pre.hooks`：`com.google.cloud.bigquery.dwhassessment.hooks.MigrationAssessmentLoggingHook`
* `hive.aux.jars.path`：加入記錄掛鉤 JAR 檔案的路徑，例如 `file:///HiveMigrationAssessmentQueryLogsHooks_deploy.jar`。
* `dwhassessment.hook.base-directory`：查詢記錄輸出資料夾的路徑。例如：`hdfs://tmp/logs/`。
* 您也可以視需要進行下列設定：

  + `dwhassessment.hook.queue.capacity`：查詢事件記錄執行緒的佇列容量。預設值為 `64`。
  + `dwhassessment.hook.rollover-interval`：必須執行檔案輪替的頻率。例如：`600s`。預設值為 3600 秒 (1 小時)。
  + `dwhassessment.hook.rollover-eligibility-check-interval`：在背景觸發檔案換用資格檢查的頻率。例如，`600s`。預設值為 600 秒 (10 分鐘)。

**重要事項：**您必須重新啟動 Hive 服務，才能套用設定變更。

#### 驗證記錄掛鉤

重新啟動 `hive-server2` 程序後，請執行測試查詢並分析偵錯記錄檔。您會看到以下訊息：

```
Logger successfully started, waiting for query events. Log directory is '[dwhassessment.hook.base-directory value]'; rollover interval is '60' minutes;
rollover eligibility check is '10' minutes
```

記錄掛鉤會在設定的資料夾中，建立依日期分區的子資料夾。在 `dwhassessment.hook.rollover-interval` 間隔或 `hive-server2` 程序終止後，含有查詢事件的 Avro 檔案會顯示在該資料夾中。您可以在偵錯記錄檔中尋找類似訊息，查看變換作業的狀態：

```
Updated rollover time for logger ID 'my_logger_id' to '2023-12-25T10:15:30'
```

```
Performed rollover check for logger ID 'my_logger_id'. Expected rollover time
is '2023-12-25T10:15:30'
```

系統會按照指定的時間間隔或在日期變更時進行變換。日期變更時，記錄掛鉤也會為該日期建立新的子資料夾。

您也可以產生包含不同 Hive 叢集查詢記錄的資料夾，並將這些資料夾全部提供給單一評估作業。

### Informatica

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

### 需求條件

* 具備 Informatica PowerCenter Repository Manager 用戶端的存取權
* 具備 Cloud Storage bucket 的 Google Cloud 帳戶，用於儲存資料。
* 用於儲存結果的空白 BigQuery 資料集。或者，您也可以在使用 Google Cloud 控制台建立評估工作時，建立 BigQuery 資料集。

#### 規定：匯出物件檔案

您可以使用 Informatica PowerCenter Repository Manager GUI 匯出物件檔案。詳情請參閱「[匯出物件的步驟](https://docs.informatica.com/data-integration/powercenter/10-5-8/repository-guide/exporting-and-importing-objects/steps-to-export-objects.html)」

或者，您也可以執行 `pmrep` 指令，按照下列步驟匯出物件檔案：

1. 執行 [`pmrep connect`](https://docs.informatica.com/data-integration/common-content-for-data-integration/10-5-6/command-reference/pmrep-command-reference/connect.html) 指令，連線至存放區：

```
  pmrep connect -r `REPOSITORY_NAME` -d `DOMAIN_NAME` -n `USERNAME` -x `PASSWORD`
```

更改下列內容：

* `REPOSITORY_NAME`：要連線的存放區名稱
* `DOMAIN_NAME`：存放區的網域名稱
* `USERNAME`：用於連線至存放區的使用者名稱
* `PASSWORD`：使用者名稱的密碼

1. 連線至存放區後，請使用 [`pmrep objectexport`](https://docs.informatica.com/data-integration/common-content-for-data-integration/10-5-6/command-reference/pmrep-command-reference/objectexport.html) 指令匯出所需物件：

```
  pmrep objectexport -n `OBJECT_NAME` -o `OBJECT_TYPE` -f `FOLDER_NAME` -u `OUTPUT_FILE_NAME.xml`
```

更改下列內容：

* `OBJECT_NAME`：要匯出的特定物件名稱
* `OBJECT_TYPE`：指定物件的物件類型
* `FOLDER_NAME`：資料夾名稱，內含要匯出的物件
* `OUTPUT_FILE_NAME`：包含物件資訊的 XML 檔案名稱

## 將中繼資料和查詢記錄上傳至 Cloud Storage

從資料倉儲擷取中繼資料和查詢記錄後，您可以將檔案上傳至 Cloud Storage bucket，繼續進行遷移評估。

**重要事項：**在 Google Cloud 控制台執行評估時，BigQuery 遷移作業評估工作流程會在 Cloud Storage bucket 所在位置執行，該 bucket 包含您的檔案。執行下列步驟時，請將檔案上傳至[支援位置](#supported_locations)中的 bucket。

### Databricks

將 Discovery 筆記本產生的中繼資料 ZIP 封存檔和 Parquet 檔案，上傳至 Cloud Storage bucket 中的資料夾。將檔案上傳至 Cloud Storage 時，必須符合下列規定：

* 請上傳 Discovery 筆記本產生的 ZIP 封存檔，請勿解壓縮 ZIP 檔案。如果資料經過修改 (例如匿名化或模糊處理)，請確認資料未遭截斷，且資料格式未變更。
* 確認中繼資料 ZIP 封存檔中所有檔案解壓縮後的總大小不超過 50 GB。
* 確認 Cloud Storage bucket 和目標 BigQuery 資料集位於相容的[位置](https://docs.cloud.google.com/storage/docs/locations?hl=zh-tw)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Snowflake

如果您將擷取輸出內容寫入本機路徑，而非使用 `--output` 直接寫入 Cloud Storage，請將中繼資料和查詢記錄 ZIP 檔案上傳至 Cloud Storage bucket。將這些檔案上傳至 Cloud Storage 時，必須符合下列規定：

* 中繼資料 ZIP 檔案中所有檔案解壓縮後的總大小不得超過 50 GB。
* 中繼資料 ZIP 檔案和含有查詢記錄的 ZIP 檔案必須上傳至 Cloud Storage 資料夾。如果您有多個 ZIP 檔案，且內含不重疊的查詢記錄，則可全部上傳。
* 所有檔案都必須上傳至同一個 Cloud Storage 資料夾。
* 您必須上傳所有中繼資料和查詢記錄 ZIP 檔案，且檔案必須與遷移擷取工具輸出的檔案完全相同。請勿擷取、合併或以其他方式修改。
* 所有查詢記錄檔案解壓縮後的總大小必須小於 5 TB。
* 確認 Cloud Storage bucket 位於[支援的位置](#supported_locations)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Hadoop / Cloudera

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

如果您將 Cloudera Manager 擷取輸出內容寫入本機路徑，而非使用 `--output` 直接寫入 Cloud Storage，請將 ZIP 檔案 (例如 `cloudera-metadata.zip`) 上傳至 Cloud Storage bucket，並符合下列要求：

* ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。
* 如果是 Hadoop 和 Cloudera，遷移評估工具一次只能接受一個 ZIP 檔案。指定的 Cloud Storage bucket 路徑只能包含一個 ZIP 檔案。
* 確認 Cloud Storage bucket 位於[支援的位置](#supported_locations)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Teradata

如果您使用 `--output` 將擷取輸出內容寫入本機路徑，而非直接寫入 Cloud Storage，請將中繼資料和一或多個包含查詢記錄的 ZIP 檔案上傳至 Cloud Storage bucket。

所有包含查詢記錄的 ZIP 檔案中的項目會分為下列幾種：

* 查詢前置字串為 `query_history_` 的記錄檔。
* 前置字串為 `utility_logs_`、`dbc.ResUsageScpu_` 和 `dbc.ResUsageSpma_` 的時間序列檔案。

將這些檔案上傳至 Cloud Storage 時，必須符合下列規定：

* 所有查詢記錄檔案的未壓縮總大小上限為 5 TB。所有時間序列檔案的未壓縮總大小上限為 1 TB。
* ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。
* 如果查詢記錄封存在其他資料庫，請使用 `-Dteradata-logs.query-logs-table` 和 `-Dteradata-logs.sql-logs-table` 旗標指定資料表或檢視表的名稱。詳情請參閱「[從資料倉儲擷取中繼資料和查詢記錄](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw#teradata)」。
* 確認 Cloud Storage bucket 位於[支援的位置](#supported_locations)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Redshift

如果您使用 `--output` 將擷取輸出內容寫入本機路徑，而非直接寫入 Cloud Storage，請將中繼資料和一或多個包含查詢記錄的 ZIP 檔案上傳至 Cloud Storage bucket。

所有包含查詢記錄的 ZIP 檔案中的項目會分為下列幾種：

* 前置字串為 `querytext_` 和 `ddltext_` 的查詢記錄檔案。
* 前置字串為 `query_queue_info_`、`wlm_query_` 和 `querymetrics_` 的時間序列檔案。

將這些檔案上傳至 Cloud Storage 時，必須符合下列規定：

* 所有查詢記錄檔案的未壓縮總大小上限為 5 TB。所有時間序列檔案的未壓縮總大小上限為 1 TB。
* ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。
* 確認 Cloud Storage bucket 位於[支援的位置](#supported_locations)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Redshift Serverless

**預先發布版：**Amazon Redshift Serverless 的 BigQuery 遷移作業評估功能目前處於[預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages)階段。如要使用這項功能，您必須加入許可清單。如要申請存取權，請填寫[申請表](https://docs.google.com/forms/d/e/1FAIpQLScr8inhgfdAFg5phMFjs9TQRTDuucmQ3vACzKgtRGmjmqlzdA/viewform?hl=zh-tw)，或傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

如果您將擷取輸出內容寫入本機路徑，而非使用 `--output` 直接寫入 Cloud Storage，請將中繼資料和一或多個包含查詢記錄的 ZIP 檔案上傳至 Cloud Storage bucket。如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Oracle / Oracle Exadata

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

如果您將擷取輸出內容寫入本機路徑，而非使用 `--output` 直接寫入 Cloud Storage，請將 ZIP 檔案 (例如 `oracle-stats.zip`) 上傳至 Cloud Storage bucket，並符合下列要求：

* ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。
* 如果是 Oracle 和 Oracle Exadata，遷移評估工具一次只能接受一個 ZIP 檔案。Cloud Storage bucket 的指定路徑一次只能接受一個 ZIP 檔案。
* 確認 Cloud Storage bucket 位於[支援的位置](#supported_locations)。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

### Apache Hive

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

將一或多個 Hive 叢集的中繼資料和查詢記錄資料夾，上傳至 Cloud Storage bucket。如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

中繼資料 ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。

您可以使用 [Cloud Storage 連接器](https://docs.cloud.google.com/dataproc/docs/concepts/connectors/cloud-storage?hl=zh-tw#non-clusters)，將查詢記錄直接複製到 Cloud Storage 資料夾。含有查詢記錄子資料夾的資料夾，必須上傳至與中繼資料 ZIP 檔案相同的 Cloud Storage 資料夾。

查詢記錄資料夾包含前置字元為 `dwhassessment_` 的查詢記錄檔案。所有查詢記錄檔案的未壓縮總大小上限為 5 TB。

### Informatica

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

將含有 Informatica XML 存放區物件的 ZIP 檔案上傳至 Cloud Storage bucket。這個 ZIP 檔案也必須包含 `compilerworks-metadata.yaml` 檔案，其中包含下列內容：

```
  product:
    arguments: "ConnectorArguments{connector=informatica, assessment=true}"
```

ZIP 檔案中所有檔案解壓縮後的總大小上限為 50 GB。

如要進一步瞭解如何建立 bucket 及將檔案上傳至 Cloud Storage，請參閱「[建立 bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)」和「[從檔案系統上傳物件](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)」。

## 執行 BigQuery 遷移作業評估

請按照下列步驟執行 BigQuery 遷移作業評估。這些步驟假設您已按照上一節所述，將中繼資料檔案上傳至 Cloud Storage bucket。

### 所需權限

如要啟用 BigQuery Migration Service，您必須具備下列 Identity and Access Management (IAM) 權限：

* `resourcemanager.projects.get`
* `resourcemanager.projects.update`
* `serviceusage.services.enable`
* `serviceusage.services.get`

如要存取及使用 BigQuery 遷移服務，您必須具備下列專案權限：

* `bigquerymigration.workflows.create`
* `bigquerymigration.workflows.get`
* `bigquerymigration.workflows.list`
* `bigquerymigration.workflows.delete`
* `bigquerymigration.subtasks.get`
* `bigquerymigration.subtasks.list`

**注意：**您只能使用 Google Cloud CLI 設定具有 `bigquerymigration.*` 前置字元的權限和角色。如要瞭解如何設定及使用 Google Cloud CLI，請參閱「[gcloud CLI 工具總覽](https://docs.cloud.google.com/sdk/gcloud?hl=zh-tw)」。

如要執行 BigQuery 遷移服務，您需要下列額外權限。

* 輸入和輸出檔案的 Cloud Storage bucket 存取權限：

  + 來源 Cloud Storage bucket 的 `storage.objects.get`
  + 來源 Cloud Storage bucket 的 `storage.objects.list`
  + 目的地 Cloud Storage bucket 的 `storage.objects.create`
  + 目的地 Cloud Storage bucket 的 `storage.objects.delete`
  + 目的地 Cloud Storage bucket 的 `storage.objects.update`
  + `storage.buckets.get`
  + `storage.buckets.list`
* 具備讀取及更新 BigQuery 資料集的權限，BigQuery 移轉服務會將結果寫入該資料集：

  + `bigquery.datasets.update`
  + `bigquery.datasets.get`
  + `bigquery.datasets.create`
  + `bigquery.datasets.delete`
  + `bigquery.jobs.create`
  + `bigquery.jobs.delete`
  + `bigquery.jobs.list`
  + `bigquery.jobs.update`
  + `bigquery.tables.create`
  + `bigquery.tables.get`
  + `bigquery.tables.getData`
  + `bigquery.tables.list`
  + `bigquery.tables.updateData`

如要與使用者共用數據分析報表，您必須授予下列角色：

* `roles/bigquery.dataViewer`
* `roles/bigquery.jobUser`

以下範例說明如何將必要角色授予要共用報表的使用者：

```
gcloud projects add-iam-policy-binding \
  PROJECT \
  --member=user:REPORT_VIEWER_EMAIL \
  --role=roles/bigquery.dataViewer

gcloud projects add-iam-policy-binding \
  PROJECT \
  --member=user:REPORT_VIEWER_EMAIL \
  --role=roles/bigquery.jobUser
```

更改下列內容：

* `PROJECT`：使用者所在的專案
* `REPORT_VIEWER_EMAIL`：報表共用對象的電子郵件地址

### 建立評估專案

建議您建立及設定新專案，以便執行遷移評估。您可以使用下列指令碼建立新的 Google Cloud 專案，並指派執行評估作業所需的所有權限和角色：

```
#!/bin/bash

# --- Configuration ---
# Replace with your desired project ID, the email of the user that runs
# the assessment, and your organization ID.
export PROJECT_ID="PROJECT_ID"
export ASSESSMENT_RUNNER_EMAIL="RUNNER_EMAIL"
export ORGANIZATION_ID="ORGANIZATION_ID"


# --- Project Creation ---
echo "Creating project: $PROJECT_ID"
gcloud projects create $PROJECT_ID --organization=$ORGANIZATION_ID

# Set the new project as the default for subsequent gcloud commands
gcloud config set project $PROJECT_ID

# --- IAM Role Creation ---
echo "Creating custom role 'BQMSrole' in project $PROJECT_ID"
gcloud iam roles create BQMSrole \
  --project=$PROJECT_ID \
  --title=BQMSrole \
  --permissions=bigquerymigration.subtasks.get,bigquerymigration.subtasks.list,bigquerymigration.workflows.create,bigquerymigration.workflows.get,bigquerymigration.workflows.list,bigquerymigration.workflows.delete,resourcemanager.projects.update,resourcemanager.projects.get,serviceusage.services.enable,serviceusage.services.get,storage.objects.get,storage.objects.list,storage.objects.create,storage.objects.delete,storage.objects.update,bigquery.datasets.get,bigquery.datasets.update,bigquery.datasets.create,bigquery.datasets.delete,bigquery.tables.get,bigquery.tables.create,bigquery.tables.updateData,bigquery.tables.getData,bigquery.tables.list,bigquery.jobs.create,bigquery.jobs.update,bigquery.jobs.list,bigquery.jobs.delete,storage.buckets.list,storage.buckets.get

# --- IAM Policy Binding for Assessment Runner ---
echo "Granting IAM roles to the assessment runner: $ASSESSMENT_RUNNER_EMAIL"

# Grant the custom BQMSrole to the assessment runner user
gcloud projects add-iam-policy-binding \
  $PROJECT_ID \
  --member=user:$ASSESSMENT_RUNNER_EMAIL \
  --role=projects/$PROJECT_ID/roles/BQMSrole

# Grant the BigQuery Data Viewer role to the assessment runner user
gcloud projects add-iam-policy-binding \
  $PROJECT_ID \
  --member=user:$ASSESSMENT_RUNNER_EMAIL \
  --role=roles/bigquery.dataViewer

# Grant the BigQuery Job User role to the assessment runner user
gcloud projects add-iam-policy-binding \
  $PROJECT_ID \
  --member=user:$ASSESSMENT_RUNNER_EMAIL \
  --role=roles/bigquery.jobUser

echo "Project $PROJECT_ID created and configured for BigQuery Migration Assessment."
echo "Assessment Runner: $ASSESSMENT_RUNNER_EMAIL"
```

更改下列內容：

* `PROJECT_ID`：新專案 ID 的名稱
* `RUNNER_EMAIL`：執行遷移評估作業的使用者電子郵件地址
* `ORGANIZATION_ID`：組織 ID。例如：`123456789012`

### 支援的地區

所有 BigQuery 位置都支援 BigQuery 遷移作業評估功能。如需 BigQuery 位置清單，請參閱「[支援的位置](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw#supported_locations)」。

在 Google Cloud 控制台中，您不必選取工作流程位置。BigQuery 遷移作業評估工作流程會在您選為輸入路徑的 Cloud Storage bucket 位置執行，因此 bucket 的位置必須是單一區域 (例如 `us-central1`)，或是 `US` 或 `EU` 多區域。舉例來說，`us-central1` bucket 中的檔案會在 `us-central1` 評估，`US` 多區域 bucket 中的檔案則會在 `US` 多區域評估。

如果 bucket 的位置代碼是[雙區域](https://docs.cloud.google.com/storage/docs/locations?hl=zh-tw#location-dr)位置 (例如 `NAM4`) 或 `ASIA` 多區域，則不支援做為Google Cloud 控制台中的輸入路徑，且「Path to input files」(輸入檔案的路徑) 欄位會顯示錯誤。如果檔案位於不支援的值區，請先將檔案複製到單一區域、`US` 或 `EU` 的值區，再執行評估作業。

目的地 BigQuery 資料集必須與 bucket 位於相同位置。如果 bucket 位於 `US` 或 `EU` 多區域，則目的地 BigQuery 資料集必須位於該多區域，或該多區域內的某個區域。如要在其他位置執行評估，請參閱「[變更評估位置或解決位置不符問題](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw#troubleshoot-location)」。

### 事前準備

執行評估前，您必須啟用 BigQuery Migration API，並建立 BigQuery 資料集來儲存評估結果。

#### 啟用 BigQuery Migration API

按照下列步驟啟用 BigQuery Migration API：

1. 前往 Google Cloud 控制台的「BigQuery Migration API」頁面。

   [前往 BigQuery Migration API](https://console.cloud.google.com/apis/api/bigquerymigration.googleapis.com/overview?hl=zh-tw)
2. 按一下「啟用」。

#### 建立評估結果資料集

BigQuery 遷移作業評估會將評估結果寫入 BigQuery 資料表。開始之前，請先[建立資料集](https://docs.cloud.google.com/bigquery/docs/datasets?hl=zh-tw)來存放這些資料表。共用數據分析報表時，您也必須授予使用者讀取這個資料集的權限。詳情請參閱「[向使用者提供報表](#share_the_data_studio_report)」。

**注意：**建立資料集時，請選擇與 Cloud Storage bucket 相同的位置，該 bucket 應包含您擷取的檔案。如果 bucket 位於 `US` 或 `EU` 多區域，請在該多區域或該多區域內的區域建立資料集。

### 執行遷移評估

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在導覽選單的「`Migration`」下方，點選「Services」(服務)。
3. 按一下「Start Assessment」。
4. 填寫評估設定對話方塊。

   1. 在「Display name」(顯示名稱) 中輸入名稱，可包含英文字母、數字或底線。這個名稱僅供顯示之用，不一定要是專屬名稱。
   2. 在「Assessment data source」(評估資料來源)，選擇資料倉儲。
   3. 在「Path to input files」(輸入檔案的路徑)，輸入包含擷取檔案的 Cloud Storage bucket 資料夾路徑。評估作業會在這個 bucket 的位置執行，該位置必須是[支援的位置](#supported_locations)。
   4. 如要選擇評估結果的儲存方式，請選取下列其中一個選項：

      * 勾選「Automatically create the new BigQuery dataset」(自動建立新的 BigQuery 資料集) 核取方塊，在執行評估作業的位置自動建立 BigQuery 資料集。系統會自動產生資料集名稱。
      * 取消勾選「Automatically create the new BigQuery dataset」(自動建立新的 BigQuery 資料集) 核取方塊，然後使用 `projectId.datasetId` 格式選擇現有的空白 BigQuery 資料集，或建立資料集。您可以選擇 BigQuery 資料集名稱。**重要事項：**目的地 BigQuery 資料集必須與 Cloud Storage bucket 位於相同位置，例如 `us-central1`、`US` 或 `EU`，或位於 bucket 的 `US` 或 `EU` 多區域內。如要在其他位置執行評估，請參閱「[變更評估位置或解決位置不符問題](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw#troubleshoot-location)」。

   **選項 1** - 自動產生 BigQuery 資料集 (預設)

   **方法 2** - 手動建立 BigQuery 資料集：
5. 點選「建立」。您可以在評估工作清單中查看工作狀態。

   評估作業執行期間，您可以查看進度，並在狀態圖示的工具提示中查看預估完成時間。
6. 如果是 Databricks 以外的資料來源，您可以在評估作業執行期間，點選評估工作清單中的「Create report」(建立報表) 連結，在數據分析中查看含有部分資料的評估報表。評估作業執行期間，「Create report」(建立報表) 連結可能需要一段時間才會顯示。報表會在新分頁中開啟。

   系統處理完新資料後，就會更新報表。重新整理報表分頁，或再次點選「建立報表」，即可查看更新後的報表。
7. 評估完成後：

   * 如果是 Databricks 以外的資料來源，請按一下「Create report」(建立報表)，在數據分析中查看完整的評估報表。報表會在新分頁中開啟。
   * 如果是 Databricks 評估，您可以立即查看數據分析報表。如要取得 TCO 預測，請與貴組織合作的 Google 帳戶團隊聯絡。

### API

使用定義的[工作流程](https://docs.cloud.google.com/bigquery/docs/reference/migration/rest/v2/projects.locations.workflows?hl=zh-tw)呼叫 [`create`](https://docs.cloud.google.com/bigquery/docs/reference/migration/rest/v2/projects.locations.workflows/create?hl=zh-tw) 方法。指定與 Cloud Storage bucket 位置相符的工作流程位置，並確認目的地 BigQuery 資料集符合[支援位置](#supported_locations)中的地點規定。

接著，呼叫 [`start`](https://docs.cloud.google.com/bigquery/docs/reference/migration/rest/v2/projects.locations.workflows/start?hl=zh-tw) 方法，啟動評估工作流程。

評估作業會在您先前建立的 BigQuery 資料集中建立資料表。您可以查詢這些資料表，取得現有資料倉儲中使用的資料表和查詢相關資訊。如要瞭解翻譯的輸出檔案，請參閱「[批次 SQL 翻譯器](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw#explore_the_translation_output)」。

#### 可分享的匯總評估結果

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

對於 Amazon Redshift、Teradata 和 Snowflake 評估，除了先前建立的 BigQuery 資料集外，工作流程還會建立另一個名稱相同、加上 `_shareableRedactedAggregate` 後置字串的輕量資料集。這個資料集包含從輸出資料集衍生的高度匯總資料，且不含任何個人識別資訊 (PII)。

如要尋找、檢查資料集，並與其他使用者安全共用資料集，請參閱「[查詢遷移評估輸出表格](#query_assessment_output)」。

這項功能預設為開啟，但您可以使用[公開 API](https://docs.cloud.google.com/bigquery/docs/reference/migration/rest/v2/projects.locations.workflows/create?hl=zh-tw) 選擇停用。

### 評估作業詳細資料

如要查看評估作業詳細資料頁面，請在評估工作清單中按一下顯示名稱。

評估詳細資料頁面包含「Configuration」(設定) 分頁標籤，可讓您查看評估工作的詳細資訊，以及「Errors」(錯誤) 分頁標籤，可讓您查看評估處理期間發生的任何錯誤。

查看「設定」分頁，瞭解評估作業的屬性。

查看「錯誤」分頁，瞭解評估處理期間發生的錯誤。

## 查看及分享數據分析報表

評估任務完成後，您可以建立及分享結果的數據分析報表。

### 查看報表

按一下個別評量工作旁邊的「查看報告」連結。數據分析報表會在新分頁中以預覽模式開啟。您可以先使用預覽模式查看報表內容，再與他人共用。

報表大致如下方螢幕截圖所示：

如要查看報表包含哪些檢視表，請選取資料倉儲：

### Databricks

這份報表會概略說明 Databricks 環境，主要著重於不同類型的工作負載和運算用量。

環境摘要
:   Databricks 環境總覽，包括工作區、叢集、目錄、使用者和 DBU 用量。

工作負載摘要
:   Databricks 工作負載總覽，分為多個類別。

工作負載詳細資料
:   各工作負載類別的詳細分析，包括一般遷移建議。

功能用量和複雜度
:   偵測到可能影響遷移作業的複雜度指標。

### 計算 Databricks 評估的 TCO

數據分析報表不適用於 Databricks TCO，但仍包含遷移範圍和數量。如要取得 TCO 試算表並計算 Databricks 評估作業的 TCO，請按照下列步驟，與 Google Cloud 帳戶團隊分享評估資訊：

1. 等待 Databricks 遷移評估工作完成，讓所有擷取的中繼資料和用量資料表填入輸出 BigQuery 資料集。
2. 與 Google Cloud 帳戶團隊共用資料集。
3. 或者，您也可以將探索步驟的輸出檔案提供給 Google Cloud 帳戶團隊。
4. 請與 Google Cloud 帳戶團隊聯絡，取得 TCO 估算結果。

### Snowflake

報告包含不同部分，可單獨或搭配使用。下圖將這些部分整理成三個常見的使用者目標，協助您評估遷移需求：

### 「遷移重點」檢視畫面

「Migration Highlights」(遷移重點) 專區包含下列檢視畫面：

Snowflake 與 BigQuery 計費模式
:   列出不同層級/版本的定價。此外，我們也提供圖表，說明 BigQuery 自動調度資源功能如何比 Snowflake 節省更多成本。

總持有成本
:   互動式表格，可讓使用者定義：BigQuery 版本、承諾使用合約、基準運算單元承諾使用合約、有效儲存空間百分比，以及載入或變更的資料百分比。有助於更準確地估算自訂案例的費用。

自動翻譯重點
:   匯總翻譯比率，依使用者或資料庫分組依據，並按遞增或遞減順序排列。此外，也包含自動翻譯失敗時最常見的錯誤訊息。

### 現有系統檢視表

「Existing System」(現有系統) 區段包含下列檢視畫面：

系統總覽
:   「系統總覽」檢視畫面會顯示現有系統中重要元件在指定時間範圍內的大致資料量指標。評估的時間軸取決於 BigQuery 遷移作業評估分析的記錄。這個檢視畫面可讓您快速瞭解來源資料倉儲的使用率，以便規劃遷移作業。

虛擬倉儲總覽
:   顯示各倉儲的 Snowflake 費用，以及指定期間內以節點為基礎的重新調整規模。

資料表磁碟區
:   「資料表數量」檢視畫面會提供 BigQuery 遷移作業評估找到的最大資料表和資料庫統計資料。由於大型資料表可能需要較長時間才能從來源資料倉儲系統擷取，因此這個檢視表有助於規劃遷移作業和排序。

資料表用量
:   「資料表用量」檢視畫面會提供統計資料，說明來源資料倉儲系統中哪些資料表的使用量較高。頻繁使用的資料表可協助您瞭解哪些資料表可能有多個依附元件，並在遷移過程中需要額外規劃。

查詢
:   「查詢」檢視畫面會細分執行的 SQL 陳述式類型，並提供使用統計資料。您可以透過「Query Type and Time」(查詢類型和時間) 直方圖，找出系統使用率較低的時間，以及一天中轉移資料的最佳時段。您也可以使用這個檢視畫面，找出經常執行的查詢，以及叫用這些執行作業的使用者。

資料庫
:   「資料庫」檢視畫面會提供來源資料倉儲系統中定義的大小、資料表、檢視表和程序指標。這個檢視畫面可讓您瞭解需要遷移的物件數量。

### BigQuery 穩定狀態檢視表

「BigQuery steady state」(BigQuery 穩定狀態) 區段包含下列檢視表：

未使用的資料表
:   「Tables With No Usage」(未使用的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何用量的資料表。這可以指出哪些資料表可能不需要在遷移期間轉移至 BigQuery，或在 BigQuery 中儲存資料的成本可能較低。您必須驗證未使用的資料表清單，因為這些資料表可能在分析的記錄期間之外有使用情形，例如每季或每半年才使用一次的資料表。

沒有寫入作業的資料表
:   「Tables With No Writes」(沒有寫入作業的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何更新的資料表。這可能表示在 BigQuery 儲存資料的費用較低。

### 遷移計畫檢視畫面

報表的「Migration Plan」(遷移計畫) 部分包含下列檢視畫面：

SQL 翻譯
:   「SQL Translation」(SQL 翻譯) 檢視畫面會列出 BigQuery 遷移作業評估自動轉換且不需手動介入的查詢數量和詳細資料。如果提供中繼資料，自動 SQL 轉譯通常能達到高轉譯率。這個檢視畫面可互動，能分析常見查詢和翻譯方式。

SQL 翻譯離線作業
:   「Offline Effort」檢視畫面會擷取需要手動介入的區域，包括特定 UDF，以及資料表或資料欄可能違反詞彙結構和語法的問題。

SQL 警告 - 待審查
:   「待審查警告」檢視畫面會擷取大部分已翻譯，但需要人工檢查的區域。

BigQuery 保留關鍵字
:   「BigQuery Reserved Keywords」(BigQuery 保留關鍵字) 檢視畫面會顯示偵測到的關鍵字使用情形，這些關鍵字在 GoogleSQL 語言中具有特殊意義，除非以反引號 (`` ` ``) 字元括住，否則無法做為 ID 使用。

資料庫和資料表耦合
:   「資料庫耦合」檢視畫面會概略顯示在單一查詢中一併存取的資料庫和資料表。這個檢視畫面會顯示經常參照的資料表和資料庫，以及可用於遷移規劃的項目。

表格更新時間表
:   「Table Updates Schedule」(表格更新時間表) 檢視畫面會顯示表格的更新時間和頻率，協助您規劃移動表格的方式和時間。

### 概念驗證檢視畫面

「PoC」**PoC**(概念驗證) 專區包含下列檢視畫面：

概念驗證：示範 BigQuery 穩定狀態節省的費用
:   包括最頻繁的查詢、讀取最多資料的查詢、最慢的查詢，以及受上述查詢影響的資料表。

示範 BigQuery 遷移計畫的概念驗證
:   展示 BigQuery 如何翻譯最複雜的查詢，以及受影響的資料表。

### Teradata

這份報告分為三個部分，開頭是摘要重點頁面。該頁面包含下列部分：

* **現有系統。**這個部分是現有 Teradata 系統和用量的數據匯報，包括資料庫、結構定義、資料表的數量，以及總大小 (以 TB 為單位)。此外，這份報表也會依大小列出結構定義，並指出可能未充分利用資源的情況 (沒有寫入或讀取次數極少的資料表)。
* **BigQuery 穩態轉換 (建議)。**本節說明遷移後，系統在 BigQuery 中的樣貌。包括最佳化 BigQuery 工作負載 (並避免浪費) 的建議。
* **遷移計畫。**本節提供遷移作業本身的相關資訊，例如從現有系統遷移至 BigQuery 穩定狀態。這個部分會列出自動翻譯的查詢數量，以及將各個資料表移至 BigQuery 的預估時間。

各部分的詳細資料如下：

**現有系統**

* **運算與查詢**
  + CPU 使用率：
    - 每小時平均 CPU 使用率的熱視圖 (整體系統資源使用率檢視畫面)
    - 按小時和日期劃分的查詢 (含 CPU 使用率)
    - 按類型 (讀取/寫入) 顯示的查詢和 CPU 使用率
    - CPU 使用率高的應用程式
    - 每小時 CPU 使用率、每小時平均查詢效能和每小時平均應用程式效能的疊加圖
  + 查詢直方圖 (依類型和查詢時間長度劃分)
  + 應用程式詳細資料檢視畫面 (應用程式、使用者、不重複查詢、報表與 ETL 細目)
* **儲存空間總覽**
  + 依資料量、檢視次數和存取率列出的資料庫
  + 依使用者、查詢、寫入和臨時資料表建立作業列出存取率的表格
* **應用程式**：存取率和 IP 位址

**BigQuery 穩態轉換 (建議)**

* 彙整索引轉換為 materialized view
* 根據中繼資料和用量，建議分群和分區
* 系統判定為適合使用 BigQuery BI Engine 的低延遲查詢
* 資料欄設有預設值，並使用資料欄說明功能儲存預設值
* Teradata 中的不重複索引 (用於防止資料表中的資料列含有非不重複索引鍵) 會使用暫存資料表和 `MERGE` 陳述式，只將不重複記錄插入目標資料表，然後捨棄重複項目
* 其餘查詢和結構定義則照原樣翻譯

**遷移計畫**

* 自動翻譯查詢的詳細檢視畫面
  + 查詢總數，可依使用者、應用程式、受影響的資料表、查詢的資料表和查詢類型篩選
  + 將模式相似的查詢分組並一起顯示，讓使用者能依查詢類型查看翻譯原則
* 需要人工介入的查詢
  + 違反 BigQuery 詞彙結構的查詢
  + user-defined function 和程序
  + BigQuery 保留關鍵字
* 依寫入和讀取作業排定資料表 (以便分組移動)
* 使用 BigQuery 資料移轉服務遷移資料：
  依資料表預估遷移時間

「Existing System」(現有系統) 區段包含下列檢視畫面：

系統總覽
:   「System Overview」(系統總覽) 檢視畫面會提供現有系統中重要元件在指定時間範圍內的大致數量指標。評估的時間範圍取決於 BigQuery 遷移作業評估分析的記錄。這個檢視畫面可讓您快速瞭解來源資料倉儲的使用率，以便規劃遷移作業。

資料表磁碟區
:   「資料表數量」檢視畫面會提供 BigQuery 遷移作業評估找到的最大資料表和資料庫統計資料。由於大型資料表可能需要較長時間才能從來源資料倉儲系統擷取，因此這個檢視表有助於規劃遷移作業和排序。

資料表用量
:   「資料表用量」檢視畫面會提供統計資料，說明來源資料倉儲系統中哪些資料表的使用量較高。
透過頻繁使用的資料表，您可以瞭解哪些資料表可能有多個依附元件，並在遷移過程中需要額外規劃。

應用程式
:   「應用程式使用情形」和「應用程式模式」檢視畫面會提供記錄處理期間找到的應用程式統計資料。使用者可以透過這些檢視畫面，瞭解特定應用程式在一段時間內的使用情形，以及對資源用量的影響。在遷移期間，請務必以視覺化方式呈現資料的擷取和使用情形，進一步瞭解資料倉儲的依附元件，並分析一併移動各種依附應用程式的影響。IP 位址資料表有助於找出透過 JDBC 連線使用資料倉儲的確切應用程式。

查詢
:   「查詢」檢視畫面會詳細列出執行的 SQL 陳述式類型和使用統計資料。您可以透過「查詢類型和時間」直方圖，找出系統使用率偏低的時段，以及一天中適合轉移資料的時間。您也可以使用這個檢視畫面，找出經常執行的查詢，以及叫用這些執行的使用者。

資料庫
:   「資料庫」檢視畫面會提供來源資料倉儲系統中定義的大小、資料表、檢視表和程序等指標。這個檢視畫面可讓您瞭解需要遷移的物件數量。

資料庫耦合
:   「資料庫耦合」檢視畫面會概略顯示在單一查詢中一併存取的資料庫和資料表。這個檢視畫面會顯示經常參照的資料表和資料庫，以及可用於遷移規劃的項目。

「BigQuery steady state」(BigQuery 穩定狀態) 區段包含下列檢視表：

未使用的資料表
:   「Tables With No Usage」(未使用的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何用量的資料表。如果沒有使用，可能表示您不需要在遷移期間將該資料表移轉至 BigQuery，或是在 BigQuery 中儲存資料的費用可能較低。您應驗證未使用資料表的清單，因為這些資料表可能在記錄期間以外有使用情形，例如每三或六個月才使用一次的資料表。

沒有寫入作業的資料表
:   「Tables With No Writes」(沒有寫入作業的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何更新的資料表。如果寫入次數偏低，可能代表您可以在 BigQuery 中降低儲存成本。

低延遲查詢
:   「低延遲查詢」檢視畫面會根據分析的記錄資料，顯示查詢執行時間的分佈情形。如果查詢時間長度分布圖表顯示大量查詢的執行時間不到 1 秒，建議啟用 BigQuery BI Engine，加快 BI 和其他低延遲工作負載。

materialized view
:   materialized view 會提供進一步的最佳化建議，協助您提升 BigQuery 效能。

分群和分區
:   「分區和分群」檢視畫面會顯示適合分區、分群或兩者皆適用的資料表。
:   中繼資料建議是透過分析來源資料倉儲結構定義 (例如來源資料表中的分區和主鍵)，並找出最接近的 BigQuery 對等項目，以達到類似的最佳化特性。
:   系統會分析來源查詢記錄，提供工作負載建議。系統會分析工作負載，尤其是分析查詢記錄中的 `WHERE` 或 `JOIN` 子句，然後決定建議。

分群建議
:   「分區」檢視畫面會根據分區限制定義，顯示可能超過 10,000 個分區的資料表。這類資料表通常適合用於 BigQuery 分群，可精細劃分資料表。

不重複限制
:   「Unique Constraints」(不重複限制) 檢視畫面會顯示 `SET` 資料表，以及來源資料倉儲中定義的不重複索引。在 BigQuery 中，建議使用暫存資料表和 `MERGE` 陳述式，只將不重複的記錄插入目標資料表。您可以根據這個檢視表的內容，判斷哪些資料表可能需要在遷移期間調整 ETL。

預設值/檢查限制
:   這個檢視畫面會顯示使用檢查限制設定預設資料欄值的資料表。在 BigQuery 中，請參閱「[指定預設資料欄值](https://docs.cloud.google.com/bigquery/docs/default-values?hl=zh-tw)」。

報表的「Migration path」(遷移路徑) 區段包含下列檢視畫面：

SQL 翻譯
:   「SQL Translation」(SQL 翻譯) 檢視畫面會列出由 BigQuery 遷移作業評估自動轉換，且不需手動介入的查詢數量和詳細資料。如果提供中繼資料，自動 SQL 轉譯通常能達到高轉譯率。這個檢視畫面可互動，能分析常見查詢和翻譯方式。

離線作業
:   「Offline Effort」檢視畫面會擷取需要手動介入的區域，包括特定 UDF，以及資料表或資料欄可能違反詞彙結構和語法的問題。

BigQuery 保留關鍵字
:   「BigQuery Reserved Keywords」(BigQuery 保留關鍵字) 檢視畫面會顯示偵測到的關鍵字使用情形，這些關鍵字在 GoogleSQL 語言中具有特殊意義，除非以反引號 (`` ` ``) 字元括住，否則無法做為 ID 使用。

表格更新時間表
:   「Table Updates Schedule」(表格更新時間表) 檢視畫面會顯示表格的更新時間和頻率，協助您規劃移動表格的方式和時間。

將資料遷移至 BigQuery
:   「Data Migration to BigQuery」(資料遷移至 BigQuery) 檢視畫面會列出遷移路徑，以及使用 BigQuery 資料移轉服務遷移資料的預估時間。詳情請參閱 [Teradata 適用的 BigQuery 資料移轉服務指南](https://docs.cloud.google.com/bigquery/docs/migration/teradata?hl=zh-tw)。

「Appendix」(附錄) 區段包含下列檢視畫面：

區分大小寫
:   「Case Sensitivity」(區分大小寫) 檢視畫面會顯示來源資料倉儲中，設為執行不區分大小寫比較的資料表。根據預設，BigQuery 中的字串比較會區分大小寫。詳情請參閱「[Collation](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/collation-concepts?hl=zh-tw)」。

### Redshift

遷移重點
:   「遷移重點」檢視畫面提供報表三個部分的內容提要：

1. 「Existing System」(現有系統) 面板會提供資料庫、結構定義、資料表的數量，以及現有 Redshift 系統的總大小。並依大小和潛在資源使用率不佳程度列出結構定義。您可以根據這項資訊，移除、分區或分群資料表，藉此最佳化資料。
2. 「BigQuery Steady State」(BigQuery 穩定狀態) 面板會提供資料在 BigQuery 遷移後的樣貌，包括可使用 BigQuery 遷移服務自動翻譯的查詢數量。這個部分也會根據您的年度資料擷取率，顯示在 BigQuery 中儲存資料的費用，以及資料表、佈建和空間的最佳化建議。
3. 「Migration Path」(遷移路徑) 面板會提供遷移作業本身的相關資訊。並顯示各資料表的預計遷移時間、資料列數和大小。

「Existing System」(現有系統) 區段包含下列檢視畫面：

依類型和排程查詢
:   「Queries by Type and Schedule」(依類型和排程查詢) 檢視畫面會將查詢分類為 ETL/寫入和報表/匯總。查看查詢組合隨時間的變化，有助於瞭解現有的使用模式，並找出可能影響成本和效能的突發狀況和過度佈建。

查詢佇列
:   「查詢佇列」檢視畫面提供系統負載的其他詳細資料，包括查詢量、組合，以及因佇列而產生的任何效能影響，例如資源不足。

查詢和 WLM 資源調度
:   「查詢和 WLM 資源調度」檢視畫面會將並行資源調度視為額外費用和設定複雜度。這項指標會顯示 Redshift 系統如何根據您指定的規則轉送查詢，以及排入佇列、並行調度資源和遭撤除的查詢對效能造成的影響。

排入佇列和等待
:   「佇列和等待」檢視畫面可深入瞭解查詢的佇列和等待時間。

WLM 類別和效能
:   「WLM Classes and Performance」(WLM 類別和效能) 檢視表提供選用方法，可將規則對應至 BigQuery。不過，建議您讓 BigQuery 自動轉送查詢。

查詢和資料表數量洞察
:   「查詢和資料表數量洞察」檢視畫面會依大小、頻率和主要使用者列出查詢。這有助於您分類系統負載來源，並規劃如何遷移工作負載。

資料庫和結構定義
:   「資料庫和結構定義」檢視畫面會提供來源資料倉儲系統中定義的大小、資料表、檢視表和程序指標。這有助於深入分析需要遷移的物件數量。

資料表磁碟區
:   「資料表數量」檢視畫面會提供最大資料表和資料庫的統計資料，顯示這些資料表和資料庫的存取方式。由於從來源資料倉儲系統擷取大型資料表可能需要較長時間，因此這個檢視畫面有助於您規劃遷移作業和排序。

資料表用量
:   「資料表用量」檢視畫面會提供統計資料，說明來源資料倉儲系統中哪些資料表的使用量較高。
您可以透過頻繁使用的資料表，瞭解哪些資料表可能有多項依附元件，並在遷移過程中進行額外規劃。

進出口商
:   「匯入者與匯出者」檢視畫面會提供資料匯入 (使用 `COPY` 查詢) 和資料匯出 (使用 `UNLOAD` 查詢) 涉及的資料和使用者資訊。這個檢視畫面有助於識別與擷取和匯出相關的中繼層和程序。

叢集使用率
:   「叢集使用率」檢視畫面提供所有可用叢集的一般資訊，並顯示各叢集的 CPU 使用率。這個檢視畫面可協助您瞭解系統容量預留。

「BigQuery steady state」(BigQuery 穩定狀態) 區段包含下列檢視表：

分群與分區
:   「分區和分群」檢視畫面會顯示適合分區、分群或兩者皆適用的資料表。

    中繼資料建議是透過分析來源資料倉儲結構定義 (例如來源資料表中的排序鍵和分布鍵)，並找出最接近的 BigQuery 對等項目，以達到類似的最佳化特性。

    系統會分析來源查詢記錄，提供工作負載建議。系統會分析工作負載，尤其是分析查詢記錄中的 `WHERE` 或 `JOIN` 子句，然後決定建議。

    頁面底部會顯示翻譯後的建立資料表陳述式，並提供所有最佳化建議。所有翻譯後的 DDL 陳述式也可以從資料集擷取。翻譯後的 DDL 陳述式會儲存在 `SchemaConversion` 資料表的 `CreateTableDDL` 欄中。

    報表只會針對大於 1 GB 的資料表提供建議，因為小型資料表無法從分群和分區中受益。不過，所有資料表 (包括小於 1 GB 的資料表) 的 DDL 都可在 `SchemaConversion` 資料表中找到。

未使用的資料表
:   「Tables With No Usage」(未使用的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析記錄期間，未發現任何用量的資料表。如果資料表的使用率偏低，可能代表您不需要在遷移期間將該資料表移轉至 BigQuery，或是在 BigQuery 中儲存資料的費用可能較低 (以[長期儲存](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)計費)。建議您驗證未使用的資料表清單，因為這些資料表可能在記錄期間以外的時間使用，例如每三或六個月才使用一次的資料表。

沒有寫入作業的資料表
:   「Tables With No Writes」(沒有寫入作業的資料表) 檢視畫面會顯示在分析記錄期間，BigQuery 遷移作業評估未發現任何更新的資料表。如果沒有寫入作業，表示您或許可以降低 BigQuery 的儲存空間費用 (以[長期儲存空間](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)計費)。

BigQuery BI Engine 和 materialized view
:   BigQuery BI Engine 和 materialized view 會提供進一步的最佳化建議，提升 BigQuery 效能。

「Migration path」(遷移路徑) 區段包含下列檢視畫面：

SQL 翻譯
:   「SQL Translation」(SQL 翻譯) 檢視畫面會列出 BigQuery 遷移作業評估自動轉換且不需手動介入的查詢數量和詳細資料。如果提供中繼資料，自動 SQL 翻譯通常能達到高翻譯率。

SQL 翻譯離線作業
:   「SQL Translation Offline Effort」(SQL 翻譯離線作業) 檢視畫面會擷取需要手動介入的區域，包括特定 UDF 和可能存在翻譯模糊不清的查詢。

支援 Alter Table Append
:   「Alter Table Append Support」(Alter Table 附加支援) 檢視畫面會顯示常見 Redshift SQL 建構的詳細資料，這些建構沒有直接對應的 BigQuery 建構。

複製指令支援
:   「Copy Command Support」(複製指令支援) 檢視畫面會顯示常見 Redshift SQL 建構的詳細資料，這些建構沒有直接對應的 BigQuery 建構。

SQL 警告
:   「SQL Warnings」(SQL 警告) 檢視畫面會擷取已成功翻譯但需要審查的部分。

詞彙結構和語法違規
:   「Lexical Structure & Syntax Violations」(詞彙結構和語法違規) 檢視畫面會顯示違反 BigQuery 語法的資料欄、資料表、函式和程序名稱。

BigQuery 保留關鍵字
:   「BigQuery Reserved Keywords」(BigQuery 保留關鍵字) 檢視畫面會顯示偵測到的關鍵字使用情形，這些關鍵字在 GoogleSQL 語言中具有特殊意義，除非以反引號 (`` ` ``) 字元括住，否則無法做為 ID 使用。

結構定義耦合
:   「結構定義耦合」檢視畫面會提供資料庫、結構定義和資料表的高階檢視畫面，這些資料庫、結構定義和資料表會在單一查詢中一併存取。這個檢視畫面會顯示經常參照的資料表、結構定義和資料庫，以及可用於遷移規劃的項目。

表格更新時間表
:   「Table Updates Schedule」(表格更新時間表) 檢視畫面會顯示表格的更新時間和頻率，協助您規劃移動表格的方式和時間。

資料表規模
:   「資料表規模」檢視畫面會列出資料欄最多的資料表。

將資料遷移至 BigQuery
:   「Data Migration to BigQuery」(資料遷移至 BigQuery) 檢視畫面會列出遷移路徑，以及使用 BigQuery Migration Service 資料移轉服務遷移資料的預估時間。詳情請參閱 [Redshift 的 BigQuery 資料移轉服務指南](https://docs.cloud.google.com/bigquery/docs/migration/redshift?hl=zh-tw)。

評估作業執行摘要
:   評估內容提要包含報表完整性、進行中評估的進度，以及已處理檔案和錯誤的狀態。

    報表完整度是指成功處理的資料百分比，建議在評估報表中顯示有意義的洞察資料。如果報表缺少特定部分的資料，這項資訊會列在「Report Completeness」(報表完整性) 指標下方的「Assessment Modules」(評估模組) 表格中。

    **進度**指標會顯示目前已處理的資料百分比，以及處理所有資料的預估剩餘時間。處理完成後，系統不會顯示進度指標。

### Redshift Serverless

**預先發布版：**Amazon Redshift Serverless 的 BigQuery 遷移作業評估功能目前處於[預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages)階段。如要使用這項功能，您必須加入許可清單。如要申請存取權，請填寫[申請表](https://docs.google.com/forms/d/e/1FAIpQLScr8inhgfdAFg5phMFjs9TQRTDuucmQ3vACzKgtRGmjmqlzdA/viewform?hl=zh-tw)，或傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

遷移重點
:   這份報表頁面會顯示現有 Amazon Redshift Serverless 資料庫的摘要，包括資料表的大小和數量。此外，這份報告也會提供年度合約價值 (ACV) 的高階預估值，也就是 BigQuery 的運算和儲存費用。「遷移重點」檢視畫面提供報表三個部分的內容提要。

「Existing System」(現有系統) 區段包含下列檢視畫面：

資料庫和結構定義
:   提供各資料庫、結構定義或資料表的總儲存空間大小 (以 GB 為單位)。

外部資料庫和結構定義
:   提供每個外部資料庫、結構定義或資料表的總儲存空間大小 (以 GB 為單位) 細目。

系統使用率
:   提供過往系統使用率的一般資訊。這個檢視畫面會顯示 RPU (Amazon Redshift 處理單位) 的歷來用量和每日儲存空間用量。這個檢視畫面可協助您瞭解系統容量預留量。

「BigQuery Steady State」(BigQuery 穩定狀態) 專區提供遷移後資料在 BigQuery 中的樣貌，包括可使用 BigQuery 遷移服務自動翻譯的查詢數量。這個部分也會根據您的年度資料擷取率，顯示在 BigQuery 中儲存資料的費用，以及資料表、佈建和空間的最佳化建議。「Steady State」(穩定狀態) 區段包含下列檢視畫面：

Amazon Redshift Serverless 與 BigQuery 定價
:   比較 Amazon Redshift Serverless 和 BigQuery 的定價模式，協助您瞭解遷移至 BigQuery 後的優點和潛在成本節省效益。

BigQuery 運算成本 (TCO)
:   可估算 BigQuery 的運算費用。計算機有四個手動輸入項目：BigQuery 版本、區域、承諾期和基準。根據預設，計算機會提供最佳且符合成本效益的基本承諾使用合約，您可以手動覆寫。

總持有成本
:   可預估年度合約價值 (ACV)，也就是 BigQuery 的運算和儲存費用。您也可以使用計算機計算儲存費用，這項費用會因使用中儲存空間和長期儲存空間而異，具體取決於分析時間範圍內的資料表修改情形。詳情請參閱「[儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。

「附錄」部分包含以下檢視畫面：

評估內容提要
:   提供評估執行作業的詳細資料，包括已處理的檔案清單、錯誤和報表完整性。您可以使用這個頁面調查報表中缺少的資料，並進一步瞭解報表的完整性。

### Oracle / Oracle Exadata

**預覽**

這項功能適用《[服務專屬條款](https://docs.cloud.google.com/terms/service-terms?hl=zh-tw#1)》中「一般服務條款」一節的《正式發布前產品條款》。正式發布前功能是依「原樣」提供，支援服務可能受限。
詳情請參閱[推出階段說明](https://cloud.google.com/products/?hl=zh-tw#product-launch-stages)。

如要針對這項功能提供意見或尋求支援，請傳送電子郵件至 [bq-edw-migration-support@google.com](mailto:bq-edw-migration-support@google.com)。

### 遷移重點

「Migration Highlights」(遷移重點) 專區包含下列檢視畫面：

* 現有系統：現有 Oracle 系統和用量的快照，包括資料庫、結構定義、資料表的數量，以及總大小 (以 GB 為單位)。此外，這項服務也會提供各資料庫的工作負載分類摘要，協助您判斷 BigQuery 是否為合適的遷移目標。
* 相容性：提供遷移作業本身的相關資訊。針對每個分析的資料庫，系統會顯示預計遷移時間，以及可使用 Google 提供的工具自動遷移的資料庫物件數量。
* BigQuery 穩定狀態：包含資料遷移至 BigQuery 後的樣貌資訊，包括根據年度資料擷取率和運算費用估算值，在 BigQuery 儲存資料的費用。此外，這項功能也會提供洞察資料，指出哪些資料表未充分利用。

### 現有系統

「Existing System」(現有系統) 區段包含下列檢視畫面：

* 工作負載特性：根據分析的成效指標，說明每個資料庫的工作負載類型。每個資料庫都會分類為 OLAP、混合或 OLTP。這項資訊可協助您決定要將哪些資料庫遷移至 BigQuery。
* 資料庫和結構定義：提供每個資料庫、結構定義或資料表的總儲存空間大小 (以 GB 為單位)。此外，您也可以使用這個檢視表，找出 materialized view 和外部資料表。
* 資料庫功能和連結：顯示資料庫中使用的 Oracle 功能清單，以及遷移後可使用的 BigQuery 同等功能或服務。此外，您也可以探索資料庫連結，進一步瞭解資料庫之間的連結。
* 資料庫連線：提供使用者或應用程式啟動的資料庫工作階段深入分析。分析這項資料，有助於找出可能需要在遷移期間投入額外心力的外部應用程式。
* 查詢類型：提供執行的 SQL 陳述式類型細目，以及使用情況統計資料。您可以查看查詢執行或查詢 CPU 作業時間的每小時直方圖，找出系統使用率較低的時間，以及一天中適合移轉資料的最佳時段。
* PL/SQL 原始碼：提供 PL/SQL 物件 (例如函式或程序) 的深入分析，以及每個資料庫和結構定義的大小。此外，每小時執行次數直方圖可用來找出 PL/SQL 執行次數最多的尖峰時段。
* 系統使用率：提供過往系統使用率的一般資訊。這個檢視畫面會顯示每小時的 CPU 用量和每日儲存空間消耗量。這個檢視畫面有助於瞭解系統容量預留。

### BigQuery 穩定狀態

「BigQuery Steady State」(BigQuery 穩定狀態) 區段包含下列檢視表：

* Exadata 與 BigQuery 定價：提供 Exadata 和 BigQuery 定價模式的一般比較，協助您瞭解遷移至 BigQuery 後的優點和潛在成本節省效益。
* BigQuery 資料庫讀取/寫入：提供資料庫實體磁碟作業的深入分析。分析這項資料，有助於找出將資料從 Oracle 遷移至 BigQuery 的最佳時機。
* BigQuery 運算費用：可估算 BigQuery 的運算費用。計算機有四個手動輸入項目：「BigQuery Edition」(BigQuery 版本)、「Region」(區域)、「Commitment period」(承諾期) 和「Baseline」(基準)。根據預設，計算機會提供最佳且符合成本效益的基準承諾使用合約，您可以手動覆寫。「Annual Autoscaling Slot Hours」(年度自動調度運算單元時數) 值，代表承諾使用量以外的運算單元時數。這個值是根據系統使用率計算得出。本頁面結尾處提供基準、自動調度資源和使用率之間關係的視覺化說明。每項預估值都會顯示可能數量和預估範圍。
* 總持有成本 (TCO)：可估算年度合約價值 (ACV)，也就是 BigQuery 的運算和儲存成本。您也可以使用這項工具計算儲存空間費用。您也可以使用計算機計算儲存空間費用，*使用中儲存空間*和*長期儲存空間*的費用會有所不同，具體取決於分析時間範圍內的資料表修改情況。如要進一步瞭解儲存空間定價，請參閱「[儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)」。
* 使用率偏低的資料表：根據分析時間範圍內的使用指標，提供未使用和唯讀資料表的相關資訊。如果沒有使用，可能表示您不需要在遷移期間將資料表轉移至 BigQuery，或者在 BigQuery 中儲存資料的費用可能較低 (以長期儲存計費)。建議您驗證未使用的資料表清單，以免這些資料表在分析時間範圍外有使用情形。

### 遷移提示

「Migration Hints」(遷移提示) 專區包含下列檢視畫面：

* 資料庫物件相容性：提供資料庫物件與 BigQuery 的相容性總覽，包括可使用 Google 提供的工具自動遷移的物件數量，或需要手動操作的物件數量。這項資訊會針對每個資料庫、結構定義和資料庫物件類型顯示。
* 資料庫物件遷移工作：顯示每個資料庫、結構定義或資料庫物件類型的預估遷移工作時數。此外，也會根據遷移作業難度，顯示小型、中型和大型物件的百分比。
* 資料庫結構定義遷移作業：提供所有偵測到的資料庫物件類型、數量、與 BigQuery 的相容性，以及預估遷移作業所需時數。
* 資料庫結構定義遷移作業詳細資料：提供資料庫結構定義遷移作業的深入洞察資訊，包括每個單一物件的資訊。

### 概念驗證檢視畫面

「Proof of Concept views」(概念驗證檢視畫面) 專區包含下列檢視畫面：

* 概念驗證遷移：顯示建議的資料庫清單，這些資料庫的遷移難度最低，適合做為初始遷移的候選項目。此外，這份報表也會顯示熱門查詢，協助您透過概念驗證，瞭解 BigQuery 如何節省時間和成本，以及這項服務的價值。

### 附錄

「Appendix」(附錄) 區段包含下列檢視畫面：

* 評估執行內容提要：提供評估執行詳細資料，包括已處理檔案清單、錯誤和報表完整性。您可以使用這個頁面調查報表中缺少的資料，進一步瞭解報表的整體完整性。

### Apache Hive

這份報告由三個部分組成，前言是摘要重點頁面，包含下列部分：

* **現有系統 - Apache Hive。**這個部分包含現有 Apache Hive 系統和用量的數據匯報，包括資料庫、資料表的數量、總大小 (以 GB 為單位)，以及處理的查詢記錄數量。這個部分也會依大小列出資料庫，並指出可能未充分利用資源 (沒有寫入或讀取次數極少的資料表) 和佈建。這個部分的詳細資料包括：

  + **運算和查詢**
    - CPU 使用率：
      * 按小時和日期劃分的查詢 (含 CPU 使用率)
      * 依類型查詢 (讀取/寫入)
      * 佇列和應用程式
      * 每小時 CPU 使用率、每小時平均查詢效能和每小時平均應用程式效能的疊加圖
    - 查詢直方圖 (依類型和查詢時間長度劃分)
    - 排隊和等待頁面
    - 佇列詳細檢視畫面 (佇列、使用者、不重複查詢、報表與 ETL 細目，依指標分類)
  + **儲存空間總覽**
    - 依資料量、檢視次數和存取率列出的資料庫
    - 依使用者、查詢、寫入和臨時資料表建立作業列出存取率的表格
  + **佇列和應用程式**：存取率和用戶端 IP 位址
* **BigQuery 穩定狀態。**本節說明遷移後，系統在 BigQuery 中的樣貌。其中包含在 BigQuery 最佳化工作負載 (並避免浪費) 的建議。這個部分包含下列詳細資料：

  + 系統判定可做為 materialized view 的資料表。
  + 根據中繼資料和使用情形，建議分群和分區。
  + 系統判定為適合使用 BigQuery BI Engine 的低延遲查詢。
  + 沒有讀取或寫入用量的資料表。
  + 資料偏斜的分區資料表。
* **遷移計畫。**本節提供遷移作業本身的相關資訊。例如從現有系統轉換至 BigQuery 穩定狀態。這個部分包含為每個資料表識別的儲存空間目標、識別為重要的遷移資料表，以及自動翻譯的查詢數量。這個部分包含下列詳細資料：

  + 自動翻譯查詢的詳細檢視畫面
    - 查詢總數，可依使用者、應用程式、受影響的資料表、查詢的資料表和查詢類型篩選。
    - 查詢值區會將類似的模式分組，讓使用者能依查詢類型查看翻譯原則。
  + 需要人工介入的查詢
    - 違反 BigQuery 詞彙結構的查詢
    - user-defined function 和程序
    - BigQuery 保留關鍵字
  + 需要審查的查詢
  + 依寫入和讀取作業排定資料表 (以便分組移動)
  + 已找出外部和代管資料表的儲存目標

「Existing System - Hive」(現有系統 - Hive) 區段包含下列檢視畫面：

系統總覽
:   這個檢視畫面會提供現有系統中主要元件在指定時間範圍內的高階數量指標。評估的時間範圍取決於 BigQuery 遷移作業評估分析的記錄。這個檢視畫面可讓您快速瞭解來源資料倉儲的使用率，以便規劃遷移作業。

資料表磁碟區
:   這個檢視畫面會顯示 BigQuery 遷移作業評估找到的最大資料表和資料庫統計資料。由於大型資料表可能需要較長時間才能從來源資料倉儲系統擷取，因此這個檢視表有助於規劃遷移作業和排序。

資料表用量
:   這個檢視畫面會提供統計資料，說明來源資料倉儲系統中哪些資料表的使用率較高。
透過頻繁使用的資料表，您可以瞭解哪些資料表可能有多個依附元件，並在遷移過程中需要額外規劃。

佇列使用率
:   這個檢視畫面會提供記錄處理期間，系統偵測到的 YARN 佇列使用情形統計資料。使用者可以透過這些檢視畫面，瞭解特定佇列和應用程式在一段時間內的使用情形，以及對資源用量的影響。這些檢視畫面也有助於找出並排定要遷移的工作負載。在遷移期間，請務必以視覺化方式呈現資料的擷取和使用情形，進一步瞭解資料倉儲的依附元件，並分析一併移動各種依附應用程式的影響。IP 位址資料表有助於找出透過 JDBC 連線使用資料倉儲的確切應用程式。

佇列指標
:   這個檢視畫面會細分處理記錄時找到的 YARN 佇列指標。使用者可以透過這個檢視畫面，瞭解特定佇列的使用模式，以及對遷移作業的影響。您也可以使用這個檢視畫面，找出查詢中存取的資料表與執行查詢的佇列之間的關聯。

排入佇列和等待
:   這個檢視畫面可讓您深入瞭解來源資料倉儲中的查詢排入佇列時間。排隊時間表示因佈建不足而導致效能降低，而額外佈建則需要增加硬體和維護成本。

查詢
:   這個檢視畫面會列出執行的 SQL 陳述式類型，以及使用情形統計資料。您可以透過「查詢類型和時間」直方圖，找出系統使用率偏低的時段，以及一天中適合轉移資料的時間。您也可以透過這個檢視畫面，找出最常用的 Hive 執行引擎和經常執行的查詢，以及使用者詳細資料。

資料庫
:   這個檢視畫面會提供來源資料倉儲系統中定義的大小、資料表、檢視表和程序指標。透過這個檢視畫面，您可以瞭解需要遷移的物件數量。

資料庫和資料表耦合
:   這個檢視畫面會概略顯示在單一查詢中一併存取的資料庫和資料表。這個檢視畫面會顯示經常參照的資料表和資料庫，以及可用於遷移規劃的項目。

「BigQuery Steady State」(BigQuery 穩定狀態) 區段包含下列檢視畫面：

未使用的資料表
:   「Tables With No Usage」(未使用的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何用量的資料表。如果沒有使用，可能表示您不需要在遷移期間將該資料表移轉至 BigQuery，或是在 BigQuery 中儲存資料的費用可能較低。您必須驗證未使用的資料表清單，因為這些資料表可能在記錄期間以外的時間使用，例如每三或六個月才使用一次的資料表。

沒有寫入作業的資料表
:   「Tables With No Writes」(沒有寫入作業的資料表) 檢視畫面會顯示 BigQuery 遷移作業評估在分析的記錄期間內，找不到任何更新的資料表。如果寫入次數偏低，可能代表您可以在 BigQuery 中降低儲存成本。

分群和分區建議
:   這個檢視畫面會顯示適合分區、分群或兩者皆適用的資料表。
:   中繼資料建議是透過分析來源資料倉儲結構定義 (例如來源資料表中的分區和主鍵)，並找出最接近的 BigQuery 對等項目，以達到類似的最佳化特性。
:   系統會分析來源查詢記錄，提供工作負載建議。系統會分析工作負載，尤其是分析查詢記錄中的 `WHERE` 或 `JOIN` 子句，然後決定建議。

分區已轉換為叢集
:   這個檢視畫面會根據分區限制定義，顯示分區數量超過 10,000 個的資料表。這類資料表通常適合用於 BigQuery 分群，可精細劃分資料表。

偏斜分區
:   「Skewed Partitions」(偏斜分區) 檢視畫面會根據中繼資料分析顯示資料表，並在一或多個分區中顯示資料偏斜。這些資料表很適合變更結構定義，因為偏斜分區的查詢效能可能不佳。

BI Engine 和 materialized view
:   「低延遲查詢和 materialized view」檢視畫面會根據分析的記錄資料，顯示查詢執行時間分布情形，並提供進一步的最佳化建議，提升 BigQuery 效能。如果查詢時間長度分布圖表顯示大量查詢的執行時間少於 1 秒，建議啟用 BI Engine，加速 BI 和其他低延遲工作負載。

報表的「Migration Plan」(遷移計畫) 部分包含下列檢視畫面：

SQL 翻譯
:   「SQL Translation」(SQL 翻譯) 檢視畫面會列出 BigQuery 遷移作業評估自動轉換且不需手動介入的查詢數量和詳細資料。如果提供中繼資料，自動 SQL 轉譯通常能達到高轉譯率。這個檢視畫面可互動，能分析常見查詢和翻譯方式。

SQL 翻譯離線作業
:   「Offline Effort」檢視畫面會擷取需要手動介入的區域，包括特定 UDF，以及資料表或資料欄可能違反詞彙結構和語法的問題。

SQL 警告
:   「SQL Warnings」(SQL 警告) 檢視畫面會擷取已成功翻譯但需要審查的部分。

BigQuery 保留關鍵字
:   「BigQuery Reserved Keywords」(BigQuery 保留關鍵字) 檢視畫面會顯示偵測到的關鍵字使用情形，這些關鍵字在 GoogleSQL 語言中具有特殊意義。除非以反引號 (`` ` ``) 字元括住，否則這些關鍵字無法做為 ID 使用。

表格更新時間表
:   「Table Updates Schedule」(表格更新時間表) 檢視畫面會顯示表格的更新時間和頻率，協助您規劃移動表格的方式和時間。

BigLake 外部資料表
:   「BigLake 外部資料表」檢視畫面會列出已識別為遷移至 BigLake (而非 BigQuery) 的目標資料表。

報表的「Appendix」(附錄) 部分包含下列檢視畫面：

詳細的 SQL 翻譯離線工作分析
:   「Detailed Offline Effort Analysis」(詳細離線工作分析) 分析檢視表可提供額外深入分析，指出需要手動介入的 SQL 區域。

詳細 SQL 警告分析
:   「Detailed Warnings Analysis」(詳細警告分析) 檢視畫面會提供額外洞察資訊，指出哪些 SQL 區域已成功翻譯，但需要審查。

### 分享報告

數據分析報表是遷移評估的前端資訊主頁。這項功能會依據基礎資料集的存取權限運作。如要共用報表，收件者必須有權存取數據分析報表本身，以及包含評估結果的 BigQuery 資料集。

從 Google Cloud 控制台開啟報表時，您會以預覽模式查看報表。如要建立報表並與其他使用者共用，請按照下列步驟操作：

1. 點選「Edit and share」。數據分析會提示您將新建立的數據分析連接器附加至新報表。
2. 點選「加入報表」。報告會收到個別報告 ID，您可以使用該 ID 存取報告。
3. 如要與其他使用者共用數據分析報表，請按照「[與檢視者和編輯者共用報表](https://support.google.com/looker-studio/answer/7459147?hl=zh-tw)」中的步驟操作。
4. 授予使用者權限，讓他們查看用於執行評估工作的 BigQuery 資料集。詳情請參閱「[授予資料集存取權](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw#required_permissions)」。

## 查詢遷移評估輸出資料表

雖然數據分析報表是查看評估結果最方便的方式，但您也可以在 BigQuery 資料集中[查看及查詢基礎資料](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui?hl=zh-tw#open-ui)。

### 查詢範例

下列範例會取得不重複查詢總數、翻譯失敗的查詢數量，以及翻譯失敗的不重複查詢百分比。

```
  SELECT
    QueryCount.v AS QueryCount,
    ErrorCount.v as ErrorCount,
    (ErrorCount.v * 100) / QueryCount.v AS FailurePercentage
  FROM
  (
    SELECT
     COUNT(*) AS v
    FROM
      `your_project.your_dataset.TranslationErrors`
    WHERE Severity = "ERROR"
  ) AS ErrorCount,
  (
    SELECT
      COUNT(DISTINCT(QueryHash)) AS v
    FROM
      `your_project.your_dataset.Queries`
  ) AS QueryCount;
```

### 與其他專案中的使用者共用資料集

檢查資料集後，如要與專案外的使用者共用，可以使用 [BigQuery sharing (舊稱 Analytics Hub) 的發布者工作流程](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction?hl=zh-tw#publisher_workflow)。

**注意：**管理[資料交換](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-exchanges?hl=zh-tw)或共用中的清單不會產生額外費用。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往 BigQuery](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選資料集即可查看詳細資料。
3. 依序點選「person\_add 共用」>「發布為產品資訊」。
4. 在隨即開啟的對話方塊中，按照提示建立商店資訊。

   如果您已有資料交換，請略過步驟 5。
5. [建立資料交換作業並設定權限](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-exchanges?hl=zh-tw#create-exchange)。如要允許使用者查看這個交換作業中的清單，請將他們新增至**訂閱者**清單。
6. 輸入商店資訊詳細資料。

   「Display name」(顯示名稱) 是這個產品資訊的名稱，為必填欄位；其他欄位則為選填。
7. 按一下「發布」。

   建立私人產品資訊。
8. 在「動作」下方，依序選取more\_vert**「更多動作」**。
9. 按一下「複製分享連結」。

   您可以將連結提供給訂閱 Exchange 或資訊清單的使用者。

## 疑難排解

下列各節說明將資料倉儲遷移至 BigQuery 時，常見的問題和疑難排解技術。

### 中繼資料和查詢記錄擷取錯誤

如要排解遷移擷取工具終端機輸出內容中的錯誤和警告，請參閱「[疑難排解](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw#troubleshooting)」一文。

### 變更評估地點或解決地點不一致的問題

在 Google Cloud 控制台啟動 BigQuery 遷移作業評估時，您不必選取獨立的工作流程位置。 Google Cloud 控制台會改用包含輸入檔案的 Cloud Storage bucket 位置，做為工作流程位置。只有在 bucket 的位置為單一區域 (例如 `us-central1`) 或 `US` 或 `EU` 多區域時，才支援這項功能。

如果 bucket 的位置代碼是[雙區域](https://docs.cloud.google.com/storage/docs/locations?hl=zh-tw#location-dr)位置 (例如 `NAM4`) 或 `ASIA` 多區域，「Path to input files」(輸入檔案的路徑) 欄位會顯示錯誤，要求您選取單一區域、`US` 或 `EU` 中的 bucket，而且您無法從該 bucket 建立評估作業。如果 bucket 位置受支援，但目的地資料集不在工作流程位置 (或工作流程在多區域執行時，不在 `US` 或 `EU` 內的區域)，系統會建立工作流程，但評估作業開始處理時，會因位置驗證錯誤而失敗。

如要將評估位置變更為支援的位置，或解決位置不符的問題，您可以在其他位置執行評估，而不必從本機電腦下載或重新上傳擷取的 ZIP 檔案，方法如下：

1. 在支援的目標位置 (例如 `us-central1`、`US` 或 `EU`) [建立 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)。
2. 使用 Google Cloud CLI [`gcloud storage cp`](https://docs.cloud.google.com/sdk/gcloud/reference/storage/cp?hl=zh-tw) 指令，直接在 bucket 之間複製現有的 ZIP 封存檔：

   ```
   gcloud storage cp \
     gs://SOURCE_BUCKET/SOURCE_FOLDER/*.zip \
     gs://TARGET_BUCKET/TARGET_FOLDER/
   ```

   更改下列內容：

   * `SOURCE_BUCKET`：現有 Cloud Storage bucket 的名稱，其中包含擷取的 ZIP 檔案。
   * `SOURCE_FOLDER`：來源 bucket 中儲存 ZIP 檔案的資料夾路徑。
   * `TARGET_BUCKET`：目標位置的 Cloud Storage bucket 名稱。
   * `TARGET_FOLDER`：目標 bucket 中的目的地資料夾路徑。

   在不同位置之間複製物件可能會產生 Cloud Storage [資料移轉費用](https://docs.cloud.google.com/storage/pricing?hl=zh-tw)，而且在刪除來源物件之前，您必須支付兩個 bucket 的儲存費用。
3. 使用 `gs://TARGET_BUCKET/TARGET_FOLDER/` 做為輸入路徑，啟動[遷移評估](https://docs.cloud.google.com/bigquery/docs/migration-assessment?hl=zh-tw#run-migration-assessment)。保持選取「Automatically create the new BigQuery dataset」(自動建立新的 BigQuery 資料集)，或在目標位置選取空白的 BigQuery 資料集。如果目標位置是 `US` 或 `EU` 多區域，請在該多區域或其中的區域選取空白資料集。

### Hive 遷移錯誤

以下各節說明從 Hive 遷移資料倉儲至 BigQuery 時，可能遇到的常見問題。

`hadoop-migration-assessment` 查詢記錄擷取記錄掛鉤會將偵錯記錄訊息寫入 `hive-server2` 記錄。如果遇到任何問題，請查看記錄掛鉤偵錯記錄檔，其中包含 `MigrationAssessmentLoggingHook` 字串。

#### 處理 `ClassNotFoundException` 錯誤

如果 `hive-server2` 程序在查詢編譯期間找不到 `com.google.cloud.bigquery.dwhassessment.hooks.MigrationAssessmentLoggingHook`，就會發生這項錯誤。

請確認您已將記錄掛鉤 JAR 檔案新增至 Hive 叢集上的 `auxlib` 資料夾，或在 `hive.aux.jars.path` 屬性中指定 JAR 檔案的完整路徑，例如 `file://AUXLIB_PATH/HiveMigrationAssessmentQueryLogsHooks_deploy.jar`。

如果錯誤持續發生，請按照下列步驟操作：

* **驗證 Cloudera (CDP 或 CDH) 上的 JAR 位置：**在 Cloudera 環境中，輔助 JAR 屬性 (`hive.aux.jars.path`) 可能無法可靠地載入根查詢編譯類別載入器。如要解決這個問題，請將記錄掛鉤 JAR 檔案直接複製到所有 HiveServer2 主機上的核心 Hive 程式庫目錄，例如 `/opt/cloudera/parcels/CDH/lib/hive/lib/`。
* **驗證設定範圍：**如果您使用 Cloudera Manager，請務必將記錄掛鉤設定屬性 (例如 `hive.exec.pre.hooks`、`hive.exec.post.hooks`、`hive.exec.failure.hooks` 和 `dwhassessment.hook.base-directory`) 放在執行中的執行引擎設定程式碼片段中。舉例來說，如果叢集使用 Tez 執行，請將 XML 屬性新增至 `hive-site.xml` 的 Hive on Tez 進階設定程式碼片段 (安全閥) 欄位，或新增至服務層級的 Hive 安全閥，而非獨立的 HiveServer2 設定程式碼片段。儲存變更後，請重新啟動 Hive 服務，包括 HiveServer2 和 Hive Metastore 角色。

#### 子資料夾未顯示在設定的資料夾中

這可能是設定錯誤，或記錄掛鉤初始化期間發生問題。

在 `hive-server2` 偵錯記錄檔中搜尋下列記錄掛鉤訊息：

```
Unable to initialize logger, logging disabled
```

```
Log dir configuration key 'dwhassessment.hook.base-directory' is not set,
logging disabled.
```

```
Error while trying to set permission
```

查看問題詳情，瞭解是否需要修正任何問題。

#### 資料夾中未顯示檔案

這個問題可能是事件處理或寫入檔案時發生問題所致。

在 `hive-server2` 偵錯記錄檔中搜尋下列記錄掛鉤訊息：

```
Failed to close writer for file
```

```
Got exception while processing event
```

```
Error writing record for query
```

查看問題詳情，瞭解是否需要修正任何問題。

#### 缺少部分查詢事件

這個問題可能是記錄掛鉤執行緒佇列溢位所致。

在 `hive-server2` 偵錯記錄檔中搜尋下列記錄掛鉤訊息：

```
Writer queue is full. Ignoring event
```

如果看到這則訊息，建議您提高 `dwhassessment.hook.queue.capacity` 參數。

### Databricks 遷移錯誤

下列各節說明從 Databricks 擷取中繼資料，以便進行 BigQuery 遷移作業評估時，可能遇到的常見問題。

#### Databricks on Google Cloud無法轉譯筆記本小工具，或無法匯入工作區

在 Databricks Google Cloud執行探索筆記本時，如果叢集執行階段版本較舊，HTML 小工具或本機輔助模組匯入作業可能會失敗，導致發生這個問題。

確認叢集在有效的代管叢集上使用 Databricks Runtime 11.3 以上版本。

#### 擷取作業耗時過長、記憶體不足，或缺少資料表儲存空間指標

如果 Databricks 環境龐大或歷來查詢時間範圍過長，可能導致執行時間過長或驅動程式記憶體壓力過大，而不支援的叢集模式則會導致無法擷取資料表儲存空間。

如要排解這個問題，請確認下列設定：

* **叢集存取模式：**確認筆記本在設為「專屬」存取模式的代管叢集上執行。無伺服器運算和共用存取模式叢集無法擷取資料表儲存空間大小指標。
* **回溯期：**將設定的回溯期縮短至 30 到 60 天，讓系統資料表查詢掃描有限的歷來記錄。
* **叢集機型：**使用記憶體和 CPU 較多的機型，可縮短執行時間。

#### 權限不足，無法擷取中繼資料

權限不足，可能無法擷取中繼資料。如要解決這項錯誤，請執行下列操作：

* 確認服務主體或產生 PAT 的使用者，已獲派所有必要角色。
* 確認已將服務主體的存取權授予擷取作業所需的工作區。
* 確認 UC 目錄已附加至目前的工作區，且執行筆記本的使用者具備目錄存取權。
* (選用) 執行提供的 `add_permissions` 筆記本，自動授予權限。

#### 筆記本無法啟動，並顯示目標目錄寫入錯誤

筆記本會將空白檔案寫入指定的輸出路徑，藉此探測路徑。如果無法寫入檔案，就會快速失敗，避免在無法儲存結果時擷取。

如要解決這項錯誤，請確認提供的輸出路徑正確無誤，且服務主體具備該路徑的寫入權限。

## 後續步驟

如要進一步瞭解遷移擷取器工具，請參閱「[產生翻譯和評估作業的中繼資料](https://docs.cloud.google.com/bigquery/docs/generate-metadata?hl=zh-tw)」。

您也可以進一步瞭解資料倉儲遷移作業的下列步驟：

* [遷移作業總覽](https://docs.cloud.google.com/bigquery/docs/migration-intro?hl=zh-tw)
* [結構定義與資料移轉總覽](https://docs.cloud.google.com/bigquery/docs/migration/schema-data-overview?hl=zh-tw)
* [資料管道](https://docs.cloud.google.com/bigquery/docs/migration/pipelines?hl=zh-tw)
* [批次 SQL 翻譯](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator?hl=zh-tw)
* [互動式 SQL 翻譯](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator?hl=zh-tw)
* [資料安全性與管理](https://docs.cloud.google.com/bigquery/docs/data-governance?hl=zh-tw)
* [資料驗證工具](https://github.com/GoogleCloudPlatform/professional-services-data-validator#data-validation-tool)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-03 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-03 (世界標準時間)。"],[],[]]