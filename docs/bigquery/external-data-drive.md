Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 建立 Google 雲端硬碟外部資料表

BigQuery 可讓您針對儲存在 Google 雲端硬碟中的資料，建立永久[外部資料表](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw)。接著，您就能直接在雲端硬碟中查詢試算表和檔案，不必將資料載入 BigQuery 儲存空間，或將 BigQuery 資料表與雲端硬碟中經常更新的資料彙整。

雲端硬碟外部資料表會將資料表中繼資料和結構定義儲存在 BigQuery 儲存空間，基礎資料則保留在雲端硬碟儲存空間。BigQuery 支援個人和共用雲端硬碟檔案的外部資料表，包括 CSV、以換行符號分隔的 JSON、Avro 和 Google 試算表格式。如要進一步瞭解雲端硬碟，請參閱「[雲端硬碟訓練課程和相關說明](https://support.google.com/a/users/answer/9282958?hl=zh-tw)」。

## 限制

雲端硬碟外部資料表有下列主要限制：

* **唯讀存取權**：BigQuery 只能讀取外部資料表，您無法使用 DML 陳述式或其他方法修改外部資料表。
* **查詢效能和快取**：雲端硬碟外部資料表的查詢效能可能比查詢標準 BigQuery 資料表中的資料慢，且查詢結果不會[快取](https://docs.cloud.google.com/bigquery/docs/cached-results?hl=zh-tw)。
* **每個資料表一個檔案**：雲端硬碟外部資料表不支援 URI 萬用字元或多個來源 URI。

如需完整的限制清單，請參閱「[外部資料表限制](https://docs.cloud.google.com/bigquery/docs/external-tables?hl=zh-tw#limitations)」。

## 事前準備

建立雲端硬碟外部資料表前，請務必授予雲端硬碟檔案存取權、取得必要的 BigQuery 權限、擷取雲端硬碟 URI，並啟用雲端硬碟驗證範圍。

### 授予雲端硬碟檔案存取權

存取 BigQuery 的使用者帳戶或服務帳戶，必須至少具備連結至外部資料表的雲端硬碟檔案[`View`存取權](https://support.google.com/drive/answer/2494822?hl=zh-tw)。如果使用服務帳戶，請直接與服務帳戶電子郵件地址共用雲端硬碟檔案。

### 必要的角色

如要建立外部資料表，您必須具備 `bigquery.tables.create` BigQuery Identity and Access Management (IAM) 權限。

下列各個預先定義的 Identity and Access Management 角色都包含這項權限：

* BigQuery 資料編輯者 (`roles/bigquery.dataEditor`)
* BigQuery 資料擁有者 (`roles/bigquery.dataOwner`)
* BigQuery 管理員 (`roles/bigquery.admin`)

如果您不是上述任何角色的主體，請要求管理員授予存取權，或為您建立外部資料表。

如要進一步瞭解 BigQuery 的 Identity and Access Management 角色和權限，請參閱「[預先定義的角色與權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

### 擷取雲端硬碟 URI

如要為雲端硬碟資料來源建立外部資料表，您必須提供[雲端硬碟 URI](#drive-uri)。您可以透過下列任一格式的雲端硬碟檔案網址，擷取雲端硬碟 URI：

* `https://docs.google.com/spreadsheets/d/FILE_ID`
* `https://drive.google.com/open?id=FILE_ID`

將 `FILE_ID` 替換為雲端硬碟檔案網址中的英數字元 ID。

**注意：**雲端硬碟 URI 不支援萬用字元和多個來源 URI。

### 驗證並啟用雲端硬碟存取權

如要存取雲端硬碟中託管的資料，您需要額外的 OAuth 範圍，BigQuery 才能代您讀取雲端硬碟檔案。選取環境，向 BigQuery 驗證身分並啟用雲端硬碟存取權：

### 控制台

在Google Cloud 控制台建立[外部資料表](#create_external_tables)時，請按照網頁式驗證提示操作。按一下「Allow」(允許)，將雲端硬碟存取權授予 BigQuery 用戶端工具。

### gcloud

1. 在 Google Cloud 控制台啟用 Cloud Shell。

   [啟用 Cloud Shell](https://console.cloud.google.com/?cloudshell=true&hl=zh-tw)

   Google Cloud 控制台底部會開啟 [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works?hl=zh-tw) 工作階段，並顯示指令列提示。Cloud Shell 是已安裝 Google Cloud CLI 的殼層環境，並已設定適用於您目前專案的值。工作階段可能要幾秒鐘的時間才能初始化。
2. 確認您使用的是最新版 Google Cloud CLI：

   ```
   gcloud components update
   ```
3. 使用 Drive 存取權範圍驗證使用者帳戶，以便與 gcloud CLI 和 bq 指令列工具搭配使用：

   ```
   gcloud auth login --enable-gdrive-access
   ```

**注意：**如果您使用 Cloud Shell 存取雲端硬碟資料，則不需要更新 gcloud CLI 或執行 `gcloud auth
login`。

### API

除了 BigQuery 的範圍外，也請要求[雲端硬碟的 OAuth 範圍](https://developers.google.com/identity/protocols/googlescopes?hl=zh-tw#drive)：

1. 執行 [`gcloud auth login --enable-gdrive-access` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login?hl=zh-tw)登入。
2. 執行 [`gcloud auth print-access-token` 指令](https://docs.cloud.google.com/sdk/gcloud/reference/auth/print-access-token?hl=zh-tw)，取得 API 要求所需的 OAuth 存取權杖 (範圍為雲端硬碟)。

### Python

如要在本機開發環境中使用[應用程式預設憑證 (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials?hl=zh-tw) 進行驗證，請同時要求雲端硬碟和 Google Cloud OAuth 範圍：

1. 執行下列指令，建立具備雲端硬碟存取權的本機 ADC 憑證：

   ```
   gcloud auth application-default login \
       --client-id-file=CLIENT_ID_FILE \
       --scopes=https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/cloud-platform
   ```

   將 `CLIENT_ID_FILE` 替換為自訂 [OAuth 用戶端 ID](https://support.google.com/cloud/answer/6158849?hl=zh-tw) 檔案的路徑，這是必要步驟，因為預設的 gcloud CLI ADC 用戶端 ID 會封鎖非Google Cloud 範圍，例如雲端硬碟 (或使用 `--impersonate-service-account`)。詳情請參閱「[存取遭封鎖的範圍](https://docs.cloud.google.com/docs/authentication/troubleshoot-adc?hl=zh-tw#access-blocked-scopes)」和「[使用 gcloud CLI 提供的使用者憑證](https://docs.cloud.google.com/docs/authentication/application-default-credentials?hl=zh-tw#personal)」。
2. 如果應用程式使用服務帳戶，請確認服務帳戶憑證包含 `https://www.googleapis.com/auth/drive` 或 `https://www.googleapis.com/auth/drive.readonly` 範圍，且雲端硬碟檔案已與服務帳戶電子郵件地址共用。

### Java

如要在本機開發環境中使用[應用程式預設憑證 (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials?hl=zh-tw) 進行驗證，請同時要求雲端硬碟和 Google Cloud OAuth 範圍：

1. 執行下列指令，建立具備雲端硬碟存取權的本機 ADC 憑證：

   ```
   gcloud auth application-default login \
       --client-id-file=CLIENT_ID_FILE \
       --scopes=https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/cloud-platform
   ```

   將 `CLIENT_ID_FILE` 替換為自訂 [OAuth 用戶端 ID](https://support.google.com/cloud/answer/6158849?hl=zh-tw) 檔案的路徑，這是必要步驟，因為預設的 gcloud CLI ADC 用戶端 ID 會封鎖非Google Cloud 範圍，例如雲端硬碟 (或使用 `--impersonate-service-account`)。詳情請參閱「[存取遭封鎖的範圍](https://docs.cloud.google.com/docs/authentication/troubleshoot-adc?hl=zh-tw#access-blocked-scopes)」和「[使用 gcloud CLI 提供的使用者憑證](https://docs.cloud.google.com/docs/authentication/application-default-credentials?hl=zh-tw#personal)」。
2. 如果應用程式使用服務帳戶，請確認服務帳戶憑證包含 `https://www.googleapis.com/auth/drive` 或 `https://www.googleapis.com/auth/drive.readonly` 範圍，且雲端硬碟檔案已與服務帳戶電子郵件地址共用。

## 建立外部資料表

建立雲端硬碟外部資料表時，您可以透過下列方式定義[資料表結構定義](https://docs.cloud.google.com/bigquery/docs/schemas?hl=zh-tw)：

* **結構定義自動偵測**：適用於 CSV、以換行符號分隔的 JSON 和試算表檔案。詳情請參閱「[外部資料來源的結構定義自動偵測](https://docs.cloud.google.com/bigquery/docs/schema-detect?hl=zh-tw#schema_auto-detection_for_external_data_sources)」。
* **手動定義結構定義**：在 JSON 結構定義檔案或[資料表定義檔案](https://docs.cloud.google.com/bigquery/docs/external-table-definition?hl=zh-tw)中，提供內嵌結構定義。
* **自述式格式**：Avro 檔案會將結構定義儲存在檔案中繼資料中。BigQuery 會自動擷取結構定義，不需使用結構定義自動偵測功能。

您可以使用下列任一方法，建立連結至雲端硬碟資料來源的永久資料表：

* 使用 Google Cloud 控制台
* 使用 bq 指令列工具 `mk` 指令
* 呼叫 [`tables.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/insert?hl=zh-tw) API 方法時建立 [`ExternalDataConfiguration`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables?hl=zh-tw#externaldataconfiguration)
* 使用用戶端程式庫

如要建立外部資料表，請選取下列其中一個選項：

### 控制台

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案，點選「Datasets」(資料集)，然後選取資料集。
4. 在詳細資料窗格，點選「建立資料表」圖示 add\_box。
5. 在「Create table」(建立資料表) 頁面的「Source」(來源) 區段中：

   * 在「Create table from」(使用下列資料建立資料表) 部分，選取 [Drive] (雲端硬碟)。
   * 在「Select Drive URI」(選取雲端硬碟 URI) 欄位中，輸入[雲端硬碟 URI](#drive-uri)。雲端硬碟 URI 不支援萬用字元。
   * 在「File format」(檔案格式) 選取資料格式：
     + **CSV**
     + **JSONL (以換行符號分隔的 JSON)**
     + **Avro**
     + **Google 試算表**
6. 選用：如果選取「Google Sheet」(Google 試算表)，請在「Sheet range」(試算表範圍) 欄位中指定要查詢的工作表和儲存格範圍。您可以指定工作表名稱，也可以指定儲存格範圍的 `SHEET_NAME!TOP_LEFT_CELL_ID:BOTTOM_RIGHT_CELL_ID`，例如 `Sheet1!A1:B20`。如未指定**工作表範圍**，系統會使用檔案中的第一個工作表。
7. 在「Create table」(建立資料表) 頁面的「Destination」(目的地) 區段中：

   * 在「Dataset」(資料集) 部分選擇資料集，然後在「Table」(資料表) 欄位中，輸入您在 BigQuery 建立的資料表名稱。
   * 確認「Table type」(資料表類型) 已設為 [External table] (外部資料表)。
8. 在「Schema」(結構定義) 部分，指定[結構定義](https://docs.cloud.google.com/bigquery/docs/schemas?hl=zh-tw)：

   * 如果是 CSV、JSON 或試算表檔案，您可以勾選「Auto detect」(自動偵測) 核取方塊，啟用[結構定義自動偵測](https://docs.cloud.google.com/bigquery/docs/schema-detect?hl=zh-tw)功能。Avro 檔案不需要**自動偵測**，因為系統會自動從自述式來源資料擷取結構定義。
   * 如要手動輸入結構定義資訊，請按照下列步驟操作：
     + 啟用「Edit as text」(以文字形式編輯)，並以 JSON 陣列形式輸入資料表結構定義。注意：如要查看現有資料表的 JSON 格式結構定義，請在 bq 指令列工具中執行下列指令：`bq show --format=prettyjson DATASET.TABLE`。
     + 或按一下「新增欄位」，手動輸入各個欄位。
9. 點選「建立資料表」。
10. 如果系統顯示提示，請選取帳戶並點選「Allow」(允許)，授予 BigQuery 用戶端工具雲端硬碟存取權。

### bq

使用 [`bq mk`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#mk-table) 指令並加上 `--external_table_definition` 旗標，建立連結至雲端硬碟資料來源的永久資料表。您可以使用內嵌結構定義定義、JSON 結構定義檔案或[資料表定義檔案](https://docs.cloud.google.com/bigquery/docs/external-table-definition?hl=zh-tw)指定資料表設定。

**方法 1：內嵌結構定義**

如要使用內嵌結構定義定義建立永久外部資料表，請執行下列指令：

```
bq mk \
  --external_table_definition=SCHEMA@SOURCE_FORMAT=DRIVE_URI \
  DATASET.TABLE
```

更改下列內容：

* `SCHEMA`：結構定義，格式為 `FIELD:DATA_TYPE,FIELD:DATA_TYPE`
* `SOURCE_FORMAT`：`CSV`、`NEWLINE_DELIMITED_JSON`、`AVRO` 或 `GOOGLE_SHEETS`
* `DRIVE_URI`：您的[雲端硬碟 URI](#drive-uri)
* `DATASET`：包含資料表的資料集名稱
* `TABLE`：要建立的資料表名稱

舉例來說，下列指令會建立名為 `sales` 的永久資料表，並連結至儲存在雲端硬碟中的試算表檔案：

```
bq mk \
  --external_table_definition=Region:STRING,Quarter:STRING,Total_sales:INTEGER@GOOGLE_SHEETS=https://docs.google.com/spreadsheets/d/1234_AbCD12abCd \
  mydataset.sales
```

**方法 2：JSON 結構定義檔案**

如要使用儲存在本機電腦上的 JSON 結構定義檔案建立永久外部資料表，請執行下列指令：

```
bq mk \
  --external_table_definition=SCHEMA_FILE@SOURCE_FORMAT=DRIVE_URI \
  DATASET.TABLE
```

更改下列內容：

* `SCHEMA_FILE`：本機電腦上的 JSON 結構定義檔案路徑
* `SOURCE_FORMAT`：`CSV`、`NEWLINE_DELIMITED_JSON`、`AVRO` 或 `GOOGLE_SHEETS`
* `DRIVE_URI`：您的[雲端硬碟 URI](#drive-uri)
* `DATASET`：包含資料表的資料集名稱
* `TABLE`：要建立的資料表名稱

舉例來說，下列指令會使用 `/tmp/sales_schema.json` 結構定義檔案，建立名為 `sales_csv` 的資料表，並連結至儲存在雲端硬碟中的 CSV 檔案：

```
bq mk \
  --external_table_definition=/tmp/sales_schema.json@CSV=https://drive.google.com/open?id=1234_AbCD12abCd \
  mydataset.sales_csv
```

**方法 3：資料表定義檔**

如要啟用結構定義自動偵測功能，或設定[試算表專屬選項](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables?hl=zh-tw#GoogleSheetsOptions) (例如略過前置資料列 (`skipLeadingRows`) 或查詢特定儲存格範圍 (`range`))，請使用[資料表定義檔案](https://docs.cloud.google.com/bigquery/docs/external-table-definition?hl=zh-tw)。

如要使用資料表定義檔建立永久外部資料表，請執行下列指令：

```
bq mk \
  --external_table_definition=DEFINITION_FILE \
  DATASET.TABLE
```

更改下列內容：

* `DEFINITION_FILE`：本機電腦上的[資料表定義檔案](https://docs.cloud.google.com/bigquery/docs/external-table-definition?hl=zh-tw)路徑
* `DATASET`：包含資料表的資料集名稱
* `TABLE`：要建立的資料表名稱

舉例來說，下列指令會產生已啟用結構定義自動偵測功能 (`--autodetect`) 的資料表定義檔案，並建立名為 `mytable` 的永久資料表：

```
bq mkdef --autodetect --source_format=CSV \
  "https://drive.google.com/open?id=1234_AbCD12abCd" > /tmp/mytable_def

bq mk --external_table_definition=/tmp/mytable_def mydataset.mytable
```

### API

呼叫 [`tables.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/insert?hl=zh-tw) API 方法時，請建立 [`ExternalDataConfiguration`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables?hl=zh-tw#externaldataconfiguration)。指定 `schema` 屬性，或將 `autodetect` 屬性設為 `true`，為 CSV、JSON 或試算表資料來源啟用結構定義自動偵測功能。

### Python

執行下列範例前，請確認憑證包含 `https://www.googleapis.com/auth/drive` 範圍，如「[驗證並啟用雲端硬碟存取權](#enable-google-drive)」一文所述。

**從試算表建立外部資料表**

下列範例會建立連結至 Google 試算表檔案的永久外部資料表，並設定 `skip_leading_rows` 和 `range`：

```
from google.cloud import bigquery
import google.auth

credentials, project = google.auth.default(
    scopes=[
        "https://www.googleapis.com/auth/drive",
        "https://www.googleapis.com/auth/cloud-platform",
    ]
)

# Construct a BigQuery client object.
client = bigquery.Client(credentials=credentials, project=project)

# TODO(developer): Set table_id to the ID of the table to create.
# table_id = "your-project.your_dataset.us_states"

schema = [
    bigquery.SchemaField("name", "STRING"),
    bigquery.SchemaField("post_abbr", "STRING"),
]
table = bigquery.Table(table_id, schema=schema)

# Configure the external data source.
external_config = bigquery.ExternalConfig("GOOGLE_SHEETS")
# Use a shareable link or grant viewing access to the email address you
# used to authenticate with BigQuery (this example Sheet is public).
sheet_url = (
    "https://docs.google.com/spreadsheets"
    "/d/1i_QCL-7HcSyUZmIbP9E6lO_T5u3HnpLe7dnpHaijg_E/edit?usp=sharing"
)
external_config.source_uris = [sheet_url]
options = external_config.google_sheets_options
assert options is not None
options.skip_leading_rows = 1  # Optionally skip header row.
options.range = (
    "us-states!A20:B49"  # Optionally set range of the sheet to query from.
)
table.external_data_configuration = external_config

# Create a permanent table linked to the Sheets file.
table = client.create_table(table)  # Make an API request.
print(f"Created external table {table.project}.{table.dataset_id}.{table.table_id}")
```

**使用結構定義自動偵測功能，從 CSV 或 JSON 建立外部資料表**

下列範例會建立永久外部資料表，並連結至雲端硬碟中以換行符號分隔的 JSON 檔案，同時啟用結構定義自動偵測功能：

```
from google.cloud import bigquery
import google.auth

credentials, project = google.auth.default(
    scopes=[
        "https://www.googleapis.com/auth/drive",
        "https://www.googleapis.com/auth/cloud-platform",
    ]
)

client = bigquery.Client(credentials=credentials, project=project)

# TODO(developer): Set table_id and drive_uri before running the sample.
# table_id = "your-project.your_dataset.my_json_table"
# drive_uri = "https://drive.google.com/open?id=FILE_ID"

table = bigquery.Table(table_id)

# For CSV files, use "CSV" instead of "NEWLINE_DELIMITED_JSON".
external_config = bigquery.ExternalConfig("NEWLINE_DELIMITED_JSON")
external_config.source_uris = [drive_uri]
external_config.autodetect = True
table.external_data_configuration = external_config

table = client.create_table(table)  # Make an API request.
print(f"Created external table {table.project}.{table.dataset_id}.{table.table_id}")
```

### Java

執行下列範例前，請確認憑證包含 `https://www.googleapis.com/auth/drive` 範圍，如「[驗證並啟用雲端硬碟存取權](#enable-google-drive)」一文所述。

```
import com.google.auth.oauth2.GoogleCredentials;
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.ExternalTableDefinition;
import com.google.cloud.bigquery.Field;
import com.google.cloud.bigquery.GoogleSheetsOptions;
import com.google.cloud.bigquery.Schema;
import com.google.cloud.bigquery.StandardSQLTypeName;
import com.google.cloud.bigquery.TableId;
import com.google.cloud.bigquery.TableInfo;
import java.io.IOException;

// Sample to create a permanent external table over a Google Sheets file
public class CreateExternalSheetsTable {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String tableName = "MY_TABLE_NAME";
    String sourceUri =
        "https://docs.google.com/spreadsheets/d/1i_QCL-7HcSyUZmIbP9E6lO_T5u3HnpLe7dnpHaijg_E/edit?usp=sharing";
    Schema schema =
        Schema.of(
            Field.of("name", StandardSQLTypeName.STRING),
            Field.of("post_abbr", StandardSQLTypeName.STRING));
    createExternalSheetsTable(datasetName, tableName, sourceUri, schema);
  }

  public static void createExternalSheetsTable(
      String datasetName, String tableName, String sourceUri, Schema schema) {
    try {
      GoogleCredentials credentials =
          GoogleCredentials.getApplicationDefault()
              .createScoped(
                  "https://www.googleapis.com/auth/drive",
                  "https://www.googleapis.com/auth/cloud-platform");

      BigQuery bigquery =
          BigQueryOptions.newBuilder().setCredentials(credentials).build().getService();

      GoogleSheetsOptions sheetsOptions =
          GoogleSheetsOptions.newBuilder()
              .setSkipLeadingRows(1) // Optionally skip header row.
              .setRange("us-states!A20:B49") // Optionally set range of the sheet to query from.
              .build();

      TableId tableId = TableId.of(datasetName, tableName);
      ExternalTableDefinition externalTable =
          ExternalTableDefinition.newBuilder(sourceUri, sheetsOptions)
              .setSchema(schema)
              .build();

      bigquery.create(TableInfo.of(tableId, externalTable));
      System.out.println("External permanent table created successfully.");
    } catch (BigQueryException | IOException e) {
      System.out.println("External table was not created. \n" + e.toString());
    }
  }
}
```

## 查詢外部資料表

建立永久雲端硬碟外部資料表後，您可以對資料表[執行 GoogleSQL 查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw)，就像對標準 BigQuery 資料表執行查詢一樣：

```
SELECT * FROM DATASET.TABLE LIMIT 10;
```

查詢完成後，您可以將結果下載為 CSV 或 JSON 檔案、將結果儲存為資料表，或將結果儲存至試算表。詳情請參閱「[寫入查詢結果](https://docs.cloud.google.com/bigquery/docs/writing-results?hl=zh-tw)」。

如要進一步瞭解如何查詢永久和臨時雲端硬碟外部資料表，請參閱「[查詢雲端硬碟資料](https://docs.cloud.google.com/bigquery/docs/query-drive-data?hl=zh-tw)」。

## `_FILE_NAME` 虛擬資料欄

以外部資料來源為基礎的資料表可提供名為 `_FILE_NAME` 的虛擬資料欄。這個資料欄含有該列所屬檔案的完整路徑。此資料欄僅適用於參照儲存在 **Cloud Storage** 和 **Google 雲端硬碟**中的外部資料的資料表。

`_FILE_NAME` 資料欄名稱為保留名稱，也就是說，您無法在任何資料表中建立該名稱的資料欄。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]