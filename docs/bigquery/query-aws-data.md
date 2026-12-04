Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 查詢 Amazon S3 BigLake 資料表

BigQuery 可讓您使用 BigQuery Omni，對儲存在 [Amazon Simple Storage Service (Amazon S3) BigLake 資料表](https://docs.cloud.google.com/bigquery/docs/omni-aws-create-external-table?hl=zh-tw)中的資料執行 GoogleSQL 查詢。查詢 Amazon S3 BigLake 資料表，即可分析 Amazon S3 中的資料，並與其他資料表彙整，不必複製或移動基礎檔案。

## 事前準備

確認您有 [Amazon S3 BigLake 資料表](https://docs.cloud.google.com/bigquery/docs/omni-aws-create-external-table?hl=zh-tw)。

### 必要的角色

如要查詢 Amazon S3 BigLake 資料表，請確認 BigQuery API 呼叫端具備下列角色：

* BigQuery 連線使用者 (`roles/bigquery.connectionUser`)
* BigQuery 資料檢視者 (`roles/bigquery.dataViewer`)
* BigQuery 使用者 (`roles/bigquery.user`)

呼叫端可以是您的帳戶或 [Amazon S3 連線服務帳戶](https://docs.cloud.google.com/bigquery/docs/omni-aws-create-connection?hl=zh-tw#creating-aws-connection)。視權限而定，您可以將這些角色授予自己，或要求管理員授予。如要進一步瞭解如何授予角色，請參閱「[查看可針對資源授予的角色](https://docs.cloud.google.com/iam/docs/viewing-grantable-roles?hl=zh-tw)」。

如要查看查詢 Amazon S3 BigLake 資料表所需的確切權限，請展開「Required permissions」(必要權限) 部分：

#### 所需權限

* `bigquery.connections.use`
* `bigquery.jobs.create`
* `bigquery.readsessions.create` (只有在[使用 BigQuery Storage Read API 讀取資料](https://docs.cloud.google.com/bigquery/docs/reference/storage?hl=zh-tw)時才需要)
* `bigquery.tables.get`
* `bigquery.tables.getData`

您或許還可透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)取得這些權限。

## 查詢 Amazon S3 BigLake 資料表

建立 Amazon S3 BigLake 資料表後，您可以[使用 GoogleSQL 語法查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw)，就像查詢標準 BigQuery 資料表一樣。

[快取的查詢結果](https://docs.cloud.google.com/bigquery/docs/cached-results?hl=zh-tw)會儲存在 BigQuery 臨時資料表中。如要查詢臨時 BigLake 資料表，請參閱「[查詢臨時 BigLake 資料表](#query-temp-biglake-table)」。如要進一步瞭解 BigQuery Omni 的限制和配額，請參閱[限制](https://docs.cloud.google.com/bigquery/docs/omni-introduction?hl=zh-tw#limitations)和[配額](https://docs.cloud.google.com/bigquery/docs/omni-introduction?hl=zh-tw#quotas_and_limits)。

在 BigQuery Omni 區域建立預留項目時，請使用 Enterprise 版本。如要瞭解如何建立預留項目並指定版本，請參閱「[建立預留項目](https://docs.cloud.google.com/bigquery/docs/reservations-tasks?hl=zh-tw#create_reservations)」。

對 BigLake Amazon S3 資料表執行查詢：

### SQL

如要查詢資料表，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   SELECT * FROM DATASET_NAME.TABLE_NAME;
   ```

   更改下列內容：

   * `DATASET_NAME`：您建立的資料集名稱
   * `TABLE_NAME`：[您建立的](#create-biglake-table)資料表名稱
   * 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.CsvOptions;
import com.google.cloud.bigquery.DatasetId;
import com.google.cloud.bigquery.ExternalTableDefinition;
import com.google.cloud.bigquery.Field;
import com.google.cloud.bigquery.QueryJobConfiguration;
import com.google.cloud.bigquery.Schema;
import com.google.cloud.bigquery.StandardSQLTypeName;
import com.google.cloud.bigquery.TableId;
import com.google.cloud.bigquery.TableInfo;
import com.google.cloud.bigquery.TableResult;

// Sample to queries an external data source aws s3 using a permanent table
public class QueryExternalTableAws {

  public static void main(String[] args) throws InterruptedException {
    // TODO(developer): Replace these variables before running the sample.
    String projectId = "MY_PROJECT_ID";
    String datasetName = "MY_DATASET_NAME";
    String externalTableName = "MY_EXTERNAL_TABLE_NAME";
    // Query to find states starting with 'W'
    String query =
        String.format(
            "SELECT * FROM s%.%s.%s WHERE name LIKE 'W%%'",
            projectId, datasetName, externalTableName);
    queryExternalTableAws(query);
  }

  public static void queryExternalTableAws(String query) throws InterruptedException {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableResult results = bigquery.query(QueryJobConfiguration.of(query));

      results
          .iterateAll()
          .forEach(row -> row.forEach(val -> System.out.printf("%s,", val.toString())));

      System.out.println("Query on aws external permanent table performed successfully.");
    } catch (BigQueryException e) {
      System.out.println("Query not performed \n" + e.toString());
    }
  }
}
```

## 查詢暫時資料表

BigQuery 會建立臨時資料表來儲存查詢結果。如要從臨時資料表擷取查詢結果，可以使用 Google Cloud 控制台或 [BigQuery API](https://docs.cloud.google.com/bigquery/docs/reliability-read?hl=zh-tw#read_with_api)。

選取下列選項之一：

### 控制台

[查詢參照外部雲端資料的 BigLake 資料表](#query-biglake-table)時，您可以在 Google Cloud 控制台查看查詢結果。

### API

如要使用 API 查詢 BigLake 資料表，請按照下列步驟操作：

1. 建立[工作物件](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw)。
2. 呼叫 [`jobs.insert` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert?hl=zh-tw)以非同步方式執行查詢，或呼叫 [`jobs.query` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query?hl=zh-tw)以同步方式執行查詢，並傳入 `Job` 物件。
3. 傳遞指定工作參考資料，使用 [`jobs.getQueryResults`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/getQueryResults?hl=zh-tw) 讀取資料列，並傳遞查詢結果的指定資料表參考資料，使用 [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list?hl=zh-tw) 方法。

## 查詢 `_FILE_NAME` 虛擬資料欄

以外部資料來源為基礎的資料表會提供名為 `_FILE_NAME` 的虛擬資料欄。這一欄包含資料列所屬檔案的完整路徑。這個資料欄僅適用於參照儲存在 **Cloud Storage**、**Google 雲端硬碟**、**Amazon S3** 和 **Azure Blob Storage** 中外部資料的資料表。

`_FILE_NAME` 資料欄名稱為保留名稱，也就是說，您無法在任何資料表中建立該名稱的資料欄。如要選取 `_FILE_NAME` 的值，您必須使用別名。以下查詢範例示範如何將別名 `fn` 指派給虛擬資料欄，藉此選取 `_FILE_NAME`。

```
  bq query \
  --project_id=PROJECT_ID \
  --use_legacy_sql=false \
  'SELECT
     name,
     _FILE_NAME AS fn
   FROM
     `DATASET.TABLE_NAME`
   WHERE
     name contains "Alex"'
```

更改下列內容：

* `PROJECT_ID` 是有效的專案 ID (如果您使用 Cloud Shell，或是在 Google Cloud CLI 中設定預設專案，則不需要這個旗標)
* `DATASET`  是儲存永久外部資料表的資料集名稱
* `TABLE_NAME` 是永久外部資料表的名稱

如果查詢在 `_FILE_NAME` 虛擬資料欄上有篩選器述詞，BigQuery 會嘗試略過讀取不符合篩選條件的檔案。使用 `_FILE_NAME` 虛擬資料欄建構查詢述詞時，適用與[使用虛擬資料欄查詢擷取時間分區資料表](https://docs.cloud.google.com/bigquery/docs/querying-partitioned-tables?hl=zh-tw#query_an_ingestion-time_partitioned_table)類似的建議。

## 後續步驟

* 瞭解如何[在 BigQuery 中使用 SQL](https://docs.cloud.google.com/bigquery/docs/introduction-sql?hl=zh-tw)。
* 瞭解 [BigQuery Omni](https://docs.cloud.google.com/bigquery/docs/omni-introduction?hl=zh-tw)。
* 瞭解 [BigQuery 配額](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-02 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-02 (世界標準時間)。"],[],[]]