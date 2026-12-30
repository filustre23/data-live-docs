Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 將資料表資料匯出至 Cloud Storage

您可以將 BigQuery 資料表資料匯出至 Cloud Storage，格式為 CSV、JSON、Avro 或 Parquet，以便備份、封存或在其他工具中處理。[將資料載入 BigQuery](https://docs.cloud.google.com/bigquery/docs/loading-data?hl=zh-tw) 後，您可以使用 Google Cloud 控制台、bq 指令列工具、API、用戶端程式庫或[其他匯出方法](#other_export_options)匯出資料。

## 匯出限制

當您從 BigQuery 匯出資料時，請注意以下幾點：

**注意：**如要將資料匯出至 Cloud Storage bucket，強烈建議您停用 bucket 的 [bucket 鎖定](https://docs.cloud.google.com/storage/docs/using-bucket-lock?hl=zh-tw#set-policy)和[虛刪除](https://docs.cloud.google.com/storage/docs/use-soft-delete?hl=zh-tw)資料保留政策。如果匯出至設有這類資料保留政策的值區，BigQuery 會嘗試將檔案重寫至值區，但如果值區的資料保留政策禁止覆寫檔案，這項操作可能會失敗，並產生額外費用。匯出完成後，您可以重新啟用這些政策。

* 您無法將資料表資料匯出至本機檔案、Google 試算表或 Google 雲端硬碟。唯一支援的匯出位置是 Cloud Storage。如要瞭解如何儲存查詢結果，請參閱「[下載及儲存查詢結果](https://docs.cloud.google.com/bigquery/docs/writing-results?hl=zh-tw#downloading-saving-results-console)」。
* 您最多可以將 1 GB 的邏輯資料表資料匯出至單一檔案。如果您匯出的資料超過 1 GB，請使用[萬用字元](https://docs.cloud.google.com/bigquery/docs/exporting-data?hl=zh-tw#exporting_data_into_one_or_more_files)將資料匯出到多個檔案。將資料匯出至多個檔案時，檔案大小會有所不同。如要[限制匯出檔案的大小](#limit_the_exported_file_size)，您可以將資料分區，並匯出各個分區。如要進一步瞭解匯出大型資料表及相關建議，請參閱「[大型資料表匯出注意事項](https://docs.cloud.google.com/bigquery/docs/export-intro?hl=zh-tw#large_table_export_considerations)」。
* 使用 `EXPORT DATA` 陳述式時，無法保證產生的檔案大小。
* 擷取工作產生的檔案數量可能不盡相同。
* 您無法將巢狀與重複資料匯出成 CSV 格式。Avro、JSON 和 Parquet 匯出作業支援巢狀和重複資料。
* 以 [JSON](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types?hl=zh-tw#json_type) 格式匯出資料時，[INT64](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types?hl=zh-tw#integer_types) (整數) 資料類型會編碼為 JSON 字串，以便在其他系統讀取資料時保留 64 位元精確度。
* 您無法在單一擷取工作中匯出多個資料表的資料。
* 使用 Google Cloud 控制台匯出資料時，只能選擇 `GZIP` 壓縮類型。
* 以 JSON 格式匯出資料表時，系統會使用 Unicode 標記 `\uNNNN` 轉換符號 `<`、`>` 和 `&`，其中 `N` 是十六進位數字。舉例來說，`profit&loss` 會變為 `profit\u0026loss`。這項 Unicode 轉換作業是為了避免安全漏洞。
* 除非您使用 [`EXPORT DATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement) 陳述式，並在 `query_statement` 中指定 `ORDER BY` 子句，否則無法保證匯出的資料表資料順序。匯出至多個檔案時，所有產生的檔案都會保留全域排序序列。
* BigQuery 不支援在初始雙斜線後方包含多個連續斜線的 Cloud Storage 資源路徑。Cloud Storage 物件名稱可以包含多個連續斜線 (「/」) 字元。不過，BigQuery 會將多個連續斜線轉換為單一斜線。舉例來說，下列資源路徑雖然在 Cloud Storage 中有效，但在 BigQuery 中無法運作：`gs://bucket/my//object//name`。
* 在擷取工作執行期間，載入 BigQuery 的任何新資料都不會納入該擷取工作。您必須建立新的擷取工作，才能匯出新資料。
* 即使 `overwrite` 選項設為 `false`，Cloud Storage 物件[產生編號](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#generation-number)仍可能在匯出期間或匯出後不久變更。請勿在匯出後立即固定世代編號。詳情請參閱「[物件世代編號和覆寫](#object-overwrites)」。
* `EXPORT DATA` 陳述式和擷取工作不會建立完成標記檔案，例如 `_SUCCESS` 或資訊清單檔案。如果匯出工作失敗，BigQuery 會捨棄進行中的 shard 上傳作業，但已在 Cloud Storage 中完成的 shard 仍會保留在 bucket 中。

## 事前準備

授予 [Identity and Access Management (IAM)](https://docs.cloud.google.com/iam/docs?hl=zh-tw) 角色，讓使用者具備執行本文件中各項工作所需的權限。

### 所需權限

如要執行本文件中的工作，您必須具備下列權限。

#### 從 BigQuery 資料表匯出資料的權限

如要從 BigQuery 資料表匯出資料，您必須具備 `bigquery.tables.export` IAM 權限。

下列各項預先定義的 IAM 角色都包含 `bigquery.tables.export` 權限：

* `roles/bigquery.dataViewer`
* `roles/bigquery.dataOwner`
* `roles/bigquery.dataEditor`
* `roles/bigquery.admin`

#### 執行擷取工作的權限

如要執行擷取[工作](https://docs.cloud.google.com/bigquery/docs/managing-jobs?hl=zh-tw)，您必須具備 `bigquery.jobs.create` IAM 權限。

下列各項預先定義的 IAM 角色，都包含執行擷取工作所需的權限：

* `roles/bigquery.user`
* `roles/bigquery.jobUser`
* `roles/bigquery.admin`

#### 將資料寫入 Cloud Storage bucket 的權限

如要將資料寫入現有的 Cloud Storage bucket，您必須具備下列 IAM 權限：

* `storage.objects.create`
* `storage.objects.delete`

下列各項預先定義的 IAM 角色，都包含將資料寫入現有 Cloud Storage bucket 所需的權限：

* `roles/storage.objectAdmin`
* `roles/storage.admin`

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 匯出格式與壓縮類型

BigQuery 支援下列匯出資料用的資料格式與壓縮類型：

| 資料格式 | 支援的壓縮類型 | 說明 |
| --- | --- | --- |
| CSV | GZIP | 您可以使用 [`--field_delimiter`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_extract) bq 指令列工具旗標或 [`configuration.extract.fieldDelimiter`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw#jobconfigurationextract) 擷取工作屬性，控制匯出資料中的 CSV 分隔符號。  不支援巢狀與重複資料。 |
| JSON | GZIP | 支援巢狀和重複資料。 |
| Avro | DEFLATE、SNAPPY | Avro 不支援以 GZIP 格式匯出項目。  支援巢狀和重複資料。請參閱 [Avro 匯出詳細資料](#avro_export_details)。 |
| Parquet | SNAPPY、GZIP、ZSTD | 支援巢狀和重複資料。請參閱 [Parquet 匯出詳細資料](#parquet_export_details)。 |

## 匯出資料

以下各節將說明如何將資料表資料、資料表中繼資料和查詢結果匯出至 Cloud Storage。

### 匯出資料表資料

請透過下列方式匯出資料表的資料：

* 使用 Google Cloud 控制台
* 在 bq 指令列工具中使用 [`bq extract`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_extract) 指令
* 使用 API 或用戶端程式庫提交 `extract` 工作

請選取下列其中一個選項：

### 控制台

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」頁面](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案，依序點選「Datasets」(資料集) 和資料集。
4. 依序點選**「總覽」>「資料表」**，然後選取資料表。
5. 在詳細資料窗格中，依序點選
   **「More」(更多) >「Export to Google Cloud Storage」(匯出至 Google Cloud Storage)**。
6. 在「Export to Google Storage」(匯出至 Google Cloud Storage) 對話方塊中：

   * 在「GCS Location」(GCS 位置) 部分，瀏覽要匯出資料的值區、資料夾或檔案。
   * 在「Export format」(匯出格式)，選擇匯出資料的格式：CSV、JSON (以換行符號分隔)、Avro 或 Parquet。
   * 在「Compression」(壓縮) 部分，選取壓縮格式，或選取 `None` 表示不壓縮。
7. 按一下「儲存」即可匯出表格。

如要查看工作進度，請在「Explorer」窗格中點選「Job history」(工作記錄)，然後尋找「EXTRACT」(擷取) 類型工作。

如要將檢視表匯出至 Cloud Storage，請使用 [`EXPORT DATA OPTIONS` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw)。

### SQL

使用 [`EXPORT DATA` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement)。下列範例會從名為 `mydataset.table1` 的資料表匯出所選欄位：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   EXPORT DATA
     OPTIONS (
       uri = 'gs://bucket/folder/*.csv',
       format = 'CSV',
       overwrite = true,
       header = true,
       field_delimiter = ';')
   AS (
     SELECT field1, field2
     FROM mydataset.table1
     ORDER BY field1
   );
   ```
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

**注意：**`EXPORT DATA` 陳述式中的 `LIMIT` 子句通常會導致匯出工作執行速度緩慢。因此，我們不建議在 `EXPORT DATA` 陳述式中使用 `LIMIT` 子句。

### bq

使用 [`bq extract`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_extract) 指令，並加上 `--destination_format` 旗標。

(選用) 提供 `--location` 旗標，並將值設為您的[位置](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。

其他選用標記包括：

* `--compression`：匯出檔案所用的壓縮類型。
* `--field_delimiter`：匯出作業在採用 CSV 格式的輸出檔案中，用來表示不同資料欄之間界線的字元。`\t` 和 `tab` 都可用來表示 Tab 字元分隔。
* `--print_header`：如果有指定該旗標，系統在列印有標頭的格式 (例如 CSV) 時，就會列印標頭列。

```
bq extract --location=location \
--destination_format format \
--compression compression_type \
--field_delimiter delimiter \
--print_header=boolean \
project_id:dataset.table \
gs://bucket/filename.ext
```

其中：

* location 是您的位置名稱。`--location` 是選用旗標。舉例來說，如果您在東京地區使用 BigQuery，就可以將旗標的值設為 `asia-northeast1`。您可以使用 [.bigqueryrc 檔案](https://docs.cloud.google.com/bigquery/docs/bq-command-line-tool?hl=zh-tw#setting_default_values_for_command-line_flags)設定位置的預設值。
* format 是匯出資料的格式：`CSV`、`NEWLINE_DELIMITED_JSON`、`AVRO` 或 `PARQUET`。
* compression\_type 是資料格式支援的壓縮類型。請參閱「[匯出格式和壓縮類型](#export_formats_and_compression_types)」。
* delimiter 是在 CSV 匯出檔案中，用來表示資料欄邊界的字元。`\t` 和 `tab` 都是可接受的 Tab 分隔名稱。
* boolean 為 `true` 或 `false`。設定為 `true` 時，如果資料格式支援標頭，系統在列印匯出的資料時就會列印標頭列。預設值為 `true`。
* project\_id 是您的專案 ID。
* dataset 是來源資料集的名稱。
* table 是要匯出的資料表。如果您使用[分區裝飾器](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw#partition_decorators)，則必須在資料表路徑前後加上單引號，或逸出 `$` 字元。
* bucket 是要匯出資料的 Cloud Storage bucket 名稱。BigQuery 資料集和 Cloud Storage bucket 必須位於相同的[位置](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。
* filename.ext 是匯出資料檔案的名稱和副檔名。您可以使用[萬用字元](#exporting_data_into_one_or_more_files)，將資料匯出至多個檔案。

範例：

舉例來說，下列指令會把 `mydataset.mytable` 匯出成名為 `myfile.csv` 的 gzip 壓縮檔，`myfile.csv` 儲存在名為 `example-bucket` 的 Cloud Storage bucket。

```
bq extract \
--compression GZIP \
'mydataset.mytable' \
gs://example-bucket/myfile.csv
```

預設目的地格式為 CSV。如要匯出為 JSON 或 Avro 格式，請使用 `destination_format` 旗標並將其設為 `NEWLINE_DELIMITED_JSON` 或 `AVRO`。例如：

```
bq extract \
--destination_format NEWLINE_DELIMITED_JSON \
'mydataset.mytable' \
gs://example-bucket/myfile.json
```

下列指令會把 `mydataset.mytable` 匯出成採用 Snappy 壓縮類型的 Avro 格式檔案，檔案名稱為 `myfile.avro`。`myfile.avro` 會匯出至名為 `example-bucket` 的 Cloud Storage bucket。

```
bq extract \
--destination_format AVRO \
--compression SNAPPY \
'mydataset.mytable' \
gs://example-bucket/myfile.avro
```

下列指令會將 `mydataset.my_partitioned_table` 的單一分區匯出至 Cloud Storage 中的 CSV 檔案：

```
bq extract \
--destination_format CSV \
'mydataset.my_partitioned_table$0' \
gs://example-bucket/single_partition.csv
```

### API

如要匯出資料，請建立 `extract` 工作，並填入工作設定。

**注意：**如要將資料匯出為 Parquet 格式，使用[「BigQuery export to Parquet (via BigQuery Storage API)」(BigQuery 匯出至 Parquet (透過 BigQuery Storage API)) 範本](https://docs.cloud.google.com/dataflow/docs/guides/templates/provided/bigquery-to-parquet?hl=zh-tw)，可能比編寫自訂解決方案更快。

(選擇性操作) 在[工作資源](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs?hl=zh-tw)的 `jobReference` 區段中，於 `location` 屬性內指定您的位置。

1. 建立指向 BigQuery 來源資料與 Cloud Storage 目的地的擷取工作。
2. 指定來源資料表，方法是使用包含專案 ID、資料集 ID 和資料表 ID 的 `sourceTable` 設定物件。
3. `destination URI(s)` 屬性必須完整，格式為 `gs://bucket/filename.ext`。每個 URI 只能包含一個「\*」萬用字元，且必須位於 bucket 名稱之後。
4. 設定 `configuration.extract.destinationFormat` 屬性以指定資料格式。舉例來說，如要匯出 JSON 檔案，請將此屬性值設為 `NEWLINE_DELIMITED_JSON`。
5. 如要檢查工作狀態，請呼叫 [jobs.get(job\_id)](https://docs.cloud.google.com/bigquery/docs/reference/v2/jobs/get?hl=zh-tw)，並提供初始要求傳回的工作 ID。

   * 如果是 `status.state = DONE`，代表工作已順利完成。
   * 如果出現 `status.errorResult` 屬性，代表要求執行失敗，且該物件將包含所發生錯誤的相關訊息。
   * 如果沒有 `status.errorResult`，表示工作已順利完成，但可能發生一些非嚴重錯誤。非致命錯誤會列在傳回的工作物件 `status.errors` 屬性中。

**API 附註：**

* 最佳做法是產生專屬 ID，並在呼叫 `jobs.insert` 建立工作時，將該 ID 做為 `jobReference.jobId` 傳遞。這個方法較不受網路故障問題的影響，因為用戶端可對已知的工作 ID 進行輪詢或重試。
* 針對指定的工作 ID 呼叫 `jobs.insert` 算是種冪等運算；換句話說，您可以針對同一個工作 ID 重試作業無數次，但在這些作業中最多只會有一個成功。

### C#

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 C# 設定操作說明進行操作。詳情請參閱 [BigQuery C# API 參考文件](https://docs.cloud.google.com/dotnet/docs/reference/Google.Cloud.BigQuery.V2/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
using Google.Cloud.BigQuery.V2;
using System;

public class BigQueryExtractTable
{
    public void ExtractTable(
        string projectId = "your-project-id",
        string bucketName = "your-bucket-name")
    {
        BigQueryClient client = BigQueryClient.Create(projectId);
        // Define a destination URI. Use a single wildcard URI if you think
        // your exported data will be larger than the 1 GB maximum value.
        string destinationUri = $"gs://{bucketName}/shakespeare-*.csv";
        BigQueryJob job = client.CreateExtractJob(
            projectId: "bigquery-public-data",
            datasetId: "samples",
            tableId: "shakespeare",
            destinationUri: destinationUri
        );
        job = job.PollUntilCompleted().ThrowOnAnyError();  // Waits for the job to complete.
        Console.Write($"Exported table to {destinationUri}.");
    }
}
```

### Go

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Go 設定操作說明進行操作。詳情請參閱 [BigQuery Go API 參考文件](https://godoc.org/cloud.google.com/go/bigquery)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import (
	"context"
	"fmt"

	"cloud.google.com/go/bigquery"
)

// exportTableAsCompressedCSV demonstrates using an export job to
// write the contents of a table into Cloud Storage as CSV.
func exportTableAsCSV(projectID, gcsURI string) error {
	// projectID := "my-project-id"
	// gcsUri := "gs://mybucket/shakespeare.csv"
	ctx := context.Background()
	client, err := bigquery.NewClient(ctx, projectID)
	if err != nil {
		return fmt.Errorf("bigquery.NewClient: %v", err)
	}
	defer client.Close()

	srcProject := "bigquery-public-data"
	srcDataset := "samples"
	srcTable := "shakespeare"

	gcsRef := bigquery.NewGCSReference(gcsURI)
	gcsRef.FieldDelimiter = ","

	extractor := client.DatasetInProject(srcProject, srcDataset).Table(srcTable).ExtractorTo(gcsRef)
	extractor.DisableHeader = true
	// You can choose to run the job in a specific location for more complex data locality scenarios.
	// Ex: In this example, source dataset and GCS bucket are in the US.
	extractor.Location = "US"

	job, err := extractor.Run(ctx)
	if err != nil {
		return err
	}
	status, err := job.Wait(ctx)
	if err != nil {
		return err
	}
	if err := status.Err(); err != nil {
		return err
	}
	return nil
}
```

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.RetryOption;
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.Job;
import com.google.cloud.bigquery.Table;
import com.google.cloud.bigquery.TableId;
import org.threeten.bp.Duration;

public class ExtractTableToCsv {

  public static void runExtractTableToCsv() {
    // TODO(developer): Replace these variables before running the sample.
    String projectId = "bigquery-public-data";
    String datasetName = "samples";
    String tableName = "shakespeare";
    String bucketName = "my-bucket";
    String destinationUri = "gs://" + bucketName + "/path/to/file";
    // For more information on export formats available see:
    // https://cloud.google.com/bigquery/docs/exporting-data#export_formats_and_compression_types
    // For more information on Job see:
    // https://googleapis.dev/java/google-cloud-clients/latest/index.html?com/google/cloud/bigquery/package-summary.html

    String dataFormat = "CSV";
    extractTableToCsv(projectId, datasetName, tableName, destinationUri, dataFormat);
  }

  // Exports datasetName:tableName to destinationUri as raw CSV
  public static void extractTableToCsv(
      String projectId,
      String datasetName,
      String tableName,
      String destinationUri,
      String dataFormat) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(projectId, datasetName, tableName);
      Table table = bigquery.getTable(tableId);

      Job job = table.extract(dataFormat, destinationUri);

      // Blocks until this job completes its execution, either failing or succeeding.
      Job completedJob =
          job.waitFor(
              RetryOption.initialRetryDelay(Duration.ofSeconds(1)),
              RetryOption.totalTimeout(Duration.ofMinutes(3)));
      if (completedJob == null) {
        System.out.println("Job not executed since it no longer exists.");
        return;
      } else if (completedJob.getStatus().getError() != null) {
        System.out.println(
            "BigQuery was unable to extract due to an error: \n" + job.getStatus().getError());
        return;
      }
      System.out.println(
          "Table export successful. Check in GCS bucket for the " + dataFormat + " file.");
    } catch (BigQueryException | InterruptedException e) {
      System.out.println("Table extraction job was interrupted. \n" + e.toString());
    }
  }
}
```

### Node.js

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Node.js 設定操作說明進行操作。詳情請參閱 [BigQuery Node.js API 參考文件](https://googleapis.dev/nodejs/bigquery/latest/index.html)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
// Import the Google Cloud client libraries
const {BigQuery} = require('@google-cloud/bigquery');
const {Storage} = require('@google-cloud/storage');

const bigquery = new BigQuery();
const storage = new Storage();

async function extractTableToGCS() {
  // Exports my_dataset:my_table to gcs://my-bucket/my-file as raw CSV.

  /**
   * TODO(developer): Uncomment the following lines before running the sample.
   */
  // const datasetId = "my_dataset";
  // const tableId = "my_table";
  // const bucketName = "my-bucket";
  // const filename = "file.csv";

  // Location must match that of the source table.
  const options = {
    location: 'US',
  };

  // Export data from the table into a Google Cloud Storage file
  const [job] = await bigquery
    .dataset(datasetId)
    .table(tableId)
    .extract(storage.bucket(bucketName).file(filename), options);

  console.log(`Job ${job.id} created.`);

  // Check the job's status for errors
  const errors = job.status.errors;
  if (errors && errors.length > 0) {
    throw errors;
  }
}
```

### PHP

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 PHP 設定操作說明進行操作。詳情請參閱 [BigQuery PHP API 參考文件](https://docs.cloud.google.com/php/docs/reference/cloud-bigquery/latest/BigQueryClient?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
use Google\Cloud\BigQuery\BigQueryClient;

/**
 * Extracts the given table as json to given GCS bucket.
 *
 * @param string $projectId The project Id of your Google Cloud Project.
 * @param string $datasetId The BigQuery dataset ID.
 * @param string $tableId The BigQuery table ID.
 * @param string $bucketName Bucket name in Google Cloud Storage
 */
function extract_table(
    string $projectId,
    string $datasetId,
    string $tableId,
    string $bucketName
): void {
    $bigQuery = new BigQueryClient([
      'projectId' => $projectId,
    ]);
    $dataset = $bigQuery->dataset($datasetId);
    $table = $dataset->table($tableId);
    $destinationUri = "gs://{$bucketName}/{$tableId}.json";
    // Define the format to use. If the format is not specified, 'CSV' will be used.
    $format = 'NEWLINE_DELIMITED_JSON';
    // Create the extract job
    $extractConfig = $table->extract($destinationUri)->destinationFormat($format);
    // Run the job
    $job = $table->runJob($extractConfig);  // Waits for the job to complete
    printf('Exported %s to %s' . PHP_EOL, $table->id(), $destinationUri);
}
```

### Python

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Python 設定操作說明進行操作。詳情請參閱 [BigQuery Python API 參考文件](https://docs.cloud.google.com/python/docs/reference/bigquery/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
# from google.cloud import bigquery
# client = bigquery.Client()
# bucket_name = 'my-bucket'
project = "bigquery-public-data"
dataset_id = "samples"
table_id = "shakespeare"

destination_uri = "gs://{}/{}".format(bucket_name, "shakespeare.csv")
dataset_ref = bigquery.DatasetReference(project, dataset_id)
table_ref = dataset_ref.table(table_id)

extract_job = client.extract_table(
    table_ref,
    destination_uri,
    # Location must match that of the source table.
    location="US",
)  # API request
extract_job.result()  # Waits for job to complete.

print(
    "Exported {}:{}.{} to {}".format(project, dataset_id, table_id, destination_uri)
)
```

### Ruby

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Ruby 設定操作說明進行操作。詳情請參閱 [BigQuery Ruby API 參考文件](https://googleapis.dev/ruby/google-cloud-bigquery/latest/Google/Cloud/Bigquery.html)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
require "google/cloud/bigquery"

def extract_table bucket_name = "my-bucket",
                  dataset_id  = "my_dataset_id",
                  table_id    = "my_table_id"
  bigquery = Google::Cloud::Bigquery.new
  dataset  = bigquery.dataset dataset_id
  table    = dataset.table    table_id

  # Define a destination URI. Use a single wildcard URI if you think
  # your exported data will be larger than the 1 GB maximum value.
  destination_uri = "gs://#{bucket_name}/output-*.csv"

  extract_job = table.extract_job destination_uri do |config|
    # Location must match that of the source table.
    config.location = "US"
  end
  extract_job.wait_until_done! # Waits for the job to complete

  puts "Exported #{table.id} to #{destination_uri}"
end
```

### 匯出資料表中繼資料

如要從 [Iceberg 資料表](https://docs.cloud.google.com/bigquery/docs/iceberg-tables?hl=zh-tw)匯出資料表中繼資料，請使用下列 SQL 陳述式：

```
EXPORT TABLE METADATA FROM `[[PROJECT_NAME.]DATASET_NAME.]TABLE_NAME`;
```

更改下列內容：

* PROJECT\_NAME：資料表所屬專案的名稱。預設值為執行這項查詢的專案。
* DATASET\_NAME：資料表的資料集名稱。
* TABLE\_NAME：資料表名稱。

匯出的中繼資料位於 STORAGE\_URI`/metadata` 資料夾，其中 STORAGE\_URI 是在選項中設定的資料表儲存位置。

### 匯出查詢結果

您可以按照下列步驟，在 Google Cloud 控制台中將查詢結果匯出至 Cloud Storage：

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」頁面](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選「add\_box SQL 查詢」。
3. 在「查詢編輯器」文字區域中，輸入有效的 GoogleSQL 查詢。
4. 按一下「執行」。
5. 傳回結果後，依序點選「儲存結果」>「Cloud Storage」。
6. 在「Export to Google Storage」(匯出至 Google Cloud Storage) 對話方塊中：

   * 在「GCS Location」(GCS 位置) 部分，瀏覽要匯出資料的值區、資料夾或檔案。
   * 在「Export format」(匯出格式)，選擇匯出資料的格式：CSV、JSON (以換行符號分隔)、Avro 或 Parquet。
   * 在「Compression」(壓縮) 部分，選取壓縮格式，或選取 `None` 表示不壓縮。
7. 按一下「儲存」，匯出查詢結果。

如要查看工作進度，請展開「Job history」(工作記錄) 窗格，然後尋找類型為 `EXTRACT` 的工作。

## 其他匯出資料的方式

您也可以使用 [`EXPORT DATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement) 陳述式匯出查詢結果。您可以使用 [`EXPORT DATA OPTIONS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#gcs_s3_export_option) 指定匯出資料的格式。

最後，您可以使用 [Dataflow](https://docs.cloud.google.com/dataflow/what-is-google-cloud-dataflow?hl=zh-tw) 等服務從 BigQuery 讀取資料，而非從 BigLake 匯出資料。如要進一步瞭解如何使用 Dataflow 從 BigQuery 讀取及寫入資料，請參閱 [BigQuery I/O 說明文件](https://beam.apache.org/documentation/io/built-in/google-bigquery)。

## Avro 匯出詳細資料

BigQuery 可以透過以下方式表示 Avro 格式的資料：

* 結果匯出檔案是 Avro 容器檔案。
* 每個 BigQuery 資料列都會表示為一筆 Avro 記錄。巢狀資料會以巢狀記錄物件來表示。
* `REQUIRED` 欄位會表示為對應 Avro 類型。舉例來說，BigQuery 的 `INTEGER` 類型就會對應到 Avro 的 `LONG` 類型。
* `NULLABLE` 欄位會表示為對應類型的 Avro Union 與「空值」。
* `REPEATED` 欄位會表示為 Avro 陣列。
* 在擷取工作和匯出資料 SQL 中，`TIMESTAMP` 資料類型預設會以 `timestamp-micros` 邏輯類型表示 (會標註 Avro `LONG` 類型)。(注意：您可以將 `use_avro_logical_types=False` 新增至 `Export Data Options`，停用邏輯類型，改為在時間戳記資料欄使用 `string` 類型，但在擷取工作中，一律會使用 Avro 邏輯類型)。
* 在匯出資料 SQL 中，`DATE` 資料類型預設會以 `date` 邏輯類型表示 (會為 Avro `INT` 類型加上註解)，但在擷取工作中，預設會以 `string` 類型表示。(注意：您可以在 `Export Data Options` 中加入 `use_avro_logical_types=False` 來停用邏輯類型，或使用 `--use_avro_logical_types=True` 旗標在擷取工作中啟用邏輯類型)。
* 在匯出資料 SQL 中，`TIME` 資料類型預設會以 `timestamp-micro` 邏輯類型表示 (會為 Avro `LONG` 類型加上註解)，但在擷取工作中，預設會以 `string` 類型表示。(注意：您可以將 `use_avro_logical_types=False` 新增至 `Export Data Options` 來停用邏輯類型，或使用 `--use_avro_logical_types=True` 旗標在擷取工作中啟用邏輯類型)。
* 在匯出資料 SQL 中，`DATETIME` 資料類型預設會以 Avro `STRING` 類型 (具有自訂命名邏輯類型 `datetime` 的字串類型) 表示，但在擷取工作中，預設會以 `string` 類型表示。(注意：您可以將 `use_avro_logical_types=False` 新增至 `Export Data Options`，停用邏輯類型，或使用 `--use_avro_logical_types=True` 旗標，在擷取工作中啟用邏輯類型)。
* Avro 匯出作業不支援 [RANGE 類型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types?hl=zh-tw#range_type)。

**注意：**字串類型的編碼遵循網際網路工程任務組 [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) 規格。

參數化 `NUMERIC(P[, S])` 和 `BIGNUMERIC(P[, S])` 資料類型會將其有效位數和小數位數類型參數，轉移至 Avro 十進位邏輯類型。

**注意事項：**

* 如果將 `DATETIME` 類型匯出至 Avro，則無法將 Avro 檔案直接載入回相同的資料表結構定義，因為轉換後的 `STRING` 與結構定義不符。如要解決這個問題，請將檔案載入暫存資料表。接著，使用 SQL 查詢將欄位轉換為 `DATETIME` 類型，並將結果儲存至新資料表。詳情請參閱「[變更資料欄的資料類型](https://docs.cloud.google.com/bigquery/docs/manually-changing-schemas?hl=zh-tw#changing_a_columns_data_type)」。
* 指定後，匯出資料選項 `use_avro_logical_types` 和擷取工作旗標 `--use_avro_logical_types` 會同時套用至所有邏輯類型。

Avro 格式無法與 GZIP 壓縮搭配使用。如要壓縮 Avro 資料，請使用 bq 指令列工具或 API，並指定 Avro 資料支援的壓縮類型：`DEFLATE` 或 `SNAPPY`。

## Parquet 匯出詳細資料

BigQuery 會將 GoogleSQL 資料類型轉換為下列 Parquet 資料類型：

| BigQuery 資料類型 | Parquet 原始類型 | Parquet 邏輯類型 |
| --- | --- | --- |
| 整數 | `INT64` | `NONE` |
| 數字 | `FIXED_LEN_BYTE_ARRAY` | `DECIMAL (precision = 38, scale = 9)` |
| Numeric(P[, S]) | `FIXED_LEN_BYTE_ARRAY` | `DECIMAL (precision = P, scale = S)` |
| BigNumeric | `FIXED_LEN_BYTE_ARRAY` | `DECIMAL (precision = 76, scale = 38)` |
| BigNumeric(P[, S]) | `FIXED_LEN_BYTE_ARRAY` | `DECIMAL (precision = P, scale = S)` |
| 浮點 | `FLOAT` | `NONE` |
| 布林值 | `BOOLEAN` | `NONE` |
| 字串 | `BYTE_ARRAY` | `STRING` `(UTF8)` |
| 位元組數 | `BYTE_ARRAY` | `NONE` |
| 日期 | `INT32` | `DATE` |
| 日期時間 | `INT64` | `TIMESTAMP (isAdjustedToUTC = false, unit = MICROS)` |
| 時間 | `INT64` | `TIME (isAdjustedToUTC = true, unit = MICROS)` |
| 時間戳記 | `INT64` | `TIMESTAMP (isAdjustedToUTC = false, unit = MICROS)` |
| 地理位置 | `BYTE_ARRAY` | `GEOGRAPHY (edges = spherical)` |

Parquet 結構定義會將巢狀資料表示為群組，並將重複記錄表示為重複群組。如要進一步瞭解如何在 BigQuery 中使用巢狀和重複資料，請參閱「[指定巢狀和重複資料欄](https://docs.cloud.google.com/bigquery/docs/nested-repeated?hl=zh-tw)」。

**注意：**您無法將 `JSON` 資料欄匯出為 Parquet 格式，包括巢狀結構在 `STRUCT` 或 `ARRAY` 資料欄中的 `JSON` 欄位。

如要將 `JSON` 資料匯出至 Parquet，請在 [`EXPORT DATA` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement)中使用 [`TO_JSON_STRING` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions?hl=zh-tw#to_json_string)，將 `JSON` 值轉換為 `STRING` 值。以下範例會轉換頂層 `JSON` 資料欄，以及巢狀結構在重複 `STRUCT` 資料欄中的 `JSON` 欄位：

```
EXPORT DATA
  OPTIONS (
    uri = 'gs://BUCKET/FOLDER/*.parquet',
    format = 'PARQUET')
AS (
  SELECT
    * REPLACE (
      TO_JSON_STRING(json_col) AS json_col,
      ARRAY(
        SELECT AS STRUCT
          rec.* REPLACE (TO_JSON_STRING(rec.nested_json_col) AS nested_json_col)
        FROM UNNEST(repeated_record_col) AS rec WITH OFFSET AS pos
        ORDER BY pos
      ) AS repeated_record_col)
  FROM mydataset.mytable
);
```

將匯出的檔案重新載入 BigQuery 後，您可以使用 [`PARSE_JSON` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions?hl=zh-tw#parse_json)，將 `STRING` 值轉換回 `JSON` 值。

**注意：**如果將 `DATETIME` 類型匯出至 Parquet，則無法將 Parquet 檔案直接載入回相同的資料表結構定義，因為轉換後的值與結構定義不符。

您可以針對 `DATETIME` 類型使用下列解決方法：

* 將檔案載入暫存資料表。接著使用 SQL 查詢將欄位轉換為 `DATETIME`，並將結果儲存至新資料表。詳情請參閱「[變更資料欄的資料類型](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas?hl=zh-tw#change_a_columns_data_type)」。
* 在載入工作中，使用 `--schema` 旗標提供資料表的結構定義。將日期時間欄定義為 `col:DATETIME`。

`GEOGRAPHY` 邏輯類型會以新增至匯出檔案的 [GeoParquet](https://geoparquet.org) 中繼資料表示。

## 將資料匯出為一或多個檔案

`destinationUris` 屬性會指出 BigQuery 應將檔案匯出至一或多個位置和檔案名稱。

BigQuery 支援在每個 URI 中使用一個萬用字元運算子 (\*)。萬用字元可以出現在檔案名稱元件中的任何位置。使用萬用字元運算子就會指示 BigQuery 根據提供的模式建立多個資料分割檔案。萬用字元運算子會以數字取代 (從 0 開始)，向左填補到到 12 位數。舉例來說，如果 URI 的檔案名稱結尾有萬用字元，系統會建立檔案，並在第一個檔案附加 `000000000000`，在第二個檔案附加 `000000000001`，以此類推。

下表說明 `destinationUris` 屬性的幾個可能選項：

| 「`destinationUris`」選項 | |
| --- | --- |
| 單一 URI | 如果要匯出的資料表資料不超過 1 GB，請使用單一 URI。這個選項是最常見的使用案例，因為匯出的資料通常少於 1 GB 的上限值。[`EXPORT DATA` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement)不支援這個選項，您必須使用單一萬用字元 URI。  **屬性定義：**  `['gs://my-bucket/file-name.json']`  **建立：**     ``` gs://my-bucket/file-name.json ``` |
| 單一萬用字元 URI | 單一萬用字元只能用於 URI 的檔案名稱元件。  如果您認為匯出的資料會超過 1 GB 的上限，請使用單一萬用字元 URI。BigQuery 會根據您提供的模式，將資料分割為多個檔案。匯出檔案的大小不一。如果查詢包含 `ORDER BY` 子句，系統會將全域排序的結果集依序分配到產生的檔案中。  **屬性定義：**  `['gs://my-bucket/file-name-*.json']`  **建立：**     ``` gs://my-bucket/file-name-000000000000.json gs://my-bucket/file-name-000000000001.json gs://my-bucket/file-name-000000000002.json ... ```   `['gs://my-bucket/*']`  **建立：**     ``` gs://my-bucket/000000000000 gs://my-bucket/000000000001 gs://my-bucket/000000000002 ... ``` |

### 限制匯出檔案大小

如果單次匯出的資料超過 1 GB，您必須使用萬用字元將資料匯出至多個檔案，檔案大小會有所不同。如需限制每個匯出檔案的大小上限，其中一個選項是隨機分區資料，然後將每個分區匯出至檔案：

1. 決定所需的分區數量，也就是資料總大小除以所選匯出檔案大小。舉例來說，如果您有 8,000 MB 的資料，且希望每個匯出檔案的大小約為 20 MB，則需要 400 個分區。
2. 建立新的資料表，並依隨機產生的新資料欄 `export_id` 進行分區和分群。以下範例說明如何從名為 `source_table` 的現有資料表建立新的 `processed_table`，該資料表需要 `n` 個分區才能達到所選檔案大小：

   ```
   CREATE TABLE my_dataset.processed_table
   PARTITION BY RANGE_BUCKET(export_id, GENERATE_ARRAY(0, n, 1))
   CLUSTER BY export_id
   AS (
     SELECT *, CAST(FLOOR(n*RAND()) AS INT64) AS export_id
     FROM my_dataset.source_table
   );
   ```
3. 針對介於 0 和 `n-1` 之間的每個整數 `i`，對下列查詢執行 `EXPORT DATA` 陳述式：

   ```
   SELECT * EXCEPT(export_id)
   FROM my_dataset.processed_table
   WHERE export_id = i;
   ```

### 擷取壓縮資料表

### Go

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Go 設定操作說明進行操作。詳情請參閱 [BigQuery Go API 參考文件](https://godoc.org/cloud.google.com/go/bigquery)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import (
	"context"
	"fmt"

	"cloud.google.com/go/bigquery"
)

// exportTableAsCompressedCSV demonstrates using an export job to
// write the contents of a table into Cloud Storage as compressed CSV.
func exportTableAsCompressedCSV(projectID, gcsURI string) error {
	// projectID := "my-project-id"
	// gcsURI := "gs://mybucket/shakespeare.csv"
	ctx := context.Background()
	client, err := bigquery.NewClient(ctx, projectID)
	if err != nil {
		return fmt.Errorf("bigquery.NewClient: %w", err)
	}
	defer client.Close()

	srcProject := "bigquery-public-data"
	srcDataset := "samples"
	srcTable := "shakespeare"

	gcsRef := bigquery.NewGCSReference(gcsURI)
	gcsRef.Compression = bigquery.Gzip

	extractor := client.DatasetInProject(srcProject, srcDataset).Table(srcTable).ExtractorTo(gcsRef)
	extractor.DisableHeader = true
	// You can choose to run the job in a specific location for more complex data locality scenarios.
	// Ex: In this example, source dataset and GCS bucket are in the US.
	extractor.Location = "US"

	job, err := extractor.Run(ctx)
	if err != nil {
		return err
	}
	status, err := job.Wait(ctx)
	if err != nil {
		return err
	}
	if err := status.Err(); err != nil {
		return err
	}
	return nil
}
```

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.ExtractJobConfiguration;
import com.google.cloud.bigquery.Job;
import com.google.cloud.bigquery.JobInfo;
import com.google.cloud.bigquery.TableId;

// Sample to extract a compressed table
public class ExtractTableCompressed {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String projectName = "MY_PROJECT_NAME";
    String datasetName = "MY_DATASET_NAME";
    String tableName = "MY_TABLE_NAME";
    String bucketName = "MY-BUCKET-NAME";
    String destinationUri = "gs://" + bucketName + "/path/to/file";
    // For more information on export formats available see:
    // https://cloud.google.com/bigquery/docs/exporting-data#export_formats_and_compression_types
    String compressed = "gzip";
    // For more information on Job see:
    // https://googleapis.dev/java/google-cloud-clients/latest/index.html?com/google/cloud/bigquery/package-summary.html
    String dataFormat = "CSV";

    extractTableCompressed(
        projectName, datasetName, tableName, destinationUri, dataFormat, compressed);
  }

  public static void extractTableCompressed(
      String projectName,
      String datasetName,
      String tableName,
      String destinationUri,
      String dataFormat,
      String compressed) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(projectName, datasetName, tableName);

      ExtractJobConfiguration extractConfig =
          ExtractJobConfiguration.newBuilder(tableId, destinationUri)
              .setCompression(compressed)
              .setFormat(dataFormat)
              .build();

      Job job = bigquery.create(JobInfo.of(extractConfig));

      // Blocks until this job completes its execution, either failing or succeeding.
      Job completedJob = job.waitFor();
      if (completedJob == null) {
        System.out.println("Job not executed since it no longer exists.");
        return;
      } else if (completedJob.getStatus().getError() != null) {
        System.out.println(
            "BigQuery was unable to extract due to an error: \n" + job.getStatus().getError());
        return;
      }
      System.out.println("Table extract compressed successful");
    } catch (BigQueryException | InterruptedException e) {
      System.out.println("Table extraction job was interrupted. \n" + e.toString());
    }
  }
}
```

### Node.js

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Node.js 設定操作說明進行操作。詳情請參閱 [BigQuery Node.js API 參考文件](https://googleapis.dev/nodejs/bigquery/latest/index.html)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
// Import the Google Cloud client libraries
const {BigQuery} = require('@google-cloud/bigquery');
const {Storage} = require('@google-cloud/storage');

const bigquery = new BigQuery();
const storage = new Storage();

async function extractTableCompressed() {
  // Exports my_dataset:my_table to gcs://my-bucket/my-file as a compressed file.

  /**
   * TODO(developer): Uncomment the following lines before running the sample.
   */
  // const datasetId = "my_dataset";
  // const tableId = "my_table";
  // const bucketName = "my-bucket";
  // const filename = "file.csv";

  // Location must match that of the source table.
  const options = {
    location: 'US',
    gzip: true,
  };

  // Export data from the table into a Google Cloud Storage file
  const [job] = await bigquery
    .dataset(datasetId)
    .table(tableId)
    .extract(storage.bucket(bucketName).file(filename), options);

  console.log(`Job ${job.id} created.`);

  // Check the job's status for errors
  const errors = job.status.errors;
  if (errors && errors.length > 0) {
    throw errors;
  }
}
```

### Python

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Python 設定操作說明進行操作。詳情請參閱 [BigQuery Python API 參考文件](https://docs.cloud.google.com/python/docs/reference/bigquery/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
# from google.cloud import bigquery
# client = bigquery.Client()
# bucket_name = 'my-bucket'

destination_uri = "gs://{}/{}".format(bucket_name, "shakespeare.csv.gz")
dataset_ref = bigquery.DatasetReference(project, dataset_id)
table_ref = dataset_ref.table("shakespeare")
job_config = bigquery.job.ExtractJobConfig()
job_config.compression = bigquery.Compression.GZIP

extract_job = client.extract_table(
    table_ref,
    destination_uri,
    # Location must match that of the source table.
    location="US",
    job_config=job_config,
)  # API request
extract_job.result()  # Waits for job to complete.
```

## 設定一次寫入匯出作業，並加上暫存前置字串

如果下游消費者需要嚴格的一次寫入不變性、單次觸發物件建立觸發條件或完成標記，請在暫存前置字元後方隔離 BigQuery Export。您可以使用 Managed Service for Apache Airflow 等工作流程服務，或使用自己的自動化調度管理指令碼，自動調度管理這個從暫存到傳出的升級模式。詳情請參閱「[Managed Airflow 總覽](https://docs.cloud.google.com/composer/docs/latest/composer-overview?hl=zh-tw)」。

### 物件產生編號和覆寫

為避免工作站速度緩慢導致匯出作業停滯，BigQuery 會使用內部落後者緩解機制，搭配推測性備份工作。如果較慢的工作站進入最終 Cloud Storage 物件完成步驟，而取消作業尚未生效，則該工作站可能會在完成後覆寫 shard。在 [`EXPORT DATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements?hl=zh-tw#export_data_statement) 陳述式中，如果 `overwrite` 選項設為 `false`，BigQuery 會在寫入 shard 前檢查目的地前置字串一次。這項初始檢查可防止覆寫先前工作的檔案，但無法防止工作內備份任務覆寫 shard 檔案。

由於 Cloud Storage 物件替換是不可分割的，且未完成的寫入作業會遭到捨棄，因此工作成功時，匯出的檔案仍會保持完整且可讀取。如果是確定性單階段匯出，延遲覆寫會寫入相等資料。不過，嵌入個別檔案中繼資料的格式 (例如 Avro 同步標記)，在位元組和核對和方面仍可能有所不同。多階段查詢或使用非確定性函式 (例如 `RAND()` 或 `GENERATE_UUID()`) 的查詢，不保證會產生等效資料。

延遲覆寫會變更 Cloud Storage 物件[產生編號](https://docs.cloud.google.com/storage/docs/metadata?hl=zh-tw#generation-number)，並可能觸發重複的 `storage.objects.create` 稽核記錄項目或 `OBJECT_FINALIZE` 通知。匯出後立即讀取匯出的物件時，請勿固定世代編號。為避免下游消費者受到延遲覆寫的影響，請使用下列各節中的「從暫存到傳出」工作流程。

### 宣傳匯出的檔案

如要安全地推送匯出的檔案，請將 shard 寫入暫存前置字串、複製到傳出前置字串、建立完成標記，並設定下游觸發條件。這些步驟中的 `staging/` 和 `outbound/` 前置字串，是 Cloud Storage bucket 中的物件前置字串範例。

1. 如要將匯出的 shard 寫入每個工作嘗試的專屬暫存前置字串，並將 `overwrite` 選項設為 `false`，請執行下列 `EXPORT DATA` 陳述式：

   ```
   EXPORT DATA
     OPTIONS (
       uri = 'gs://BUCKET/staging/RUN_ID/data_*.csv',
       format = 'CSV',
       overwrite = false)
   AS (
     SELECT *
     FROM DATASET.TABLE
   );
   ```

   更改下列內容：

   * BUCKET：Cloud Storage bucket 的名稱。
   * RUN\_ID：每次管道嘗試的專屬 ID，例如工作流程執行 ID 和重試次數。
   * DATASET：來源 BigQuery 資料集的名稱。
   * TABLE：來源 BigQuery 資料表的名稱。

   匯出至每次嘗試的暫存前置字串，可將外送前置字串與工作內備份任務隔離。如果將 `overwrite` 選項設為 `false`，內部查詢重試或意外重複使用前置字元會立即失敗，而不會混合多次嘗試的檔案。
2. 匯出工作成功後，請將物件從 `staging/RUN_ID/` 前置字串複製到相同 Cloud Storage bucket 中的 `outbound/RUN_ID/` 前置字串。您可以使用 Google Cloud CLI、Cloud Storage JSON API `objects.rewrite` 方法或 Apache Airflow `GCSToGCSOperator` 轉移運算子複製物件。例如，使用