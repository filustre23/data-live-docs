Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# Amazon S3 資料移轉簡介

透過 Amazon S3 專用的 [BigQuery 資料移轉服務](https://docs.cloud.google.com/bigquery/docs/dts-introduction?hl=zh-tw)，您可以自動安排及管理從 Amazon S3 到 BigQuery 的週期性載入工作。

## 支援的檔案格式

BigQuery 資料移轉服務支援從 Amazon S3 載入下列其中一種格式的資料：

* 逗號分隔值 (CSV)
* JSON (以換行符號分隔)
* Avro
* Parquet
* ORC

## 支援的壓縮類型

Amazon S3 專用的 BigQuery 資料移轉服務支援載入壓縮資料。BigQuery 資料移轉服務支援的壓縮類型，與 BigQuery 載入工作支援的壓縮類型相同。詳情請參閱「[載入壓縮和未壓縮的資料](https://docs.cloud.google.com/bigquery/docs/batch-loading-data?hl=zh-tw#loading_compressed_and_uncompressed_data)」。

## Amazon S3 必備條件

從 Amazon S3 資料來源載入資料的必要事項

* 提供您來源資料的 Amazon S3 URI
* 具備存取金鑰 ID
* 具備私密存取金鑰
* 至少在 Amazon S3 來源資料上設定 AWS 代管政策 [`AmazonS3ReadOnlyAccess`](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage.html)

## Amazon S3 URI

提供 Amazon S3 URI 時，路徑必須採用以下格式：`s3://bucket/folder1/folder2/...`。您只需要提供頂層值區名稱。資料夾名稱為選填。如果指定的 URI 僅含有值區名稱，則會移轉值區中的所有檔案並載入到 BigQuery 中。

## Amazon S3 移轉作業執行階段參數化

Amazon S3 URI 和目的地資料表都可以[參數化](https://docs.cloud.google.com/bigquery/docs/s3-transfer-parameters?hl=zh-tw)，可讓您以按日期排列的 Amazon S3 值區載入資料。請注意，URI 的 bucket 部分無法參數化。Amazon S3 移轉作業使用的參數與 Cloud Storage 移轉作業使用的參數相同。

詳情請參閱「[移轉作業中的執行階段參數](https://docs.cloud.google.com/bigquery/docs/s3-transfer-parameters?hl=zh-tw)」。

## Amazon S3 移轉作業資料擷取

[設定 Amazon S3 移轉作業](https://docs.cloud.google.com/bigquery/docs/s3-transfer?hl=zh-tw#set_up_an_amazon_s3_data_transfer)時，您可以在移轉設定中選取「Write Preference」(寫入偏好設定)，指定資料載入 BigQuery 的方式。

寫入偏好設定有兩種：[增量移轉](#incremental_transfers)和[截斷移轉](#truncated_transfers)。

### 增量移轉作業

寫入偏好設定為 **`APPEND`** 或 **`WRITE_APPEND`** 的移轉設定 (也稱為增量移轉)，會將上次成功移轉後的新資料，逐步附加至 BigQuery 目的地資料表。如果移轉設定是以 **`APPEND`** 寫入偏好設定執行，BigQuery 資料移轉服務會篩選出上次成功執行移轉作業後修改過的檔案。為判斷檔案修改時間，BigQuery 資料移轉服務會查看檔案中繼資料的「上次修改時間」屬性。舉例來說，BigQuery 資料移轉服務會查看 Cloud Storage 檔案中的 [`updated` 時間戳記屬性](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#timestamps)。如果 BigQuery 資料移轉服務發現任何檔案的「上次修改時間」晚於上次成功移轉的時間戳記，就會以遞增移轉方式移轉這些檔案。

為示範漸進式移轉作業的運作方式，請參考下列 Cloud Storage 移轉範例。使用者在 2023-07-01T00:00Z 於 Cloud Storage bucket 建立名為 `file_1` 的檔案。`file_1` 的 [`updated` 時間戳記](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#timestamps)是檔案建立的時間。接著，使用者從 Cloud Storage bucket 建立遞增移轉作業，排定從 2023-07-01T03:00Z 開始，每天 03:00Z 執行一次。

* 在 2023-07-01T03:00Z，第一次移轉作業開始執行。由於這是這項設定的首次移轉作業，BigQuery 資料移轉服務會嘗試將符合來源 URI 的所有檔案載入目的地 BigQuery 資料表。移轉作業執行成功，BigQuery 資料移轉服務會將 `file_1` 成功載入目的地 BigQuery 資料表。
* 下次移轉作業執行時間為 2023-07-02T03:00Z，系統偵測到沒有任何檔案的 `updated` 時間戳記屬性大於上次成功移轉作業執行的時間 (2023-07-01T03:00Z)。移轉作業會成功執行，但不會將任何額外資料載入目的地 BigQuery 資料表。

上述範例說明 BigQuery 資料移轉服務如何查看來源檔案的 `updated` 時間戳記屬性，判斷來源檔案是否有任何變更，並在偵測到變更時移轉這些變更。

延續上述範例，假設使用者在 2023-07-03T00:00Z 於 Cloud Storage bucket 中建立另一個檔案，名為 `file_2`。`file_2` 的[`updated`時間戳記](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#timestamps)是檔案建立的時間。

* 下次移轉作業執行時 (2023-07-03T03:00Z)，系統會偵測到 `file_2` 的 `updated` 時間戳記大於上次成功執行的移轉作業 (2023-07-01T03:00Z)。假設移轉作業開始時因暫時性錯誤而失敗，在這種情況下，`file_2` 不會載入目的地 BigQuery 資料表。上次成功移轉作業執行的時間戳記仍為 2023-07-01T03:00Z。
* 下次移轉作業執行時間為 2023-07-04T03:00Z，系統偵測到 `file_2` 的 `updated` 時間戳記大於上次成功移轉作業執行的時間 (2023-07-01T03:00Z)。這次移轉作業順利完成，因此 `file_2` 成功載入至目的地 BigQuery 資料表。
* 下次移轉作業執行時間為 2023-07-05T03:00Z，系統未偵測到 `updated` 時間戳記晚於上次成功移轉作業執行時間 (2023-07-04T03:00Z) 的檔案。移轉作業會順利執行，但不會將任何額外資料載入目的地 BigQuery 資料表。

上述範例顯示，如果移轉失敗，就不會有任何檔案移轉至 BigQuery 目的地資料表。任何檔案變更都會在下次成功執行移轉作業時移轉。如果轉移作業失敗，後續任何成功的轉移作業都不會造成資料重複。如果移轉作業失敗，您也可以選擇在定期排程時間以外[手動觸發移轉作業](https://docs.cloud.google.com/bigquery/docs/working-with-transfers?hl=zh-tw#manually_trigger_a_transfer)。

**警告：**BigQuery 資料移轉服務會依據各來源檔案的「上次修改時間」屬性，判斷要移轉哪些檔案，如增量移轉範例所示。修改這些屬性可能會導致移轉作業略過特定檔案，或多次載入同一個檔案。在 BigQuery 資料移轉服務支援的各個儲存系統中，這項屬性可能會有不同的名稱。例如，Cloud Storage 物件會將這項屬性稱為 [`updated`](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#timestamps)。

### 截斷的轉移作業

如果移轉設定的寫入偏好設定為 **`MIRROR`** 或 **`WRITE_TRUNCATE`** (也稱為截斷移轉)，則每次執行移轉作業時，系統都會使用與來源 URI 相符的所有檔案資料，覆寫 BigQuery 目的地資料表中的資料。**`MIRROR`**：覆寫目的地資料表中的新資料副本。如果目的地資料表使用分區裝飾器，移轉作業只會覆寫指定分區中的資料。含有分區修飾符的目的地資料表格式為 `my_table${run_date}`，例如 `my_table$20230809`。

在一天內重複執行相同的增量或截斷移轉作業，不會導致資料重複。不過，如果您執行多項不同的移轉設定，且這些設定會影響同一個 BigQuery 目的地資料表，BigQuery 資料移轉服務可能會複製資料。

## Amazon S3 URI 對於萬用字元的支援範圍

如果來源資料分成多個檔案，且這些檔案共用同一個基本名稱，您可以在載入資料時，於 URI 中使用萬用字元。萬用字元由星號 (&ast;) 組成，可用於 Amazon S3 URI 的任何位置，但不能用於 bucket 名稱。

雖然 Amazon S3 URI 可以使用多個萬用字元，但如果 Amazon S3 URI 只指定一個萬用字元，則可以進行一些最佳化：

* 每次移轉作業的檔案數量上限[較高](#quotas_and_limits)。
* 萬用字元會跨越目錄邊界。例如，Amazon S3 URI `s3://my-bucket/*.csv` 會與檔案 `s3://my-bucket/my-folder/my-subfolder/my-file.csv` 相符。

## Amazon S3 URI 範例

### 範例 1

如要將 Amazon S3 中的單一檔案載入 BigQuery，請指定檔案的 Amazon S3 URI。

```
s3://my-bucket/my-folder/my-file.csv
```

### 範例 2

如要將 Amazon S3 bucket 中的所有檔案載入 BigQuery，請僅指定 bucket 名稱，並視需要加上萬用字元。

```
s3://my-bucket/
```

或

```
s3://my-bucket/*
```

請注意，`s3://my-bucket*` 不是允許的 Amazon S3 URI，因為值區名稱中不能使用萬用字元。

### 範例 3

如要從 Amazon S3 載入共用相同前置字串的所有檔案，請指定共同前置字串，後面加上萬用字元。

```
s3://my-bucket/my-folder/*
```

請注意，與從頂層 Amazon S3 bucket 載入所有檔案不同，萬用字元必須指定在 Amazon S3 URI 的結尾，才能載入任何檔案。

### 範例 4

如要從 Amazon S3 載入路徑相似的所有檔案，請指定通用前置字串，後面加上萬用字元。

```
s3://my-bucket/my-folder/*.csv
```

### 範例 5

請注意，萬用字元會跨越目錄，因此 `my-folder` 和 `my-folder` 子資料夾中的任何 `csv` 檔案都會載入 BigQuery。

如果 `logs` 資料夾下有這些來源檔案：

```
s3://my-bucket/logs/logs.csv
s3://my-bucket/logs/system/logs.csv
s3://my-bucket/logs/some-application/system_logs.log
s3://my-bucket/logs/logs_2019_12_12.csv
```

則會以下列方式識別：

```
s3://my-bucket/logs/*
```

### 範例 6

如果您有這些來源檔案，但只想移轉檔案名稱為 `logs.csv` 的檔案：

```
s3://my-bucket/logs.csv
s3://my-bucket/metadata.csv
s3://my-bucket/system/logs.csv
s3://my-bucket/system/users.csv
s3://my-bucket/some-application/logs.csv
s3://my-bucket/some-application/output.csv
```

則下列指令會找出名稱中含有 `logs.csv` 的檔案：

```
s3://my-bucket/*logs.csv
```

### 範例 7

使用多個萬用字元，可以更精確地控制要移轉的檔案，但[限制會較低](#quotas_and_limits)。如果使用多個萬用字元，每個萬用字元只會比對到子目錄內的路徑結尾。舉例來說，Amazon S3 中有下列來源檔案：

```
s3://my-bucket/my-folder1/my-file1.csv
s3://my-bucket/my-other-folder2/my-file2.csv
s3://my-bucket/my-folder1/my-subfolder/my-file3.csv
s3://my-bucket/my-other-folder2/my-subfolder/my-file4.csv
```

如果只想移轉 `my-file1.csv` 和 `my-file2.csv`，請使用下列 Amazon S3 URI 值：

```
s3://my-bucket/*/*.csv
```

由於萬用字元不會跨越目錄，因此這個 URI 會將移轉作業限制在 `my-folder1` 和 `my-other-folder2` 中的 CSV 檔案。子資料夾不會包含在轉移作業中。

## AWS 存取金鑰

存取金鑰 ID 和私密存取金鑰用於代表您存取 Amazon S3 資料。最佳做法是建立 Amazon S3 移轉作業專用的唯一存取金鑰 ID 和私密存取金鑰，以提供 BigQuery 資料移轉服務的最低存取權。如要瞭解如何管理存取金鑰，請參閱 [AWS 一般參考文件](https://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)。

## IP 限制

如果您使用 IP 限制存取 Amazon S3，則必須將 BigQuery 資料移轉服務 worker 使用的 IP 範圍新增至允許的 IP 清單。

如要將 IP 範圍新增為 Amazon S3 允許的公開 IP 位址，請參閱「[IP 限制](https://docs.cloud.google.com/storage-transfer/docs/source-amazon-s3?hl=zh-tw#ip_restrictions)」。

## 一致性考量

從 Amazon S3 移轉資料時，部分資料可能不會移轉至 BigQuery，尤其是最近才新增至 bucket 的檔案。檔案新增至 bucket 後，BigQuery 資料移轉服務約需 5 分鐘才能使用該檔案。

**重要事項：**為降低資料遺失的可能性，請將 Amazon S3 移轉作業排定在檔案新增至 bucket 後至少 5 分鐘執行。

## 傳出資料移轉費用最佳做法

如果目的地資料表設定不正確，從 Amazon S3 移轉資料可能會失敗。可能導致設定不當的原因包括：

* 目的地資料表不存在。
* 未定義資料表結構定義。
* 資料表結構定義與要移轉的資料不相容。

為避免 Amazon S3 傳出資料移轉費用，請先使用少量但具代表性的檔案測試移轉作業。「小型」代表測試應具有較小的資料大小和檔案數量。

## 定價

如要瞭解 BigQuery 資料移轉服務的定價，請參閱「[定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#data-transfer-service-pricing)」頁面。

請注意，使用這項服務可能必須支付其他產品 (非 Google) 的使用費用。詳情請參閱 [Amazon S3 定價頁面](https://aws.amazon.com/s3/pricing/)。

## 配額與限制

BigQuery 資料移轉服務會使用載入工作，將 Amazon S3 資料載入 BigQuery。載入工作的 BigQuery [配額和限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#load_jobs)，皆適用於週期性 Amazon S3 移轉作業，但須額外考量下列事項：

| 值 | 限制 |
| --- | --- |
| 每項載入工作移轉作業的大小上限 | 15 TB |
| Amazon S3 URI 包含 0 或 1 個萬用字元時，每次移轉作業執行的檔案數量上限 | 10,000,000 個檔案 |
| Amazon S3 URI 包含多個萬用字元時，每次轉移作業執行的檔案數量上限 | 10,000 個檔案 |

## 後續步驟

* 瞭解如何[設定 Amazon S3 移轉作業](https://docs.cloud.google.com/bigquery/docs/s3-transfer?hl=zh-tw)。
* 瞭解 [S3 移轉作業中的執行階段參數](https://docs.cloud.google.com/bigquery/docs/s3-transfer-parameters?hl=zh-tw)。
* 進一步瞭解 [BigQuery 資料移轉服務](https://docs.cloud.google.com/bigquery/docs/dts-introduction?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]