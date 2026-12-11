自 2026 年 4 月 10 日起，Dataplex Universal Catalog 將更名為 Knowledge Catalog。API、用戶端程式庫、CLI 和 IAM 名稱維持不變。詳情請參閱「[隆重推出 Google Cloud Knowledge Catalog](https://docs.cloud.google.com/blog/products/data-analytics/introducing-the-google-cloud-knowledge-catalog?hl=zh-tw)」。

Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [Knowledge Catalog](https://docs.cloud.google.com/knowledge-catalog/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/knowledge-catalog/docs/introduction?hl=zh-tw)

提供意見

# 探索 Cloud Storage 資料並匯入目錄 透過集合功能整理內容 您可以依據偏好儲存及分類內容。

Knowledge Catalog 自動探索功能 (又稱獨立探索) 可讓您掃描 Cloud Storage bucket 中的資料，擷取中繼資料並編入目錄。您可以使用這項集中式資料表資料，簡化 AI 輔助的資料洞察、資料安全性和治理作業。

## 探索掃描作業總覽

如要使用 Cloud Storage 資料自動探索功能，請建立並執行探索掃描。探索掃描會執行下列操作：

* 掃描 Cloud Storage bucket 或路徑中的資料。
* 將結構化和半結構化資料分組到資料表。
* 收集中繼資料，例如資料表名稱、結構定義和分區定義。
* 使用結構定義和分區定義，在 BigQuery 中建立及更新 [BigLake 外部](https://docs.cloud.google.com/bigquery/docs/biglake-intro?hl=zh-tw)、[非 BigLake 外部](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)或 [BigLake 物件](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw)資料表。

### 結構化和半結構化資料

結構化和半結構化資料包括 Avro、Parquet 和 CSV 等格式。探索掃描會將這些檔案群組註冊為 BigLake 外部資料表。只有在資料夾包含相同資料格式和相容結構定義時，掃描作業才會偵測到檔案。

* **用途**：將強型別結構化檔案集中到 BigQuery，執行分析 SQL 查詢，不必手動定義結構定義。
* **工作流程**：
  1. 將結構化檔案整理到資料夾中。請確保每個資料夾中的檔案都採用相同的資料格式，且結構定義相容。
  2. 建立探索掃描作業，並提供 Google Cloud資源連線 ID。
  3. 掃描作業會將資料分組，並註冊為 BigLake 外部資料表。
  4. 使用 SQL 直接在 BigQuery 中查詢已發布的資料表。

#### 支援的格式

* Parquet
* Avro
* ORC
* JSON (僅限[以換行符號分隔的格式](https://github.com/ndjson/ndjson-spec))
* CSV (不含註解列的 CSV 檔案)

#### 壓縮格式

探索掃描作業支援下列結構化和半結構化資料壓縮格式：

* 下列格式的內部壓縮：

  | 壓縮 | 副檔名範例 | 支援的格式 |
  | --- | --- | --- |
  | gzip | `.gz.parquet` | Parquet |
  | LZ4 | `.lz4.parquet` | Parquet |
  | Snappy | `.snappy.parquet` | Parquet、ORC、Avro |
  | LZO | `.lzo.parquet` | Parquet、ORC |
* JSON 和 CSV 檔案的外部壓縮：

  + gzip
  + bzip2

### 非結構化資料

對於圖片和影片等非結構化資料，探索掃描作業會偵測並註冊共用相同資料檔案格式的檔案群組。檔案必須位於包含相同檔案格式的資料夾中。舉例來說，`gs://images/group1` 只能包含 GIF 圖片，`gs://images/group2` 只能包含 JPEG 圖片，探索掃描作業才能偵測並註冊兩個 BigLake 物件資料表。

* **用途**：將圖片或文件等非結構化檔案編入目錄，以便使用 BigQuery ML 或遠端函式執行機器學習推論。
* **工作流程**：
  1. 將非結構化檔案整理到資料夾中。請確認每個資料夾中的檔案格式相同。
  2. 建立探索掃描作業。
  3. 掃描作業會將非結構化資料分組，並註冊為 BigLake 物件資料表。
  4. 直接在 BigQuery 中對非結構化檔案執行推論。

#### 支援的格式

探索掃描支援下列非結構化格式：

* 圖片，例如 JPEG、PNG 和 BMP。
* 文件，例如 PDF、投影片簡報和文字報表。
* 音訊或影片檔案，例如 WAV、MP3 和 MP4。

詳情請參閱[支援的物件檔案](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw#supported_object_files)。

#### 壓縮格式

如果是物件資料表，您主要透過 [Cloud Storage 物件中繼資料](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw)管理壓縮，而非 BigQuery 內部設定。

* 標準中繼資料壓縮：如果檔案使用標準 .gz 或 .bz2 副檔名，BigQuery 會自動辨識以 gzip 和 bzip2 壓縮的檔案。
* Content-Encoding：您可以在 Cloud Storage 中使用 [Content-Encoding gzip](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#content-encoding) 中繼資料，提供壓縮檔案，同時保留原始內容類型。
* 媒體內部壓縮：原生支援本身已壓縮的格式，例如圖片的 JPEG、音訊的 MP3 和影片的 MP4。

### 資料表註冊和可用性

探索到的資料表會根據資料格式和掃描設定，在 BigQuery 中註冊為下列其中一種資料表類型：

* **BigLake 物件資料表**。專為圖片和影片等非結構化資料而設計。物件資料表會為 Cloud Storage 中的非結構化資料提供中繼資料索引。詳情請參閱「[物件資料表簡介](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw)」。
* **BigLake 外部資料表**。在掃描設定期間提供 Google Cloud 資源連線 ID 時，系統會為結構化和半結構化資料建立這類工作。BigLake 資料表可讓您查詢外部資料儲存庫中的結構化資料。詳情請參閱「[BigLake 資料表簡介](https://docs.cloud.google.com/bigquery/docs/biglake-intro?hl=zh-tw)」。
* **外部資料表 (非 BigLake)**。如果您未提供資源連線 ID，系統會為結構化和半結構化資料建立。外部資料表可讓您查詢外部資料儲存庫中的結構化資料。詳情請參閱「[外部資料表簡介](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)」。

註冊後，即可在 BigQuery 中分析資料。BigLake 資料表和物件資料表的中繼資料快取功能也會啟用。所有 BigLake 資料表都會自動擷取至 Knowledge Catalog，以便搜尋與發現。

如要開始使用新註冊的資料表，請按照下列步驟操作：

* 在 BigQuery 中[執行查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw)。
* 在 Knowledge Catalog 中[搜尋資源](https://docs.cloud.google.com/knowledge-catalog/docs/search-assets?hl=zh-tw)。

### 限制與配額

探索掃描不支援 Apache Iceberg 和 Delta Lake 資料表格式。

如要查看探索掃描支援的資料表數量上限，請參閱「[配額與限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#dataplex-discovery)」。

## 事前準備

啟用 Dataplex API (如果尚未啟用)。

**啟用 API 所需的角色**

如要啟用 API，您必須具備 `serviceusage.services.enable` 權限。如果您建立了專案，可能已透過擁有者角色 (`roles/owner`) 取得這項權限。否則，您可以透過 Service Usage 管理員角色 (`roles/serviceusage.serviceUsageAdmin`) 取得這項權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。

[啟用 API](https://console.cloud.google.com/apis/enableflow?apiid=dataplex.googleapis.com&hl=zh-tw)

**注意：**下一節列出的角色適用於標準探索掃描。

### Knowledge Catalog 服務帳戶的必要角色

開始之前，請將 Identity and Access Management (IAM) 權限指派給專案中的 Knowledge Catalog 服務帳戶。

```
  service-PROJECT_NUMBER@gcp-sa-dataplex.iam.gserviceaccount.com
```

將 `PROJECT_NUMBER` 替換為已啟用 Dataplex API 的專案。

為確保 Knowledge Catalog 服務帳戶具備建立及執行探索掃描作業所需的權限，請要求管理員將下列 IAM 角色授予 Knowledge Catalog 服務帳戶：

**重要事項：**您必須將這些角色授予 Knowledge Catalog 服務帳戶，*而非*您的使用者帳戶。如果未將角色授予正確的主體，可能會發生權限錯誤。

* 儲存空間 bucket 的 [Dataplex Discovery 服務代理](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.discoveryServiceAgent) (`roles/dataplex.discoveryServiceAgent`)
* 使用者專案的 [Dataplex Discovery 發布服務代理](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.discoveryPublishingServiceAgent) (`roles/dataplex.discoveryPublishingServiceAgent`)
* 建立 BigLake 資料表：BigQuery 連線上的 [Dataplex Discovery BigLake 發布服務代理](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.discoveryBigLakePublishingServiceAgent) (`roles/dataplex.discoveryBigLakePublishingServiceAgent`)

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

這些預先定義的角色具備建立及執行探索掃描作業所需的權限。如要查看確切的必要權限，請展開「Required permissions」(必要權限) 部分：

#### 所需權限

您必須具備下列權限，才能建立及執行探索掃描作業：

* 資料來源專案的 `bigquery.datasets.create`
* `storage.buckets.get`
  資料來源 bucket
* `storage.objects.get`
  資料來源 bucket
* `storage.objects.list`
  資料來源 bucket
* 資料來源專案的 `bigquery.datasets.get`
* 提供連線：
  + `bigquery.connections.delegate`
    BigQuery 連線
  + `bigquery.connections.use`
    BigQuery 連線

管理員或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，將這些權限授予 Knowledge Catalog 服務帳戶。

如果您具備必要權限，可管理 bucket 和專案的 IAM 存取權，請執行下列 `gcloud` 指令，將必要角色授予 Knowledge Catalog 服務帳戶：

```
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-dataplex.iam.gserviceaccount.com" \
    --role="roles/dataplex.discoveryServiceAgent"

gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-dataplex.iam.gserviceaccount.com" \
    --role="roles/dataplex.discoveryPublishingServiceAgent"
```

如果您建立 BigLake 資料表，也必須將 Dataplex Discovery BigLake 發布服務代理 (`roles/dataplex.discoveryBigLakePublishingServiceAgent`) 角色，授予 BigQuery 連線的服務帳戶。

更改下列內容：

* `BUCKET_NAME`：Cloud Storage bucket 的名稱 (例如 `my-bucket`)。
* `PROJECT_NUMBER`：已啟用 Dataplex API 的專案編號。
* `PROJECT_ID`：您的 Google Cloud 專案 ID。

### BigQuery 連線服務帳戶的必要角色

為確保 BigQuery 連線服務帳戶具備建立探索掃描作業所需的權限，請要求管理員將 Cloud Storage bucket 的 [Dataplex 探索服務代理](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.discoveryServiceAgent) (`roles/dataplex.discoveryServiceAgent`) IAM 角色授予 BigQuery 連線服務帳戶。

**重要事項：**您必須將這個角色授予 BigQuery 連線服務帳戶，*而非*使用者帳戶。如果未將角色授予正確的主體，可能會發生權限錯誤。
如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

管理員或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，將必要權限授予 BigQuery 連線服務帳戶。

如果您具備管理 bucket IAM 存取權的必要權限，可以執行下列 `gcloud` 指令，將 Dataplex Discovery 服務代理角色授予 BigQuery 連線服務帳戶：

```
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member="serviceAccount:CONNECTION_SERVICE_ACCOUNT" \
    --role="roles/dataplex.discoveryServiceAgent"
```

更改下列內容：

* `BUCKET_NAME`：Cloud Storage bucket 的名稱 (例如 `my-bucket`)。
* `CONNECTION_SERVICE_ACCOUNT`：與 BigQuery 連線相關聯的服務帳戶電子郵件地址。

### 使用者必要角色

如要取得建立及管理資料探索掃描作業所需的權限，請要求管理員授予您下列 IAM 角色：

* 具備 DataScan 資源的完整存取權限：專案的 [Dataplex DataScan 管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.dataScanAdmin) (`roles/dataplex.dataScanAdmin`)
* DataScan 資源的寫入權限：專案的 [Dataplex DataScan 編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.dataScanEditor) (`roles/dataplex.dataScanEditor`)
* 具備 DataScan 資源的讀取權限，結果除外：專案的 [Dataplex DataScan 檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.dataScanViewer) (`roles/dataplex.dataScanViewer`)
* 具備 DataScan 資源的讀取權限，包含結果：專案的 [Dataplex DataScan 資料檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/dataplex?hl=zh-tw#dataplex.dataScanDataViewer) (`roles/dataplex.dataScanDataViewer`)

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

這些預先定義的角色具備建立及管理資料探索掃描作業所需的權限。如要查看確切的必要權限，請展開「Required permissions」(必要權限) 部分：

#### 所需權限

您必須具備下列權限，才能建立及管理資料探索掃描作業：

* 在專案 `dataplex.datascans.create` 建立 DataScan
* 刪除專案或 DataScan 資源中的 DataScan：`dataplex.datascans.delete`
* 查看 DataScan 詳細資料 (不含結果)：專案或 DataScan 資源的 `dataplex.datascans.get`
* 查看 DataScan 詳細資料，包括結果：
  `dataplex.datascans.getData`
  專案或 DataScan 資源
* 列出 DataScan：專案或 DataScan 資源的 `dataplex.datascans.list`
* 執行 DataScan：專案或 DataScan 資源的 `dataplex.datascans.run`
* 更新 DataScan 的說明：專案或 DataScan 資源的 `dataplex.datascans.update`
* 查看專案或 DataScan 資源的 DataScan IAM 權限：`dataplex.datascans.getIamPolicy`
* 在專案或 DataScan 資源上設定 DataScan 的 IAM 權限：`dataplex.datascans.setIamPolicy`

您或許還可透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)取得這些權限。

您必須具備寫入權限，才能建立及管理 DataScan 資源。如果您具備管理專案 IAM 存取權的必要權限，可以執行下列 `gcloud` 指令，將 Dataplex DataScan 編輯者角色授予自己的使用者帳戶：

```
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:USER_EMAIL" \
    --role="roles/dataplex.dataScanEditor"
```

更改下列內容：

* `PROJECT_ID`：您的 Google Cloud 專案 ID。
* `USER_EMAIL`：您的使用者帳戶電子郵件地址 (例如 `name@example.com`)。

## 建立探索掃描作業

如要探索資料，您必須建立並執行探索掃描作業。您可以設定掃描排程，或視需要執行掃描。

執行探索掃描作業時，系統會在 BigQuery 中建立新的資料集，對應至掃描的 Cloud Storage bucket。BigQuery 資料集名稱與 Cloud Storage bucket 名稱相同。bucket 名稱中的無效字元會替換為底線。如果資料集名稱無法使用，系統會展開後置字串 (例如 `_discovered_001`)。資料集包含由探索掃描建立的 BigLake 外部或非 BigLake 外部資料表，可用於進一步分析。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 點選「建立」。

   1. 輸入掃描名稱。
   2. 在「**ID**」欄位中，輸入符合[資源
      命名慣例
      Google Cloud](https://docs.cloud.google.com/compute/docs/naming-resources?hl=zh-tw#resource-name-format)的專屬 ID。
      如未提供 ID，探索掃描作業會產生掃描 ID。
   3. 選用：提供掃描作業說明。
   4. 如要指定包含要掃描檔案的 Cloud Storage bucket，請在「Bucket」欄位中瀏覽並選取 bucket。
   5. 選用：提供用於篩選檔案的 glob 模式清單，定義要納入或排除探索掃描作業的資料。Knowledge Catalog 支援下列 glob 模式：

      * `*`：比對零或多個字元，不跨越目錄邊界。舉例來說，`*.csv` 符合 `file.csv`，但不符合 `folder/file.csv`。
      * `**`：比對零或多個字元，跨越目錄邊界。舉例來說，`**/*.csv` 符合 `file.csv` 和 `folder/subfolder/file.csv`。
      * `?`：比對一個字元。舉例來說，`file_?.csv` 符合 `file_1.csv` 和 `file_a.csv`，但不符合 `file_10.csv`。
      * `[...]`：比對一組字元中的一個字元。舉例來說，`[abc]` 會比對 `a`、`b` 或 `c`，而 `[a-z]` 會比對任何小寫字母。
      * `{...}`：比對逗號分隔的清單子模式。舉例來說，`{sun,moon,stars}` 符合 `sun`、`moon` 或 `stars`。
      * `\`：逸出字元 (`*`、`?` 或 `\`)。例如，`file\*.csv` 會比對常值檔案名稱 `file*.csv`。

      您可以指定下列類型的模式：

      * **Include**：如果只想掃描部分資料，請提供與要納入的物件相符的 glob 模式清單。
      * **排除**：提供與要排除的物件相符的 glob 模式清單。

      舉例來說，如要從探索掃描作業中排除 `gs://test_bucket/sub_directory/..`，請輸入 `**/sub_directory/**` 做為排除路徑。引號會導致錯誤。請務必輸入 `**/sub_directory/**`，而非 `"**/sub_directory/**"`。

      如果同時提供納入模式和排除模式，系統會先套用排除模式。
   6. 選用：在「Project ID」(專案 ID) 中，選取 BigQuery 資料集專案，其中包含探索掃描建立的 BigLake 外部或非 BigLake 外部資料表。如未提供，系統會在包含 Cloud Storage bucket 的專案中建立資料集。
   7. 在「Location type」(位置類型) 中，選取建立 BigQuery 發布資料集的「Region」(區域) 或「Multi-region」(多區域)。
   8. 如要根據掃描資料建立 BigLake 資料表，請在「Connection ID」(連線 ID) 欄位中提供 Google Cloud資源連線 ID。詳情請參閱「[Google Cloud BigQuery 中的資源連線](https://docs.cloud.google.com/bigquery/docs/connections-api-intro?hl=zh-tw#cloud-resource-connections)」。

      您可以在與 BigQuery 資料集相同的位置建立新的連線 ID，該位置[與 Cloud Storage bucket 位置相容](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw#storage-location-considerations)。

      如未提供資源連線 ID，探索掃描作業會建立[非 BigLake 外部資料表](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)。如要瞭解這些外部資料表類型之間的差異，以及探索服務為何會選擇其中一種，請參閱[行為差異比較](https://docs.cloud.google.com/bigquery/docs/external-data-sources?hl=zh-tw#external_data_source_feature_comparison)。
3. 在「Discovery frequency」(探索頻率) 部分，設定探索掃描的時間表：

   * **重複**：掃描作業會按照預先定義的時間表執行。提供開始時間、執行掃描的日期和頻率，例如每小時。
   * **隨需**：視需要執行掃描作業。
4. 選用：在「JSON or CSV specifications」(JSON 或 CSV 規格) 區段中，指定掃描作業應如何處理 JSON 和 CSV 檔案。選取「JSON or CSV specifications」(JSON 或 CSV 規格)。

   1. 如要設定 JSON 選項，請選取「Enable JSON parsing options」(啟用 JSON 剖析選項)。
      * **停用類型推論**：探索掃描作業是否應在掃描資料時推論資料類型。如果停用 JSON 資料的類型推論功能，所有資料欄都會註冊為原始類型，例如字串、數字或布林值。
      * **編碼格式**：資料的字元編碼，例如 UTF-8、US-ASCII 或 ISO-8859-1。如未指定值，系統會預設使用 UTF-8。
   2. 如要設定 CSV 選項，請選取「Enable CSV parsing options」(啟用 CSV 剖析選項)。
      * **停用類型推論**：探索掃描作業是否應在掃描資料時推論資料類型。如果停用 CSV 資料的類型推論功能，所有資料欄都會註冊為字串。
      * **標題列**：標題列數量，`0` 或 `1`。如果指定 `0` 值，探索掃描作業會推論標題，並從檔案中擷取資料欄名稱。預設值為 `0`。
      * **資料欄分隔符號字元**：用於分隔值的字元。請提供單一字元、`\r` (回車字元) 或 `\n` (換行字元)。預設值為半形逗號 (`,`)。
      * **編碼格式**：資料的字元編碼，例如 `UTF-8`、`US-ASCII` 或 `ISO-8859-1`。如未指定值，系統會預設使用 UTF-8。
5. 按一下「Create」(建立) (排定掃描作業)、「Run now」(立即執行) (隨選掃描作業) 或「Create and run」(建立並執行) (一次性掃描作業)。

   * **排定掃描**：按照您設定的時間表執行。
   * **隨選掃描**：建立後會先執行一次，之後可隨時執行。探索掃描可能需要幾分鐘才能執行完畢。
   * **一次性掃描**：自動執行。達到定義的存留時間 (TTL) 門檻時，系統會自動刪除該資料。TTL 值決定探索掃描執行後保持有效的時間長度。存留時間值可以介於 0 秒 (立即刪除) 到 365 天之間。如果探索掃描作業未指定存留時間，系統會在 24 小時後自動刪除。

### gcloud

如要建立探索掃描，請使用 [`gcloud dataplex datascans create
data-discovery`](https://docs.cloud.google.com/sdk/gcloud/reference/dataplex/datascans/create/data-discovery?hl=zh-tw) 指令。

```
gcloud dataplex datascans create data-discovery --location=LOCATION \
    --data-source-resource=BUCKET_PATH
```

更改下列內容：

* `LOCATION`：可建立探索掃描作業的位置
* `BUCKET_PATH`：要掃描的 bucket Cloud Storage 路徑

### REST

如要建立探索掃描作業，請使用 [`dataScans.create` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/create?hl=zh-tw)。

## 查詢已發布的 BigLake 資料表

執行探索掃描後，BigLake 資料表會發布至 BigQuery 的新資料集。接著，您可以在 BigQuery 中使用 SQL 分析資料表，或在 Managed Service for Apache Spark 中使用 Apache Spark 分析資料表。

### SQL

您可以在 BigQuery 中查看或查詢資料表。詳情請參閱「[執行查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw)」。

### Apache Spark

從 Managed Service for Apache Spark 查詢 BigLake 資料表之前，請先完成下列必要條件：

* 啟用 Dataproc API (`dataproc.googleapis.com`) 和 BigQuery API (`bigquery.googleapis.com`)。如需設定操作說明，請參閱「[查詢 BigQuery 資料表](https://docs.cloud.google.com/managed-spark/docs/guides/query-bigquery-tables?hl=zh-tw#before_you_begin)」中的必要條件。
* 將下列 IAM 角色授予使用者帳戶：

  + 專案的 [Dataproc 編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/dataproc?hl=zh-tw#dataproc.editor) (`roles/dataproc.editor`)
  + 附加至批次工作負載的服務帳戶 (預設為 Compute Engine 預設服務帳戶) 具備[服務帳戶使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`) 角色
* 將下列 IAM 角色授予工作負載的服務帳戶：

  + 專案中的 [Dataproc 工作站](https://docs.cloud.google.com/iam/docs/roles-permissions/dataproc?hl=zh-tw#dataproc.worker) (`roles/dataproc.worker`)
  + 專案的 [BigQuery 使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.user) (`roles/bigquery.user`)
  + 在包含已發布資料表的資料集，具備 [BigQuery 資料檢視者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.dataViewer) (`roles/bigquery.dataViewer`) 角色 (只有在已發布資料表與具體化資料集位於不同資料集時，才需要具備此角色)
  + 具備具體化資料集的 [BigQuery 資料編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.dataEditor) (`roles/bigquery.dataEditor`) 角色，可為查詢結果建立臨時資料表

如要進一步瞭解必要角色，請參閱「[提交 Apache Spark 批次工作負載](https://docs.cloud.google.com/managed-spark/docs/quickstarts/spark-batch?hl=zh-tw#grant-iam-roles)」和「[查詢 BigQuery 資料表](https://docs.cloud.google.com/managed-spark/docs/guides/query-bigquery-tables?hl=zh-tw#grant-iam-roles)」。

如要在 Managed Service for Apache Spark 批次工作負載中，使用 Spark SQL 查詢 BigLake 資料表，請按照下列步驟操作：

1. 建立 PySpark 指令碼，類似下列範例指令碼：

   ```
   from pyspark.sql import SparkSession
   session = (
       SparkSession.builder.appName("query-biglake-tables")
       .config("viewsEnabled", "true")
       .config("materializationDataset", "DATASET_ID")
       .config(
           "spark.hive.metastore.bigquery.project.id",
           "PROJECT_ID",
       )
       .config(
           "spark.hive.metastore.client.factory.class",
           "com.google.cloud.bigquery.metastore.client.BigQueryMetastoreClientFactory",
       )
       .enableHiveSupport()
       .getOrCreate()
   )

   session.sql("show databases").show()
   session.sql("use DATASET_ID").show()
   session.sql("show tables").show()

   sql = "SELECT * FROM DATASET_ID.TABLE_ID LIMIT 10"
   df = (
       session.read.format("bigquery")
       .option("dataset", "DATASET_ID")
       .load(sql)
   )
   df.show()
   ```

   更改下列內容：

   * `DATASET_ID`：BigQuery 資料集的 ID，其中包含 BigLake 資料表，且工作負載的服務帳戶具有 BigQuery 資料編輯者 (`roles/bigquery.dataEditor`) 角色，可建立臨時資料表。
   * `PROJECT_ID`：BigLake 資料表所在專案的 ID。
   * `TABLE_ID`：BigLake 資料表的 ID。
2. 使用 [`gcloud dataproc batches submit pyspark` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/dataproc/batches/submit/pyspark?hl=zh-tw)提交批次工作負載：

   ```
   gcloud dataproc batches submit pyspark SCRIPT_PATH \
       --region=REGION \
       --deps-bucket=gs://DEPS_BUCKET \
       --version=2.3
   ```

   更改下列內容：

   * `SCRIPT_PATH`：PySpark 指令碼的本機路徑或 Cloud Storage URI。
   * `REGION`：執行批次工作負載的 Google Cloud 區域，例如 `us-central1`。
   * `DEPS_BUCKET`：Cloud Storage bucket 的名稱，Managed Service for Apache Spark 會將本機工作負載依附元件上傳至該 bucket。提交本機檔案時，必須使用 `--deps-bucket` 旗標。如果指令碼已在 Cloud Storage 中，則可省略這個旗標。

   `--version=2.3` 旗標會指定支援的 `3.0` [Managed Service for Apache Spark 執行階段版本](https://docs.cloud.google.com/managed-spark/docs/concepts/versions/serverless-versions?hl=zh-tw#supported-dataproc-serverless-for-spark-runtime-versions)，以便與 `BigQueryMetastoreClientFactory` 類別相容。

   批次工作負載執行時，指令會將驅動程式輸出內容串流至終端機，並在完成時輸出完成訊息。輸出內容會列出專案中的資料集、`DATASET_ID` 中的資料表，以及 `TABLE_ID` 中最多 10 個資料列。

   如要進一步瞭解如何提交批次工作負載和其他選項 (例如指定自訂服務帳戶)，請參閱「[提交 Spark 批次工作負載](https://docs.cloud.google.com/managed-spark/docs/quickstarts/spark-batch?hl=zh-tw#submit_a_spark_batch_workload)」。

## 管理已發布的 BigLake 資料表

探索掃描作業會在 BigQuery 建立及管理已發布的 BigLake 資料表。根據預設，每次執行排定或隨選掃描時，探索掃描都會處理新資料探索、結構定義推論和結構定義演變。為表示中繼資料是由掃描作業管理，掃描作業會發布標籤 `metadata-managed-mode` 設為 `discovery-managed` 的資料表。

如要自行管理結構定義和其他中繼資料 (例如 CSV 或 JSON 選項)，請將 `metadata-managed-mode` 標籤設為 `user_managed`。這樣一來，下次執行探索掃描時，結構定義就不會變更。如果探索掃描推論出的結構定義不正確，或與特定資料表的預期結構定義不同，這個方法就很有用。如果將 `metadata-managed-mode` 標籤設為 `user_managed`，則可降低費用。

如要更新標籤，請[將標籤索引鍵](https://docs.cloud.google.com/bigquery/docs/updating-labels?hl=zh-tw#updating_a_table_or_view_label) `metadata-managed-mode` 的值編輯為 `user_managed`，而非 `discovery-managed`。在這種情況下，只要資料表附加了 `user_managed` 標籤，探索掃描作業就不會更新資料表的結構定義。

**注意：**即使資料表是由探索掃描作業管理，您仍可套用[資料欄層級安全性](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)和[資料列層級安全性](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw)等存取權政策。

### 更新已發布的 BigLake 資料表

如果 BigLake 資料表是透過探索掃描工作發布，且採用預設設定，則每次探索掃描工作按照排定的頻率執行時，系統都會自動更新結構定義和其他中繼資料。

如要更新已發布的 BigLake 資料表，請按照下列步驟操作：

1. 前往「BigQuery」頁面

   [前往「BigQuery」頁面](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. [更新一或多個資料表屬性](https://docs.cloud.google.com/bigquery/docs/managing-tables?hl=zh-tw#updating_table_properties)。
3. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
4. 在「Explorer」窗格中展開專案，點選「Datasets」(資料集)，然後選取資料集。
5. 依序點選**「總覽」>「資料表」**，然後選取資料表。
6. 在「詳細資料」分頁的「標籤」部分，檢查 **metadata-managed-mode** 標籤是否設為 `user_managed`。如果設為其他值，請按照下列步驟操作：

   1. 依序點選**「編輯」>「編輯詳細資料」**。
   2. 在「Labels」(標籤) 區段中，找出「metadata-managed-mode」鍵，並在旁邊的「Value」(值) 欄位中輸入 `user_managed`。
   3. 按一下「儲存」。

**注意：**結構定義更新後，資料表即可用於 SQL 和 Spark 查詢。下次執行探索掃描時，資料表中繼資料會維持不變。

### 刪除已發布的 BigLake 資料表

如要刪除已發布的 BigLake 資料表，請按照下列步驟操作：

1. [刪除 Cloud Storage bucket 中資料表的資料檔案](https://docs.cloud.google.com/storage/docs/deleting-objects?hl=zh-tw)。
2. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」頁面](https://console.cloud.google.com/bigquery?hl=zh-tw)
3. 點選左側窗格中的 explore「Explorer」。
4. 在「Explorer」窗格中展開專案，點選「Datasets」(資料集)，然後選取資料集。
5. 依序點選**「總覽」>「資料表」**，然後選取資料表。
6. 在「Details」(詳細資料) 分頁的「Labels」(標籤) 區段中，確認 **metadata-managed-mode** 標籤未設為 `user_managed`。如果設為 `user_managed`，請按照下列步驟操作：

   1. 依序點選**「編輯」>「編輯詳細資料」**。
   2. 在「Labels」(標籤) 區段中，找出「metadata-managed-mode」鍵，並在旁邊的「Value」(值) 欄位中輸入 `discovery_managed`。
   3. 按一下「儲存」。**注意：**如果 **metadata-managed-mode** 標籤設為 `user_managed`，探索掃描作業就不會覆寫資料表中繼資料，因此資料表不會遭到刪除。
7. 按一下「執行」。探索掃描作業會視需要執行。

探索掃描作業執行後，BigLake 資料表會從 BigQuery 刪除，無法透過 Spark 列出或查詢。

## 視需要執行探索掃描

如要視需要執行探索掃描，請選取下列其中一個選項：

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 按一下要執行的探索掃描。
3. 點選「立即執行」。

### gcloud

如要執行探索掃描，請使用 [`gcloud dataplex datascans run` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/dataplex/datascans/run?hl=zh-tw)：

```
gcloud dataplex datascans run DATASCAN \
    --location=LOCATION
```

更改下列內容：

* `LOCATION`：建立探索掃描作業的 Google Cloud 區域。
* `DATASCAN`：探索掃描作業的 ID。

### REST

如要視需要執行探索掃描，請使用 Dataplex API 中的 [`dataScans.run` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/run?hl=zh-tw)。

## 列出探索掃描作業

如要列出探索掃描作業，請選取下列其中一個選項。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 查看專案中建立的探索掃描作業清單。

### gcloud

```
gcloud dataplex datascans list --location=LOCATION \
    --project=PROJECT_ID
```

更改下列內容：

* `LOCATION`：專案的位置
* `PROJECT_ID`：您的 Google Cloud 專案 ID

### REST

如要擷取專案中的探索掃描清單，請使用 Dataplex API 中的 [`dataScans.list` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/list?hl=zh-tw)。

## 查看探索掃描作業

如要查看探索掃描，請選取下列其中一個選項。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 按一下要查看的探索掃描。

   * 「Scan details」(掃描詳細資料) 專區會顯示探索掃描作業的詳細資料。
   * 「Scan status」(掃描狀態) 專區會顯示最新掃描工作的探索結果。

### gcloud

```
gcloud dataplex datascans jobs describe JOB \
    --location=LOCATION \
    --datascan=DATASCAN \
    --view=FULL
```

更改下列內容：

* `JOB`：探索掃描工作的 ID。
* `LOCATION`：建立探索掃描作業的 Google Cloud 區域。
* `DATASCAN`：工作所屬探索掃描作業的 ID。

### REST

如要查看資料探索掃描結果，請使用 Dataplex API 中的 [`dataScans.get` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/get?hl=zh-tw)。

### 查看歷來探索掃描結果

如要查看歷來的探索掃描結果，請選取下列其中一個選項。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 按一下要查看詳細資料的探索掃描作業。
3. 選取「掃描記錄」分頁標籤。「Scan history」(掃描記錄) 分頁會提供過去工作的相關資訊，包括每項工作掃描的記錄數量、每項工作的狀態，以及工作的執行時間。
4. 如要查看工作的詳細資訊，請按一下「Job ID」(工作 ID) 欄中的工作。

### gcloud

```
gcloud dataplex datascans jobs list \
    --location=LOCATION \
    --datascan=DATASCAN
```

更改下列內容：

* `LOCATION`：建立探索掃描作業的 Google Cloud 區域。
* `DATASCAN`：工作所屬探索掃描作業的 ID。

### REST

如要查看探索掃描作業的所有工作，請使用 Dataplex API 中的 [`dataScans.jobs.list` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans.jobs/list?hl=zh-tw)。

## 更新探索掃描作業

如要變更探索掃描作業的時間表 (例如從隨選變更為週期性)，請更新探索掃描作業。

**注意：**一次性探索掃描作業無法更新。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 找到要更新的探索掃描作業，依序點選**「Actions」(動作) >
   「Edit」(編輯)**。
3. 編輯值。
4. 按一下「儲存」。

### gcloud

如要更新探索掃描作業，請使用 [`gcloud dataplex datascans update
data-discovery`](https://docs.cloud.google.com/sdk/gcloud/reference/dataplex/datascans/update/data-discovery?hl=zh-tw) 指令。

```
gcloud dataplex datascans update data-discovery \
    SCAN_ID \
    --location=LOCATION \
    --description=DESCRIPTION
```

更改下列內容：

* `SCAN_ID`：要更新的探索掃描作業 ID
* `LOCATION`：建立探索掃描作業的 Google Cloud 區域
* `DESCRIPTION`：探索掃描作業的新說明

### REST

如要更新探索掃描作業，請使用 Dataplex API 中的 [`dataScans.patch` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/patch?hl=zh-tw)。

## 刪除探索掃描作業

如要刪除探索掃描作業，請選取下列任一選項。

### 控制台

1. 前往 Google Cloud 控制台的「Cloud Storage discovery」(Cloud Storage 探索) 頁面。

   [前往 Cloud Storage 探索](https://console.cloud.google.com/dataplex/cloud-storage-discovery?hl=zh-tw)
2. 針對要刪除的探索掃描作業，依序點選**「Actions」(動作) >
   「Delete」(刪除)**。
3. 點選「刪除」。

### gcloud

```
gcloud dataplex datascans delete SCAN_ID \
    --location=LOCATION --async
```

更改下列內容：

* `SCAN_ID`：要刪除的探索掃描作業 ID
* `LOCATION`：建立探索掃描作業的 Google Cloud 區域

### REST

如要刪除探索掃描作業，請使用 Dataplex API 中的 [`dataScans.delete` 方法](https://docs.cloud.google.com/knowledge-catalog/docs/reference/rest/v1/projects.locations.dataScans/delete?hl=zh-tw)。

## 後續步驟

* 瞭解如何[在 Knowledge Catalog 中搜尋資源](https://docs.cloud.google.com/knowledge-catalog/docs/search-assets?hl=zh-tw)。
* 瞭解如何使用 [Knowledge Catalog 用戶端程式庫](https://docs.cloud.google.com/knowledge-catalog/docs/reference/libraries?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-09 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-09 (世界標準時間)。"],[],[]]