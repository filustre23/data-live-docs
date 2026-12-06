Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見

# 使用匯入的分類模型分析圖片 透過集合功能整理內容 您可以依據偏好儲存及分類內容。

您可以直接在資料倉儲中分類大型 Cloud Storage 圖片集合，為數據分析和下游工作流程提供支援。只要建立[物件資料表](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw)，並將預先訓練的 [TensorFlow 模型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow?hl=zh-tw)匯入 BigQuery ML，即可執行 SQL 批次推論，不必建構專屬機器學習基礎架構或匯出資料。

在本教學課程中，您將根據公開圖片資料建立物件資料表、匯入預先訓練的 [ResNet 50 模型](https://tfhub.dev/tensorflow/resnet_50/classification/1)，並使用 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)分類圖片。ResNet 50 模型會分析圖片，並輸出圖片屬於 1001 個可能[類別標籤](https://storage.googleapis.com/download.tensorflow.org/data/ImageNetLabels.txt) (也稱為 *logits*) 的機率陣列。類別包括常見的物體和生物，例如 `envelope`、`radio`、`jellyfish` 和 `daisy`。

## 目標

* 建立資料集和 Cloud 資源連結。
* 為圖片檔建立物件資料表。
* 建立 Cloud Storage bucket 並上傳模型檔案。
* 將 TensorFlow 模型載入 BigQuery ML。
* 檢查匯入模型的結構定義。
* 使用 `ML.PREDICT` 函式對物件資料表執行推論。

## 費用

在本文件中，您會使用下列 Google Cloud計費元件：

* **BigQuery**: You incur costs for the object table and
  reservation you create in BigQuery.
* **BigQuery ML**: You incur costs for the model you create
  and the inference you perform in BigQuery ML.
* **Cloud Storage**: You incur costs for the objects you store
  in Cloud Storage.

您可以使用 [Pricing Calculator](https://docs.cloud.google.com/products/calculator?hl=zh-tw)，根據預測用量估算費用。

初次使用 Google Cloud 的使用者可能符合[免費試用期](https://docs.cloud.google.com/free?hl=zh-tw)資格。

詳情請參閱 [BigQuery 儲存空間定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#storage)、[BigQuery ML 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#bqml)和 [Cloud Storage 定價](https://cloud.google.com/storage/pricing?hl=zh-tw)。

## 事前準備

### 控制台

- 登入 Google Cloud 帳戶。如果您未曾使用過 Google Cloud，歡迎[建立帳戶](https://console.cloud.google.com/freetrial?hl=zh-tw)，親自體驗實際使用我們產品的成效。新客戶還能獲得價值 $300 美元的免費抵免額，用於執行、測試及部署工作負載。
- In the Google Cloud console, on the project selector page,
  select or create a Google Cloud project.

  **Roles required to select or create a project**

  * **Select a project**: Selecting a project doesn't require a specific
    IAM role—you can select any project that you've been
    granted a role on.
  * **Create a project**: To create a project, you need the Project Creator role
    (`roles/resourcemanager.projectCreator`), which contains the
    `resourcemanager.projects.create` permission. [Learn how to grant
    roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).
  **Note**: If you don't plan to keep the
  resources that you create in this procedure, create a project instead of
  selecting an existing project. After you finish these steps, you can
  delete the project, removing all resources associated with the project.

  [Go to project selector](https://console.cloud.google.com/projectselector2/home/dashboard?hl=zh-tw)
- Verify that
  [billing is enabled](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled?hl=zh-tw#confirm_billing_is_enabled_on_a_project) for your Google Cloud project.
- Enable the BigQuery, BigQuery Connection API, and Cloud Storage APIs, if any are not already enabled.

  **Roles required to enable APIs**

  To enable APIs, you need the `serviceusage.services.enable` permission. If you
  created the project, then you likely already have this permission through the
  Owner role (`roles/owner`). Otherwise, you can get this permission through the
  Service Usage Admin role (`roles/serviceusage.serviceUsageAdmin`).
  [Learn how to grant roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).

  [Enable the APIs](https://console.cloud.google.com/apis/enableflow?apiid=bigquery.googleapis.com%2Cbigqueryconnection.googleapis.com%2Cstorage.googleapis.com&hl=zh-tw)

- In the Google Cloud console, on the project selector page,
  select or create a Google Cloud project.

  **Roles required to select or create a project**

  * **Select a project**: Selecting a project doesn't require a specific
    IAM role—you can select any project that you've been
    granted a role on.
  * **Create a project**: To create a project, you need the Project Creator role
    (`roles/resourcemanager.projectCreator`), which contains the
    `resourcemanager.projects.create` permission. [Learn how to grant
    roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).
  **Note**: If you don't plan to keep the
  resources that you create in this procedure, create a project instead of
  selecting an existing project. After you finish these steps, you can
  delete the project, removing all resources associated with the project.

  [Go to project selector](https://console.cloud.google.com/projectselector2/home/dashboard?hl=zh-tw)
- Verify that
  [billing is enabled](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled?hl=zh-tw#confirm_billing_is_enabled_on_a_project) for your Google Cloud project.
- Enable the BigQuery, BigQuery Connection API, and Cloud Storage APIs, if any are not already enabled.

  **Roles required to enable APIs**

  To enable APIs, you need the `serviceusage.services.enable` permission. If you
  created the project, then you likely already have this permission through the
  Owner role (`roles/owner`). Otherwise, you can get this permission through the
  Service Usage Admin role (`roles/serviceusage.serviceUsageAdmin`).
  [Learn how to grant roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).

  [Enable the APIs](https://console.cloud.google.com/apis/enableflow?apiid=bigquery.googleapis.com%2Cbigqueryconnection.googleapis.com%2Cstorage.googleapis.com&hl=zh-tw)

### gcloud

- 登入 Google Cloud 帳戶。如果您未曾使用過 Google Cloud，歡迎[建立帳戶](https://console.cloud.google.com/freetrial?hl=zh-tw)，親自體驗實際使用我們產品的成效。新客戶還能獲得價值 $300 美元的免費抵免額，用於執行、測試及部署工作負載。
- [安裝](https://docs.cloud.google.com/sdk/docs/install?hl=zh-tw) Google Cloud CLI。
- 若您採用的是外部識別資訊提供者 (IdP)，請先[使用聯合身分登入 gcloud CLI](https://docs.cloud.google.com/iam/docs/workforce-log-in-gcloud?hl=zh-tw)。
- 執行下列指令，[初始化](https://docs.cloud.google.com/sdk/docs/initializing?hl=zh-tw) gcloud CLI：

  ```
  gcloud init
  ```
- [建立或選取 Google Cloud 專案](https://cloud.google.com/resource-manager/docs/creating-managing-projects?hl=zh-tw)。

  **選取或建立專案所需的角色**

  * **選取專案**：選取專案時，不需具備特定 IAM 角色，只要您獲派任何專案角色，即可選取該專案。
  * **建立專案**：如要建立專案，您必須具備專案建立者角色 (`roles/resourcemanager.projectCreator`)，其中包含 `resourcemanager.projects.create` 權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。
  **注意**：如果您不打算保留在這項程序中建立的資源，請建立新專案，不要選取現有專案。如果採用這種做法，當您完成這些步驟後，就可以直接刪除該專案，並移除相關聯的所有資源。
  * 建立 Google Cloud 專案：

    ```
    gcloud projects create PROJECT_ID
    ```

    將 `PROJECT_ID` 替換為您要建立的 Google Cloud 專案名稱。
  * 選取您建立的 Google Cloud 專案：

    ```
    gcloud config set project PROJECT_ID
    ```

    將 `PROJECT_ID` 替換為 Google Cloud 專案名稱。
- 確認 Google Cloud 專案[已啟用計費功能](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled?hl=zh-tw#confirm_billing_is_enabled_on_a_project)。
- 啟用 BigQuery、BigQuery Connection API 和 Cloud Storage API (如有尚未啟用的 API)：

  **啟用 API 所需的角色**

  如要啟用 API，您必須具備 `serviceusage.services.enable` 權限。如果您建立了專案，可能已透過擁有者角色 (`roles/owner`) 取得這項權限。否則，您可以透過 Service Usage 管理員角色 (`roles/serviceusage.serviceUsageAdmin`) 取得這項權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。

  ```
  gcloud services enable bigquery.googleapis.com bigqueryconnection.googleapis.com storage.googleapis.com
  ```

- [安裝](https://docs.cloud.google.com/sdk/docs/install?hl=zh-tw) Google Cloud CLI。
- 若您採用的是外部識別資訊提供者 (IdP)，請先[使用聯合身分登入 gcloud CLI](https://docs.cloud.google.com/iam/docs/workforce-log-in-gcloud?hl=zh-tw)。
- 執行下列指令，[初始化](https://docs.cloud.google.com/sdk/docs/initializing?hl=zh-tw) gcloud CLI：

  ```
  gcloud init
  ```
- [建立或選取 Google Cloud 專案](https://cloud.google.com/resource-manager/docs/creating-managing-projects?hl=zh-tw)。

  **選取或建立專案所需的角色**

  * **選取專案**：選取專案時，不需具備特定 IAM 角色，只要您獲派任何專案角色，即可選取該專案。
  * **建立專案**：如要建立專案，您必須具備專案建立者角色 (`roles/resourcemanager.projectCreator`)，其中包含 `resourcemanager.projects.create` 權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。
  **注意**：如果您不打算保留在這項程序中建立的資源，請建立新專案，不要選取現有專案。如果採用這種做法，當您完成這些步驟後，就可以直接刪除該專案，並移除相關聯的所有資源。
  * 建立 Google Cloud 專案：

    ```
    gcloud projects create PROJECT_ID
    ```

    將 `PROJECT_ID` 替換為您要建立的 Google Cloud 專案名稱。
  * 選取您建立的 Google Cloud 專案：

    ```
    gcloud config set project PROJECT_ID
    ```

    將 `PROJECT_ID` 替換為 Google Cloud 專案名稱。
- 確認 Google Cloud 專案[已啟用計費功能](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled?hl=zh-tw#confirm_billing_is_enabled_on_a_project)。
- 啟用 BigQuery、BigQuery Connection API 和 Cloud Storage API (如有尚未啟用的 API)：

  **啟用 API 所需的角色**

  如要啟用 API，您必須具備 `serviceusage.services.enable` 權限。如果您建立了專案，可能已透過擁有者角色 (`roles/owner`) 取得這項權限。否則，您可以透過 Service Usage 管理員角色 (`roles/serviceusage.serviceUsageAdmin`) 取得這項權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。

  ```
  gcloud services enable bigquery.googleapis.com bigqueryconnection.googleapis.com storage.googleapis.com
  ```

### 必要的角色

如要取得完成本教學課程所需的權限，請要求管理員在專案中授予您下列 IAM 角色：

* 建立資料集、物件資料表和模型：[BigQuery 資料編輯者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.dataEditor) (`roles/bigquery.dataEditor`)
* 建立、委派及使用連線：[BigQuery 連線管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.connectionAdmin) (`roles/bigquery.connectionAdmin`)
* 建立預留項目和預留項目指派作業：[BigQuery 資源管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.resourceAdmin) (`roles/bigquery.resourceAdmin`)
* 執行 BigQuery 工作：[BigQuery 工作使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.jobUser) (`roles/bigquery.jobUser`)
* 建立 Cloud Storage bucket 並上傳模型檔案：Storage 管理員 (`roles/storage.admin`)，或現有 bucket 的 Storage 物件管理員 (`roles/storage.objectAdmin`)

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

## 建立預留項目

如要使用匯入的模型，在物件資料表執行 BigQuery ML 推論，您必須為專案指派 BigQuery 預留項目 (Enterprise 或 Enterprise Plus 版本)，用於`QUERY`工作。如果專案已在 `US` 多區域指派預留項目，可以略過這個部分。

### 建立運算單元預留項目

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在導覽選單中，按一下「Workload management」(工作負載管理)。
3. 點選「Create reservation」(建立預留項目)。
4. 在「Create reservation」(建立預留項目) 頁面，設定預留項目：

   1. 在「Reservation name」(預留項目名稱) 欄位輸入 `bqml-tutorial-reservation`。
   2. 在「位置」部分，選取「us (多個美國區域)」。
   3. 其他設定均保留預設值，然後點選「Save」(儲存)。

### 將預留項目指派給專案

1. 在「Workload management」(工作負載管理) 頁面的「Slot Reservations」(運算單元預留項目) 分頁中，找到 `bqml-tutorial-reservation`。
2. 依序點選「more\_vert
   **動作」>「建立作業」**。
3. 在「Create assignment rule」(建立指派規則) 窗格中，將「Rule type」(規則類型) 設為「Job Routing (Assignment)」(工作轉送 (指派))。
4. 在「指派對象」步驟中，設定指派對象：
   1. 在「Select an organization, folder or project」(選取組織、資料夾或專案) 欄位中，按一下「Browse」(瀏覽)，然後選取專案。
   2. 在「工作類型」部分，保持選取「查詢」。
5. 按一下「繼續」。
6. 在「Reservation」(預留項目) 步驟中，將「Reservation」(預留項目) 設為 `bqml-tutorial-reservation`，然後點選「Create」(建立)。

## 建立資料集

如要建立 BigQuery 資料集，請選取下列其中一個選項：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」中展開專案，然後點選「資料集」。
4. 在「Datasets」(資料集) 頁面，按一下add「Create dataset」(建立資料集)。
5. 在「建立資料集」窗格中，執行下列操作：

   * 在「Dataset ID」(資料集 ID) 中輸入 `bqml_tutorial`。
   * 在「資料位置」部分，選取「US」。

   其餘設定均保留預設值。
6. 點選「建立資料集」。

### bq

如要建立新的資料集，請使用 [`bq mk --dataset` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#mk-dataset)。

1. 建立名為 `bqml_tutorial` 的資料集，並將資料位置設為 `US`：

   ```
   bq mk --dataset \
     --location=US \
     --description "BigQuery ML tutorial dataset." \
     bqml_tutorial
   ```
2. 確認資料集已建立：

   ```
   bq ls
   ```

### API

使用定義的[資料集資源](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets?hl=zh-tw)呼叫 [`datasets.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/insert?hl=zh-tw) 方法：

```
{
  "datasetReference": {
     "datasetId": "bqml_tutorial"
  }
}
```

## 建立連線

在建立資料集的 `US` 多區域中，建立 [Cloud 資源連結](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection?hl=zh-tw)。

選取下列選項之一：

### 控制台

1. 前往「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案名稱，然後點選「Connections」(連線)。
4. 在「Connections」(連線) 頁面，按一下「Create connection」(建立連線)。
5. 在「連線類型」部分，選擇「Vertex AI 遠端模型、遠端函式、BigLake 和 Spanner (Cloud 資源)」。
6. 在「連線 ID」欄位中，輸入連線名稱。
7. 在「位置類型」部分，選取連線位置。連線應與其他資源 (例如資料集) 位於相同位置。
8. 點選「建立連線」。
9. 點選「前往連線」。
10. 在「連線資訊」窗格中，複製服務帳戶 ID，以便在後續步驟中使用。

### SQL

使用 [`CREATE CONNECTION` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language?hl=zh-tw#create_connection_statement)：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   CREATE CONNECTION [IF NOT EXISTS] `CONNECTION_NAME`
   OPTIONS (
     connection_type = "CLOUD_RESOURCE",
     friendly_name = "FRIENDLY_NAME",
     description = "DESCRIPTION"
     );
   ```

   替換下列內容：

   * `CONNECTION_NAME`：連線名稱，格式為 `PROJECT_ID.LOCATION.CONNECTION_ID`、`LOCATION.CONNECTION_ID` 或 `CONNECTION_ID`。如果省略專案或位置，系統會根據執行陳述式的專案和位置推斷。
   * `FRIENDLY_NAME` (選用)：連線的描述性名稱。
   * `DESCRIPTION` (選用)：連線說明。
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### bq

1. 在指令列環境中建立連線：

   ```
   bq mk --connection --location=REGION --project_id=PROJECT_ID \
       --connection_type=CLOUD_RESOURCE CONNECTION_ID
   ```

   `--project_id` 參數會覆寫預設專案。

   更改下列內容：

   * `REGION`：[連線區域](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw#supported_locations)
   * `PROJECT_ID`：您的 Google Cloud 專案 ID
   * `CONNECTION_ID`：連線 ID

   建立連線資源時，BigQuery 會建立專屬的系統服務帳戶，並與連線建立關聯。

   **疑難排解**：如果收到下列連線錯誤訊息，請[更新 Google Cloud SDK](https://docs.cloud.google.com/sdk/docs/quickstart?hl=zh-tw)：

   ```
   Flags parsing error: flag --connection_type=CLOUD_RESOURCE: value should be one of...
   ```
2. 擷取並複製服務帳戶 ID，以便在後續步驟中使用：

   ```
   bq show --connection PROJECT_ID.REGION.CONNECTION_ID
   ```

   輸出結果會與下列內容相似：

   ```
   name                          properties
   1234.REGION.CONNECTION_ID     {"serviceAccountId": "connection-1234-9u56h9@gcp-sa-bigquery-condel.iam.gserviceaccount.com"}
   ```

### Python

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Python 設定操作說明進行操作。詳情請參閱 [BigQuery Python API 參考文件](https://docs.cloud.google.com/python/docs/reference/bigquery/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import google.api_core.exceptions
from google.cloud import bigquery_connection_v1

client = bigquery_connection_v1.ConnectionServiceClient()


def create_connection(
    project_id: str,
    location: str,
    connection_id: str,
):
    """Creates a BigQuery connection to a Cloud Resource.

    Cloud Resource connection creates a service account which can then be
    granted access to other Google Cloud resources for federated queries.

    Args:
        project_id: The Google Cloud project ID.
        location: The location of the connection (for example, "us-central1").
        connection_id: The ID of the connection to create.
    """

    parent = client.common_location_path(project_id, location)

    connection = bigquery_connection_v1.Connection(
        friendly_name="Example Connection",
        description="A sample connection for a Cloud Resource.",
        cloud_resource=bigquery_connection_v1.CloudResourceProperties(),
    )

    try:
        created_connection = client.create_connection(
            parent=parent, connection_id=connection_id, connection=connection
        )
        print(f"Successfully created connection: {created_connection.name}")
        print(f"Friendly name: {created_connection.friendly_name}")
        print(
            f"Service Account: {created_connection.cloud_resource.service_account_id}"
        )

    except google.api_core.exceptions.AlreadyExists:
        print(f"Connection with ID '{connection_id}' already exists.")
        print("Please use a different connection ID.")
    except Exception as e:
        print(f"An unexpected error occurred while creating the connection: {e}")
```

### Node.js

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Node.js 設定操作說明進行操作。詳情請參閱 [BigQuery Node.js API 參考文件](https://googleapis.dev/nodejs/bigquery/latest/index.html)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
const {ConnectionServiceClient} =
  require('@google-cloud/bigquery-connection').v1;
const {status} = require('@grpc/grpc-js');

const client = new ConnectionServiceClient();

/**
 * Creates a new BigQuery connection to a Cloud Resource.
 *
 * A Cloud Resource connection creates a service account that can be granted access
 * to other Google Cloud resources.
 *
 * @param {string} projectId The Google Cloud project ID. for example, 'example-project-id'
 * @param {string} location The location of the project to create the connection in. for example, 'us-central1'
 * @param {string} connectionId The ID of the connection to create. for example, 'example-connection-id'
 */
async function createConnection(projectId, location, connectionId) {
  const parent = client.locationPath(projectId, location);

  const connection = {
    friendlyName: 'Example Connection',
    description: 'A sample connection for a Cloud Resource',
    // The service account for this cloudResource will be created by the API.
    // Its ID will be available in the response.
    cloudResource: {},
  };

  const request = {
    parent,
    connectionId,
    connection,
  };

  try {
    const [response] = await client.createConnection(request);

    console.log(`Successfully created connection: ${response.name}`);
    console.log(`Friendly name: ${response.friendlyName}`);

    console.log(`Service Account: ${response.cloudResource.serviceAccountId}`);
  } catch (err) {
    if (err.code === status.ALREADY_EXISTS) {
      console.log(`Connection '${connectionId}' already exists.`);
    } else {
      console.error(`Error creating connection: ${err.message}`);
    }
  }
}
```

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.api.gax.rpc.AlreadyExistsException;
import com.google.api.gax.rpc.ApiException;
import com.google.cloud.bigquery.connection.v1.CloudResourceProperties;
import com.google.cloud.bigquery.connection.v1.Connection;
import com.google.cloud.bigquery.connection.v1.CreateConnectionRequest;
import com.google.cloud.bigquery.connection.v1.LocationName;
import com.google.cloud.bigqueryconnection.v1.ConnectionServiceClient;
import java.io.IOException;

public class CreateConnection {

  /**
   * Creates a BigQuery connection to a Cloud Resource. A Cloud Resource connection provisions a
   * service account that can be granted access to other Google Cloud resources for federated
   * queries.
   *
   * @param projectId The Google Cloud project ID (for example, "example-project-id").
   * @param location The geographic location of the connection (for example, "us-central1").
   * @param connectionId The ID of the connection to create (for example, "example-connection-id").
   */
  public static void createConnection(String projectId, String location, String connectionId) {
    LocationName parent = LocationName.of(projectId, location);

    // CloudResourceProperties provisions a managed Google Cloud service account on creation.
    CloudResourceProperties cloudResourceProperties = CloudResourceProperties.newBuilder().build();
    Connection connection =
        Connection.newBuilder()
            .setFriendlyName("Example Connection")
            .setDescription("Cloud Resource connection for federated queries.")
            .setCloudResource(cloudResourceProperties)
            .build();

    CreateConnectionRequest request =
        CreateConnectionRequest.newBuilder()
            .setParent(parent.toString())
            .setConnectionId(connectionId)
            .setConnection(connection)
            .build();

    try (ConnectionServiceClient client = ConnectionServiceClient.create()) {
      Connection response = client.createConnection(request);

      System.out.printf("Successfully created connection: %s%n", response.getName());
      System.out.printf("Friendly name: %s%n", response.getFriendlyName());
      System.out.printf(
          "Service Account: %s%n", response.getCloudResource().getServiceAccountId());
    } catch (AlreadyExistsException err) {
      System.err.printf(
          "error: connection '%s' already exists in location '%s' for project '%s': %s%n",
          connectionId, location, projectId, err.getMessage());
    } catch (ApiException | IOException err) {
      System.err.printf(
          "error: failed to create connection '%s' in location '%s' for project '%s': %s%n",
          connectionId, location, projectId, err.getMessage());
    }
  }
```

### Terraform

使用 [`google_bigquery_connection`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_connection) 資源。

**注意：**如要使用 Terraform 建立 BigQuery 物件，必須啟用 [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

下列範例會在 `US` 區域中建立名為 `my_cloud_resource_connection` 的 Cloud 資源連結：

```
# This queries the provider for project information.
data "google_project" "default" {}

# This creates a cloud resource connection in the US region named my_cloud_resource_connection.
# Note: The cloud resource nested object has only one output field - serviceAccountId.
resource "google_bigquery_connection" "default" {
  connection_id = "my_cloud_resource_connection"
  project       = data.google_project.default.project_id
  location      = "US"
  cloud_resource {}
}
```

如要在 Google Cloud 專案中套用 Terraform 設定，請完成下列各節的步驟。

## 準備 Cloud Shell

1. 啟動 [Cloud Shell](https://shell.cloud.google.com/?hl=zh-tw)。
2. 設定要套用 Terraform 設定的預設 Google Cloud 專案。

   每個專案只需執行這個指令一次，而且可以在任何目錄中執行。

   ```
   export GOOGLE_CLOUD_PROJECT=PROJECT_ID
   ```

   如果您在 Terraform 設定檔中設定明確的值，環境變數就會遭到覆寫。

## 準備目錄

每個 Terraform 設定檔都必須有自己的目錄 (也稱為「根模組」)。

1. 在 [Cloud Shell](https://shell.cloud.google.com/?hl=zh-tw) 中建立目錄，並在該目錄中建立新檔案。檔案名稱必須有 `.tf` 副檔名，例如 `main.tf`。在本教學課程中，這個檔案稱為 `main.tf`。

   ```
   mkdir DIRECTORY && cd DIRECTORY && touch main.tf
   ```
2. 如果您正在進行教學課程，可以複製每個章節或步驟中的程式碼範例。

   將程式碼範例複製到新建立的 `main.tf`。

   您也可以從 GitHub 複製程式碼。如果 Terraform 程式碼片段是端對端解決方案的一部分，建議您採用這種做法。
3. 請查看並修改範例參數，以便套用至您的環境。
4. 儲存變更。
5. 初始化 Terraform。每個目錄只需執行一次這項操作。

   ```
   terraform init
   ```

   如要使用最新版 Google 供應商，可以視需要加入 `-upgrade` 選項：

   ```
   terraform init -upgrade
   ```

## 套用變更

1. 查看設定，確認 Terraform 要建立或更新的資源符合預期：

   ```
   terraform plan
   ```

   視需要修正設定。
2. 執行下列指令，並在提示中輸入 `yes`，套用 Terraform 設定：

   ```
   terraform apply
   ```

   等待 Terraform 顯示「Apply complete!」訊息。
3. [開啟 Google Cloud 專案](https://console.cloud.google.com/?hl=zh-tw)即可查看結果。在 Google Cloud 控制台的 UI 中前往資源，確認 Terraform 已建立或更新資源。

**注意：**Terraform 範例通常會假設 Google Cloud 專案已啟用必要的 API。

## 建立物件資料表

根據公開 `gs://cloud-samples-data/vision/automl_classification/flowers/daisy/` bucket 資料夾中的圖片檔，建立名為 `vision_images` 的[物件資料表](https://docs.cloud.google.com/bigquery/docs/object-tables?hl=zh-tw)：

**注意：**由於本教學課程使用公開 Cloud Storage bucket，因此您不需要將 bucket 的存取權授予連線的服務帳戶。如果您在私人 bucket 上建立物件資料表，請[在 bucket 層級](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions?hl=zh-tw#bucket-add)，將 Storage 物件檢視者 (`roles/storage.objectViewer`) 角色授予連線的服務帳戶。

### SQL

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中執行下列陳述式：

   ```
   CREATE EXTERNAL TABLE `bqml_tutorial.vision_images`
   WITH CONNECTION `LOCATION.CONNECTION_ID`
   OPTIONS (
    object_metadata = 'SIMPLE',
    uris = ['gs://cloud-samples-data/vision/automl_classification/flowers/daisy/*.jpg']
   );
   ```

   更改下列內容：

   * `LOCATION`：連線位置
   * `CONNECTION_ID`：連線 ID

### bq

在 Cloud Shell 中執行 [`bq mk` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#mk-table)，建立物件資料表：

```
bq mk --table \
  --external_table_definition='gs://cloud-samples-data/vision/automl_classification/flowers/daisy/*@LOCATION.CONNECTION_ID' \
  --object_metadata=SIMPLE \
  bqml_tutorial.vision_images
```

更改下列內容：

* `LOCATION`：連線位置
* `CONNECTION_ID`：連線 ID

## 建立 Cloud Storage bucket 並上傳模型

1. 在 `US` 多區域[建立 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)，用於存放模型檔案。
2. [下載](https://tfhub.dev/tensorflow/resnet_50/classification/1?tf-hub-format=compressed)預先訓練的 ResNet 50 模型封存檔至本機電腦，並解壓縮。解壓縮的檔案包含 `saved_model.pb` 檔案和 `variables` 目錄。
3. 將 `saved_model.pb` 檔案和 `variables` 目錄[上傳](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)至您建立的 Cloud Storage bucket。

## 將模型載入 BigQuery ML

使用 [`CREATE MODEL` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow?hl=zh-tw)，將匯入的模型載入 BigQuery ML：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中執行下列陳述式：

   ```
   CREATE OR REPLACE MODEL `bqml_tutorial.resnet`
   OPTIONS (
    model_type = 'TENSORFLOW',
    model_path = 'gs://BUCKET_NAME/*'
   );
   ```

   將 `BUCKET_NAME` 替換為含有模型檔案的 Cloud Storage bucket 名稱。

   查詢會在幾分鐘內完成，完成後，模型 `resnet` 會顯示在 `bqml_tutorial` 資料集中。沒有查詢結果。

## 檢查模型

檢查匯入的模型，查看其輸入和輸出結構定義：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在「Explorer」窗格中展開專案，然後點選「`bqml_tutorial`」資料集。在「Models」(模型) 分頁中，點選 `resnet` 模型。
3. 在「Label Column」(標籤欄) 部分，請注意輸出欄位名稱 `activation_49`。這個欄位包含預測的類別 logits。
4. 在「Feature Columns」(特徵欄) 區段中，記下輸入欄位名稱 `input_1`。模型預期會收到名為 `input_1`、形狀為 `[224, 224, 3]` 的圖片張量輸入。您會在 `SELECT` 陳述式中參照這個欄位名稱，為推論準備輸入資料。

## 執行推論

使用 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)，透過 `resnet` 模型對 `vision_images` 物件資料表執行推論。查詢會使用 [`ML.DECODE_IMAGE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-decode-image?hl=zh-tw) 和 [`ML.RESIZE_IMAGE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-resize-image?hl=zh-tw) 函式，將原始圖片位元組轉換為模型預期的 `[224, 224, 3]` 張量格式。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中執行下列陳述式：

   ```
   SELECT *
   FROM ML.PREDICT(
     MODEL `bqml_tutorial.resnet`,
     (
       SELECT
         uri,
         ML.RESIZE_IMAGE(ML.DECODE_IMAGE(data), 224, 224, FALSE) AS input_1
       FROM
         `bqml_tutorial.vision_images`
       LIMIT 5
     )
   );
   ```

   輸出結果會與下列內容相似：

   ```
   +------------------------+----------------------------------------------------+--------------------+---------------------+
   | activation_49          | uri                                                | input_1.dimensions | input_1.values      |
   +------------------------+----------------------------------------------------+--------------------+---------------------+
   | 7.2967071274021578e-10 | gs://cloud-samples-data/.../daisy/102841525_b...   | 224                | 0.55357986688613892 |
   | 2.0590241547324695e-06 | ...                                                | 224                | 0.5058633685112     |
   | 2.6693300902991268e-09 | ...                                                | 3                  | 0.3575282096862793  |
   | 1.5249789209192954e-09 | ...                                                |                    | 0.61219573020935059 |
   +------------------------+----------------------------------------------------+--------------------+---------------------+
   ```

   `activation_49` 欄會顯示圖片屬於 1001 個可能類別標籤中各個標籤的機率。

   下列查詢會顯示圖片的前五個預測類別標籤：

   ```
   SELECT
     class_index,
     image_prob
   FROM
     ML.PREDICT(
       MODEL `bqml_tutorial.resnet`,
       (
         SELECT
           uri,
           ML.RESIZE_IMAGE(ML.DECODE_IMAGE(data), 224, 224, FALSE) AS input_1
         FROM
           `bqml_tutorial.vision_images`
         WHERE
           uri = 'gs://cloud-samples-data/vision/automl_classification/flowers/daisy/102841525_bd6628ae3c.jpg'
       )
     ),
     UNNEST(activation_49) AS image_prob WITH OFFSET AS class_index
   ORDER BY
     image_prob DESC
   LIMIT 5;
   ```

   輸出結果會與下列內容相似：

   ```
   +-------------+------------+
   | class_index | image_prob |
   +-------------+------------+
   | 985         | 0.9920699  |
   | 309         | 0.0043396  |
   | 324         | 0.0008611  |
   | 321         | 0.0005134  |
   | 323         | 0.0004428  |
   +-------------+------------+
   ```

   機率最高的類別是 `class_index` 985，對應到 `daisy` 標籤。

## 清除所用資源

為避免因為本教學課程所用資源，導致系統向 Google Cloud 收取費用，請刪除含有相關資源的專案，或者保留專案但刪除個別資源。

### 刪除專案

**注意**：刪除專案會造成以下影響：

* **專案中的所有內容都會遭到刪除。**如果使用現有專案來進行本文中的任務，刪除專案將一併移除當中已完成的其他任務'。
* **自訂專案 ID 會消失。**當您之前建立這個專案時，可能建立了想要在日後使用的自訂專案 ID。如要保留使用該專案 ID 的網址 (例如 `appspot.com` 網址)，請刪除在該專案中選取的資源，而不是刪除整個專案。

如果打算探索多種架構、教學課程或快速入門導覽課程，重複使用專案可避免超出專案配額限制。

刪除 Google Cloud 專案：

```
gcloud projects delete PROJECT_ID
```

### 刪除個別資源

如要重複使用專案，請刪除您為教學課程建立的資源：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 刪除 `bqml_tutorial` 資料集。刪除資料集也會一併刪除模型和物件資料表：

   1. 在「Explorer」窗格中展開專案，然後點選「資料集」。
   2. 在「Datasets」(資料集) 清單中，點選 `bqml_tutorial` 資料集。
   3. 在詳細資料窗格中，按一下「delete 刪除」。
   4. 在「Delete dataset」(刪除資料集) 對話方塊中，按一下「Delete」(刪除)。
3. 刪除連線：

   1. 在「Explorer」窗格中展開專案，然後點選「連線」。
   2. 在「Connections」(連線) 清單中，按一下您建立的連線。
   3. 在詳細資料窗格中，按一下「delete 刪除」。
   4. 在「Delete connection」(刪除連線) 對話方塊中，輸入 `delete` 確認刪除。
   5. 點選「刪除」。
4. 刪除 Cloud Storage bucket：

   1. 前往「Cloud Storage Buckets」頁面。

   [前往 Cloud Storage bucket](https://console.cloud.google.com/storage/browser?hl=zh-tw)

   1. 勾選您建立的值區旁的核取方塊，然後按一下「Delete」(刪除)。
   2. 在確認對話方塊中輸入 `DELETE`，然後按一下「Delete」(刪除)。
5. 如果您為本教學課程建立了 `bqml-tutorial-reservation` 預留項目，請刪除指派作業和預留項目，以免持續產生運算單元費用：

   1. 前往 Google Cloud 控制台的「BigQuery」頁面。

      [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
   2. 在導覽選單中，按一下「Workload management」(工作負載管理)。
   3. 在「Slot Reservations」(運算單元預留項目) 分頁中，展開 `bqml-tutorial-reservation`。
   4. 在專案指派作業旁，依序按一下more\_vert「Actions」(動作) **>「Delete」(刪除)**。
   5. 按一下 `bqml-tutorial-reservation` 旁的 more\_vert「Actions」(動作) >「Delete」(刪除)，然後按一下「Delete」(刪除) 加以確認。

### gcloud

1. 刪除資料集 `bqml_tutorial`：

   ```
   bq rm --dataset --recursive bqml_tutorial
   ```
2. 刪除連線：

   ```
   bq rm --connection LOCATION.CONNECTION_ID
   ```

   更改下列內容：

   * `<var>LOCATION</var>`：連線位置
   * `<var>CONNECTION_ID</var>`：連線 ID
3. 刪除 Cloud Storage bucket：

   ```
   gcloud storage rm --recursive gs://BUCKET_NAME
   ```

   將 `BUCKET_NAME` 替換為您建立的值區名稱。
4. 如果您建立了 `bqml-tutorial-reservation` 預留項目，請移除其專案指派作業，並刪除預留項目：

   ```
   bq rm --project_id=PROJECT_ID --location=us \
     --reservation_assignment \
     bqml-tutorial-reservation.ASSIGNMENT_ID
   bq rm --project_id=PROJECT_ID --location=us \
     --reservation bqml-tutorial-reservation
   ```

   更改下列內容：

   * `PROJECT_ID`：專案 ID
   * `ASSIGNMENT_ID`：預留項目指派作業的 ID。如要取得指派作業 ID，請參閱「[尋找專案的預留項目指派作業](https://docs.cloud.google.com/bigquery/docs/reservations-assignments?hl=zh-tw#list-assignment)」。

## 後續步驟

* 進一步瞭解如何[對圖片物件資料表執行推論](https://docs.cloud.google.com/bigquery/docs/object-table-inference?hl=zh-tw)。
* 進一步瞭解[物件資料表](https://docs.cloud.google.com/bigquery/docs/object-table-introduction?hl=zh-tw)。
* 進一步瞭解 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)。
* 進一步瞭解如何[匯入 TensorFlow 模型](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow?hl=zh-tw)。
* 試用教學課程「[使用匯入的特徵向量模型分析圖片](https://docs.cloud.google.com/bigquery/docs/inference-tutorial-mobilenet?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-06 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-06 (世界標準時間)。"],[],[]]