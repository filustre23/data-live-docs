Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# AlloyDB 聯合查詢

BigQuery 的[聯合查詢](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw)功能可讓您即時查詢 AlloyDB for PostgreSQL 中儲存的資料，不必複製或移動資料。您可以使用 `EXTERNAL_QUERY` 函式，將 SQL 查詢傳送至 AlloyDB，並將結果與 BigQuery 資料表彙整。

## 事前準備

* 確認 BigQuery 管理員已建立 [AlloyDB 連線](https://docs.cloud.google.com/bigquery/docs/connect-to-alloydb?hl=zh-tw#create-alloydb-connection)，並與您[共用](https://docs.cloud.google.com/bigquery/docs/connect-to-alloydb?hl=zh-tw#share_connections)。
* 如要取得查詢 AlloyDB 執行個體所需的權限，請要求管理員授予您專案的 [BigQuery 連線使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.connectionUser) (`roles/bigquery.connectionUser`) IAM 角色。如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

  您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

## 查詢資料

如要從 GoogleSQL 查詢傳送聯合查詢至 AlloyDB，請使用 [`EXTERNAL_QUERY` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/federated_query_functions?hl=zh-tw#external_query)。

假設您在 BigQuery 儲存客戶資料表，在 AlloyDB 儲存銷售資料表，並想透過單一查詢彙整這兩個資料表。下列範例會對名為 `orders` 的 AlloyDB 資料表執行聯合查詢，並將結果與名為 `mydataset.customers` 的 BigQuery 資料表彙整。

選擇下列其中一個選項，執行聯合查詢：

### SQL

查詢範例包括 3 個部分：

1. 在 AlloyDB 資料庫中執行外部查詢 `SELECT customer_id, MIN(order_date) AS
   first_order_date FROM orders GROUP BY customer_id`，透過 `EXTERNAL_QUERY` 函式取得每位客戶的第一筆訂單日期。
2. 依 `customer_id` 將外部查詢結果資料表與 BigQuery 中的客戶資料表彙整。
3. 在最終結果集中，選取顧客個人資訊和首筆訂單日期。

```
SELECT c.customer_id, c.name, rq.first_order_date
FROM mydataset.customers AS c
LEFT OUTER JOIN EXTERNAL_QUERY(
  'us.connection_id',
  '''SELECT customer_id, MIN(order_date) AS first_order_date
  FROM orders
  GROUP BY customer_id''') AS rq ON rq.customer_id = c.customer_id
GROUP BY c.customer_id, c.name, rq.first_order_date;
```

### Python

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Python 設定操作說明進行操作。詳情請參閱 [BigQuery Python API 參考文件](https://docs.cloud.google.com/python/docs/reference/bigquery/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
from google.cloud import bigquery


def federated_query_alloydb(
    project_id: str,
    connection_id: str,
) -> None:
    """Runs a federated query from BigQuery to AlloyDB using EXTERNAL_QUERY.

    Args:
        project_id: Google Cloud project ID (for example, 'example-project').
        connection_id: Fully qualified BigQuery AlloyDB connection ID
            (for example, 'example-project.us-central1.example-alloydb-conn').
    """
    client = bigquery.Client(project=project_id)
    # EXTERNAL_QUERY executes the PostgreSQL order aggregation on the AlloyDB instance,
    # then joins the summarized results with the public theLook eCommerce users table
    # in bigquery-public-data (https://cloud.google.com/bigquery/public-data).
    external_sql = (
        "SELECT user_id, COUNT(order_id) AS completed_orders, "
        "MIN(created_at) AS first_order_date "
        "FROM public.orders WHERE status = 'Complete' GROUP BY user_id"
    )
    query = f"""
        SELECT
          u.id AS user_id,
          u.country,
          rq.completed_orders,
          rq.first_order_date
        FROM EXTERNAL_QUERY('{connection_id}', "{external_sql}") AS rq
        INNER JOIN `bigquery-public-data.thelook_ecommerce.users` AS u
          ON u.id = rq.user_id
        ORDER BY user_id ASC
        LIMIT 10;
    """

    print(f"Running AlloyDB federated query via connection: {connection_id}")
    query_job = client.query(query)
    rows = list(query_job.result())

    print(f"Resource ID: {connection_id}")
    print(f"Job ID: {query_job.job_id}")
    print(f"Rows Returned: {len(rows)}")
```

## 查看 AlloyDB 資料表結構定義

您可以使用 `EXTERNAL_QUERY` 函式查詢 `information_schema` 資料表
，以存取資料庫中繼資料。例如，您可以列出資料庫中的所有資料表，或查看資料表結構定義。詳情請參閱「[PostgreSQL information\_schema 資料表](https://www.postgresql.org/docs/9.1/information-schema.html)」。

```
-- List all tables in a database.
SELECT * FROM EXTERNAL_QUERY("region.connection_id",
"select * from information_schema.tables;");
```

```
-- List all columns in a table.
SELECT * FROM EXTERNAL_QUERY("region.connection_id",
"select * from information_schema.columns where table_name='x';");
```

## 追蹤 BigQuery 聯合查詢

對 AlloyDB 執行聯合查詢時，BigQuery 會在查詢中加入類似下列內容的註解：

```
/* Federated query from BigQuery. Project ID: PROJECT_ID, BigQuery Job ID: JOB_ID. */
```

如果您正在監控記錄檔的查詢用量，下列註解可協助您識別來自 BigQuery 的查詢。

1. 前往「Logs Explorer」頁面。

   [前往「Logs Explorer」](https://console.cloud.google.com/logs/query?hl=zh-tw)
2. 在「查詢」分頁中，輸入下列查詢：

   ```
   resource.type="alloydb.googleapis.com/Instance"
   textPayload=~"Federated query from BigQuery"
   ```
3. 點選「執行查詢」。

   如果 BigQuery 聯合查詢有可用記錄，「Query results」(查詢結果) 中會顯示類似下方的記錄清單。

   ```
   YYYY-MM-DD hh:mm:ss.millis UTC [3210064]: [4-1]
   db=DATABASE, user=USER_ACCOUNT
   STATEMENT: SELECT 1 FROM (SELECT FROM company_name_table) t;
   /* Federated query from BigQuery.
   Project ID: PROJECT_ID, BigQuery Job ID: JOB_ID
   */

   YYYY-MM-DD hh:mm:ss.millis UTC [3210532]: [2-1]
   db=DATABASE, user=USER_ACCOUNT
   STATEMENT: SELECT "company_id", "company type_id" FROM
   (SELECT FROM company_name_table) t;
   /* Federated query from BigQuery.
   Project ID: PROJECT_ID, BigQuery Job ID: JOB_ID
   */
   ```

   如要進一步瞭解 Cloud Logging，請參閱「[Cloud Logging](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface?hl=zh-tw)」。

## 疑難排解

本節說明將聯合查詢傳送至 AlloyDB 時可能遇到的錯誤，並提供疑難排解解決方案。

**問題：**無法連線至資料庫伺服器，並顯示下列錯誤：
`Invalid table-valued function EXTERNAL_QUERY Connect to PostgreSQL server failed: server closed the connection unexpectedly. This probably means the server terminated abnormally before or while processing the request.`

**解決方法：**建立 [AlloyDB 連線](https://docs.cloud.google.com/bigquery/docs/connect-to-alloydb?hl=zh-tw#create-alloydb-connection)時，請務必使用有效的憑證，並遵循所有必要條件。檢查建立 AlloyDB 連線時自動建立的服務帳戶，是否具備 AlloyDB 用戶端 (`roles/alloydb.client`) 角色。詳情請參閱「[授予服務帳戶存取權](https://docs.cloud.google.com/bigquery/docs/connect-to-alloydb?hl=zh-tw#access-alloydb)」。

## 後續步驟

* 瞭解[聯合查詢](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw)。
* 瞭解 [PostgreSQL 到 BigQuery 的資料類型對應](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/federated_query_functions?hl=zh-tw#postgresql_mapping)。
* 瞭解[不支援的資料類型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/federated_query_functions?hl=zh-tw#unsupported_data_types)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-18 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-18 (世界標準時間)。"],[],[]]