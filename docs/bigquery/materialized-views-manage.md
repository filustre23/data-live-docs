Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 管理 materialized view

本文說明如何在 BigQuery 中管理 materialized view。

BigQuery 對 materialized view 的管理作業包括：

* [修改 materialized view](#alter)
* [列出 materialized view](#list)
* [取得 materialized view 的相關資訊](#get-info)
* [刪除 materialized view](#delete)
* [重新整理 materialized view](#refresh)

如要進一步瞭解 materialized view，請參閱下列資源：

* [materialized view 簡介](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw)
* [建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)
* [使用 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw)
* [監控 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor?hl=zh-tw)
* [疑難排解 materialized view 問題](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)

## 事前準備

授予 Identity and Access Management (IAM) 角色，讓使用者具備執行本文件中各項工作所需的權限：

* **變更 materialized view**：`bigquery.tables.get` 和 `bigquery.tables.update`
* **列出 materialized view**：`bigquery.tables.list`
* **取得 materialized view 中繼資料**：`bigquery.tables.get`、`bigquery.tables.list`、`bigquery.routines.get` 和 `bigquery.routines.list`
* **刪除 materialized view**：`bigquery.tables.delete`
* **手動重新整理 materialized view**：`bigquery.tables.getData`、`bigquery.tables.update` 和 `bigquery.tables.updateData`

包含這些權限的預先定義 IAM 角色，會列在每項工作的「必要權限」部分。

## 修改 materialized view

您可以使用 Google Cloud 控制台或 bq 指令列工具，透過資料定義語言 (DDL) 搭配 `ALTER MATERIALIZED
VIEW` 和 `SET OPTIONS` 來修改 materialized view。如需 materialized view 選項清單，請參閱 [`materialized_view_set_options_list`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#materialized_view_set_options_list)。

以下陳述式範例將 `enable_refresh` 設為 `true`。視需要調整。

### 所需權限

如要修改 materialized view，您需要 `bigquery.tables.get` 和 `bigquery.tables.update` IAM 權限。

下列各項預先定義的 IAM 角色，都包含修改 materialized view 所需的權限：

* `bigquery.dataEditor`
* `bigquery.dataOwner`
* `bigquery.admin`

如要進一步瞭解 BigQuery IAM，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

### SQL

如要修改 materialized view，請使用 [`ALTER MATERIALIZED VIEW SET OPTIONS` DDL 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#alter_materialized_view_set_options_statement)：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
   SET OPTIONS (enable_refresh = true);
   ```

   替換下列內容：

   * `PROJECT_ID`：materialized view
     所在專案的 ID
   * `DATASET_ID`：包含 materialized view 的資料集名稱
   * `MATERIALIZED_VIEW_NAME`：要變更的 materialized view 名稱
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

執行 `bq update` 指令：

```
bq update \
--enable_refresh=true \
--refresh_interval_ms=REFRESH_INTERVAL_MS \
PROJECT_ID:DATASET_ID.MATERIALIZED_VIEW_NAME
```

更改下列內容：

* `REFRESH_INTERVAL_MS`：重新整理間隔 (以毫秒為單位)，例如 `3600000` (60 分鐘)。
* `PROJECT_ID`：materialized view 所在專案的 ID。
* `DATASET_ID`：包含 materialized view 的資料集名稱。
* `MATERIALIZED_VIEW_NAME`：要變更的 materialized view 名稱。

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.MaterializedViewDefinition;
import com.google.cloud.bigquery.Table;
import com.google.cloud.bigquery.TableId;

// Sample to update materialized view
public class UpdateMaterializedView {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String materializedViewName = "MY_MATERIALIZED_VIEW_NAME";
    updateMaterializedView(datasetName, materializedViewName);
  }

  public static void updateMaterializedView(String datasetName, String materializedViewName) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(datasetName, materializedViewName);

      // Get existing materialized view
      Table table = bigquery.getTable(tableId);
      MaterializedViewDefinition materializedViewDefinition = table.getDefinition();
      // Update materialized view
      materializedViewDefinition
          .toBuilder()
          .setEnableRefresh(true)
          .setRefreshIntervalMs(1000L)
          .build();
      table.toBuilder().setDefinition(materializedViewDefinition).build().update();
      System.out.println("Materialized view updated successfully");
    } catch (BigQueryException e) {
      System.out.println("Materialized view was not updated. \n" + e.toString());
    }
  }
}
```

### 套用 `max_staleness` 選項

您可以使用 `ALTER MATERIALIZED VIEW` 陳述式，將 `max_staleness` 選項套用至現有的 materialized view。例如：

```
ALTER MATERIALIZED VIEW `PROJECT_ID.DATASET.MATERIALIZED_VIEW_NAME`
SET OPTIONS (enable_refresh = true, refresh_interval_minutes = 120,
  max_staleness = INTERVAL "8:0:0" HOUR TO SECOND);
```

## 列出 materialized view

您可以透過 Google Cloud 控制台、bq 指令列工具或 BigQuery API 列出 materialized view。

### 所需權限

如要列出資料集中的 materialized view，您必須具備 `bigquery.tables.list` IAM 權限。

下列各項預先定義的 IAM 角色，都包含列出資料集中 materialized view 所需的權限：

* `roles/bigquery.user`
* `roles/bigquery.metadataViewer`
* `roles/bigquery.dataViewer`
* `roles/bigquery.dataOwner`
* `roles/bigquery.dataEditor`
* `roles/bigquery.admin`

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

列出 materialized view 的程序與列出資料表的程序相同。如要列出資料集中的 materialized view，請按照下列步驟操作：

### 控制台

1. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
2. 在「Explorer」窗格中展開專案，依序點選「Datasets」(資料集) 和資料集。
3. 依序點選**「總覽」>「表格」**。捲動清單，查看資料集中的資料表。資料表、檢視表和 materialized view 是以「Type」(類型) 欄中的不同值來識別。
   materialized view 副本的值與 materialized view 相同。

### bq

請發出 `bq ls` 指令。使用 `--format` 旗標控制輸出內容。如要列出預設專案以外的 materialized view，請按照下列格式將專案 ID 新增至資料集：`PROJECT_ID:DATASET_ID`。

```
bq ls --format=pretty PROJECT_ID:DATASET_ID
```

更改下列內容：

* `PROJECT_ID`：您的專案 ID。如果省略 `PROJECT_ID` 和冒號，指令會使用預設專案。
* `DATASET_ID`：資料集名稱。

執行指令時，`Type` 欄位會顯示資料表類型。例如：

```
+-------------------------+--------------------+----------------------+-------------------+
|         tableId         | Type               |        Labels        | Time Partitioning |
+-------------------------+--------------------+----------------------+-------------------+
| mytable                 | TABLE              | department:shipping  |                   |
| mymatview               | MATERIALIZED_VIEW  |                      |                   |
+-------------------------+--------------------+----------------------+-------------------+
```

### API

如要使用 API 列出 materialized view，請呼叫 [`tables.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/list?hl=zh-tw) 方法。

### Go

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Go 設定操作說明進行操作。詳情請參閱 [BigQuery Go API 參考文件](https://godoc.org/cloud.google.com/go/bigquery)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import (
	"context"
	"fmt"
	"io"

	"cloud.google.com/go/bigquery"
	"google.golang.org/api/iterator"
)

// listTables demonstrates iterating through the collection of tables in a given dataset.
func listTables(w io.Writer, projectID, datasetID string) error {
	// projectID := "my-project-id"
	// datasetID := "mydataset"
	// tableID := "mytable"
	ctx := context.Background()
	client, err := bigquery.NewClient(ctx, projectID)
	if err != nil {
		return fmt.Errorf("bigquery.NewClient: %v", err)
	}
	defer client.Close()

	ts := client.Dataset(datasetID).Tables(ctx)
	for {
		t, err := ts.Next()
		if err == iterator.Done {
			break
		}
		if err != nil {
			return err
		}
		fmt.Fprintf(w, "Table: %q\n", t.TableID)
	}
	return nil
}
```

### Python

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Python 設定操作說明進行操作。詳情請參閱 [BigQuery Python API 參考文件](https://docs.cloud.google.com/python/docs/reference/bigquery/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
from google.cloud import bigquery

# Construct a BigQuery client object.
client = bigquery.Client()

# TODO(developer): Set dataset_id to the ID of the dataset that contains
#                  the tables you are listing.
# dataset_id = 'your-project.your_dataset'

tables = client.list_tables(dataset_id)  # Make an API request.

print("Tables contained in '{}':".format(dataset_id))
for table in tables:
    print("{}.{}.{}".format(table.project, table.dataset_id, table.table_id))
```

## 取得 materialized view 的相關資訊

您可以使用 SQL、bq 指令列工具或 BigQuery API，取得 materialized view 的相關資訊。

### 所需權限

如要查詢 materialized view 的相關資訊，您必須具備下列 IAM 權限：

* `bigquery.tables.get`
* `bigquery.tables.list`
* `bigquery.routines.get`
* `bigquery.routines.list`

下列每個預先定義的 IAM 角色都包含上述權限：

* `roles/bigquery.metadataViewer`
* `roles/bigquery.dataViewer`
* `roles/bigquery.admin`

如要進一步瞭解 BigQuery 權限，請參閱「[使用 IAM 控管存取權](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

如要取得 materialized view 的資訊，包括任何依附的 [materialized view 副本](https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer?hl=zh-tw#materialized_view_replicas)：

### SQL

如要取得 materialized view 的相關資訊，請查詢 [`INFORMATION_SCHEMA.TABLES` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-tables?hl=zh-tw)：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   SELECT * FROM PROJECT_ID.DATASET_ID.INFORMATION_SCHEMA.TABLES
   WHERE table_type = 'MATERIALIZED VIEW';
   ```

   替換下列內容：

   * `PROJECT_ID`：materialized view
     所在專案的 ID
   * `DATASET_ID`：包含 materialized view 的資料集名稱
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

使用 [`bq show`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_show) 指令：

```
bq show \
    --project=PROJECT_ID \
    --format=prettyjson \
    DATASET_ID.MATERIALIZED_VIEW_NAME
```

更改下列內容：

* `PROJECT_ID`：專案 ID。只有在取得預設專案以外的 materialized view 資訊時，才需要加入這個旗標。
* `DATASET_ID`：包含 materialized view 的資料集名稱。
* `MATERIALIZED_VIEW_NAME`：要查詢資訊的 materialized view 名稱。

### API

如要使用 API 取得 materialized view 資訊，請呼叫 [`tables.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get?hl=zh-tw) 方法。

## 刪除 materialized view

您可以透過 Google Cloud 控制台、bq 指令列工具或 API 刪除 materialized view。

**注意：**刪除 materialized view 後即無法復原。

刪除 materialized view 時，也會一併刪除與該檢視表相關聯的所有權限。重新建立已刪除的 materialized view 時，您也必須手動[重新設定先前與其相關聯的所有存取權限](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)。

### 所需權限

如要刪除 materialized view，您必須具備 `bigquery.tables.delete` IAM 權限。

下列各項預先定義的 IAM 角色，都包含刪除 materialized view 所需的權限：

* `bigquery.dataEditor`
* `bigquery.dataOwner`
* `bigquery.admin`

如要進一步瞭解 BigQuery IAM，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

### SQL

如要刪除 materialized view，請使用 [`DROP MATERIALIZED VIEW` DDL 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#drop_materialized_view_statement)：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   DROP MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME;
   ```

   替換下列內容：

   * `PROJECT_ID`：materialized view
     所在專案的 ID
   * `DATASET_ID`：包含 materialized view 的資料集名稱
   * `MATERIALIZED_VIEW_NAME`：要刪除的 materialized view 名稱
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

使用 [`bq rm` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_rm)刪除 materialized view：

```
bq rm -t -f PROJECT_ID:DATASET_ID.MATERIALIZED_VIEW_NAME
```

更改下列內容：

* `PROJECT_ID`：materialized view 所在專案的 ID。
* `DATASET_ID`：包含 materialized view 的資料集名稱。
* `MATERIALIZED_VIEW_NAME`：要刪除的 materialized view 名稱。

### API

呼叫 [`tables.delete`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete?hl=zh-tw) 方法，並指定 `projectId`、`datasetId` 和 `tableId` [參數](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete?hl=zh-tw#path-parameters)的值：

* 將 `projectId` 參數指派給專案 ID。
* 將 `datasetId` 參數指派給資料集 ID。
* 將 `tableId` 參數指派給要刪除的 materialized view 資料表 ID。

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.TableId;

// Sample to delete materialized view
public class DeleteMaterializedView {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String materializedViewName = "MY_MATERIALIZED_VIEW_NAME";
    deleteMaterializedView(datasetName, materializedViewName);
  }

  public static void deleteMaterializedView(String datasetName, String materializedViewName) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(datasetName, materializedViewName);

      boolean success = bigquery.delete(tableId);
      if (success) {
        System.out.println("Materialized view deleted successfully");
      } else {
        System.out.println("Materialized view was not found");
      }
    } catch (BigQueryException e) {
      System.out.println("Materialized view was not found. \n" + e.toString());
    }
  }
}
```

**注意：**如果未先刪除 materialized view，就刪除其基礎資料表，則任何重新整理或查詢 materialized view 的作業都會失敗。如果您決定重新建立基礎資料表，則也必須重新建立 materialized view。

## 重新整理 materialized view

重新整理 materialized view 會更新檢視表的快取資料，反映基礎資料表的目前狀態。

查詢 materialized view 時，BigQuery 會傳回快取的 materialized view 資料，以及從基礎資料表擷取的資料。BigQuery 會盡可能只讀取上次重新整理檢視表後發生的變更。雖然重新整理 materialized view 時，可能不會納入最近串流的資料，但無論是否使用 materialized view，查詢一律會讀取串流資料。

直接從基礎資料表傳回查詢結果，會比從快取的 materialized view 資料傳回結果產生更高的運算費用。定期重新整理 materialized view 快取資料，可減少直接從基礎資料表傳回的資料量，進而降低運算成本。

本節說明如何執行下列操作：

* [設定自動重新整理](#automatic-refresh)
* [手動重新整理 materialized view](#manual-refresh)

**注意：**如果未先刪除 materialized view 就刪除基礎資料表，materialized view 的重新整理作業會失敗。如要重新建立基礎資料表，您也必須重新建立 materialized view。

### 自動重新整理

您隨時可以啟用或停用自動重新整理功能。自動重新整理工作是由 `bigquery-adminbot@system.gserviceaccount.com` 服務帳戶執行，並會顯示在 materialized view 專案的工作記錄中。

根據預設，基礎資料表發生變更 (例如插入或刪除資料列) 後，系統會在 5 到 30 分鐘內，自動從基礎資料表重新整理 materialized view 中的快取資料。

您可以設定[重新整理頻率上限](#frequency_cap)，管理快取資料自動重新整理的頻率，進而管理 materialized view 的費用和查詢效能。

#### 啟用及停用自動重新整理功能

如要在建立 materialized view 時關閉自動重新整理功能，請將 `enable_refresh` 設為 `false`。

```
CREATE MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
PARTITION BY RANGE_BUCKET(column_name, buckets)
OPTIONS (enable_refresh = false)
AS SELECT ...
```

如果是現有的 materialized view，您可以使用 `ALTER MATERIALIZED VIEW` 修改 `enable_refresh` 值。

```
ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
SET OPTIONS (enable_refresh = true);
```

**注意：**啟用自動重新整理功能後，系統會立即自動重新整理 materialized view。

#### 設定展示頻率上限

您可以設定自動重新整理的展示頻率上限。根據預設，materialized view 的重新整理頻率不超過每 30 分鐘一次。

您隨時可以變更重新整理展示頻率上限。

如要在建立 materialized view 時設定展示頻率上限，請在 DDL 中將 `refresh_interval_minutes` (或在 API 和 bq 指令列工具中將 `refresh_interval_ms`) 設為所需的值。

```
CREATE MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
OPTIONS (enable_refresh = true, refresh_interval_minutes = 60)
AS SELECT ...
```

同樣地，您也可以在修改 materialized view 時設定展示頻率上限。這個範例假設您已啟用自動重新整理，且只想變更展示頻率上限：

```
ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
SET OPTIONS (refresh_interval_minutes = 60);
```

展示頻率上限至少為 1 分鐘。重新整理頻率上限為 7 天。

您隨時可以手動重新整理 materialized view，且不受展示頻率上限限制。

#### 背景排程和運算單元數量

自動重新整理功能會使用可用的背景容量，以非同步方式執行。BigQuery 會在基礎資料表變更後的 5 分鐘內嘗試啟動重新整理作業 (如果上次重新整理作業是在 30 分鐘前完成)，但不保證重新整理作業會在該時間啟動，也不保證何時完成。

**注意：**查詢 materialized view 會反映基礎資料表的最新狀態，但如果 view 最近未重新整理，查詢費用或延遲時間可能會高於預期。

自動重新整理的處理方式與[批次](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#batch)優先順序的查詢類似。如果 materialized view 的專案當時沒有可用運算資源，重新整理作業就會延遲。如果專案包含許多需要耗費大量資源重新整理的檢視表，每個檢視表可能會比基礎資料表明顯落後。如要在 Enterprise 或 Enterprise Plus 中隔離背景重新整理工作負載，可以將專案指派給 `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` 預留項目指派作業。否則，重新整理作業會改用 `QUERY` 預留項目指派作業或隨選運算資源。標準預留項目不支援自動或手動重新整理 materialized view。詳情請參閱「[BigQuery 版本支援和背景重新整理容量](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw#editions_support)」。

### 手動重新整理

您隨時可以手動重新整理 materialized view。

#### 所需權限

如要手動重新整理 materialized view，您必須具備 `bigquery.tables.getData`、`bigquery.tables.update` 和 `bigquery.tables.updateData` IAM 權限。

下列各項預先定義的 IAM 角色，都包含手動重新整理 materialized view 所需的權限：

* `bigquery.dataEditor`
* `bigquery.dataOwner`
* `bigquery.admin`

如要進一步瞭解 BigQuery IAM，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

如要更新 materialized view 中的資料，請呼叫 [`BQ.REFRESH_MATERIALIZED_VIEW`](https://docs.cloud.google.com/bigquery/docs/reference/system-procedures?hl=zh-tw#bqrefresh_materialized_view) 系統程序。呼叫這個程序時，BigQuery 會找出基礎資料表中的變更，並將這些變更套用至 materialized view。要執行的查詢 `BQ.REFRESH_MATERIALIZED_VIEW` 會在重新整理完成時結束。

```
CALL BQ.REFRESH_MATERIALIZED_VIEW('PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME');
```

**注意：**請勿一次執行多項重新整理作業。如果同時對同一個 materialized view 執行多項重新整理作業，則只有第一項完成的重新整理作業會成功。

## 監控 materialized view

您可以查詢 `INFORMATION_SCHEMA` 檢視表、Cloud Logging 和 BigQuery API，監控 materialized view 重新整理工作、設定失敗快訊，以及稽核智慧微調查詢重寫。詳情請參閱「[監控 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor?hl=zh-tw)」。

## 後續步驟

* [materialized view 簡介](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw)
* [建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw)
* [使用 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-use?hl=zh-tw)
* [監控 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor?hl=zh-tw)
* [疑難排解 materialized view 問題](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot?hl=zh-tw)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]