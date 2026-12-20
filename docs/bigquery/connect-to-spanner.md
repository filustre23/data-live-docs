Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 連線至 Spanner

BigQuery 中的 Spanner [連線](https://docs.cloud.google.com/bigquery/docs/connections-api-intro?hl=zh-tw)可讓使用者即時[查詢 Spanner 中的資料](https://docs.cloud.google.com/bigquery/docs/spanner-federated-queries?hl=zh-tw)，不必將資料複製或移動到 BigQuery。您可以建立 Spanner 連線，並與使用者共用。

## 事前準備

* 啟用 BigQuery Connection API。  

  [啟用 API](https://console.cloud.google.com/apis/library/bigqueryconnection.googleapis.com?hl=zh-tw)
* 如要取得連結 Spanner 所需的權限，請要求管理員授予您專案的 [BigQuery 連線管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.connectionAdmin) (`roles/bigquery.connectionAdmin`) IAM 角色。如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

  您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

## 建立 Spanner 連線

選取下列選項之一：

### 控制台

1. 前往「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中，點選「add 新增資料」。

   「Add data」(新增資料) 對話方塊隨即開啟。
4. 在「篩選依據」窗格的「資料來源類型」部分，選取「資料庫」。

   或者，您也可以在「Search for data sources」(搜尋資料來源) 欄位中輸入 `Spanner`。
5. 在「精選資料來源」部分，點選「Google Cloud Spanner」。
6. 按一下「Google Cloud Spanner: BigQuery Federation」解決方案卡片。
7. 在「外部資料來源」窗格，輸入下列資訊：

   * 在「Connection type」(連線類型) 部分，選取「Cloud Spanner」。
   * 在「Connection ID」(連線 ID) 專區中輸入連線資源的 ID。可以使用英文字母、數字和底線。
   * 在「Location type」(位置類型) 部分，選取[與外部資料來源區域相容](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw#supported_regions)的 BigQuery 位置 (或區域)。
   * (選用) 在「好記名稱」輸入容易使用的連線名稱，例如 `My connection resource`。這可以是任何值，只要日後需修改時能輕鬆識別即可。
   * 選用：在「說明」部分，輸入這項連線資源的說明。
   * 在「Database name」(資料庫名稱) 部分，按照下列格式輸入 Spanner 資料庫的名稱：`"projects/PROJECT_ID/instances/INSTANCE/databases/DATABASE"`
   * 選用：如要執行並行讀取，請選取「Read data in parallel」(並行讀取資料)。Spanner 可將特定查詢分成較小的部分或分區，並平行擷取分區。詳情請參閱 Spanner 說明文件中的「[平行讀取資料](https://docs.cloud.google.com/spanner/docs/reads?hl=zh-tw#read_data_in_parallel)」。這個選項僅適用於執行計畫中第一個運算子為[分散式聯集](https://docs.cloud.google.com/spanner/docs/query-execution-operators?hl=zh-tw#distributed-union)運算子的查詢。其他查詢則會傳回錯誤。如要查看 Spanner 查詢的查詢執行計畫，請參閱「[瞭解 Spanner 如何執行查詢](https://docs.cloud.google.com/spanner/docs/sql-best-practices?hl=zh-tw#how-execute-queries)」。
   * 選用：在「Database role」(資料庫角色) 中，輸入 Spanner 資料庫角色的名稱。如果不是空白，這項連線預設會使用這個資料庫角色查詢 Spanner。透過這個連線提交查詢的 Spanner 精細的存取控管使用者，必須由管理員授予這個角色的存取權，且資料庫角色必須具備外部查詢中指定的所有結構定義物件的 `SELECT` 權限。如要瞭解精細的存取控管機制，請參閱「[關於精細的存取控管機制](https://docs.cloud.google.com/spanner/docs/fgac-about?hl=zh-tw)」。
   * 選用：如要啟用 Data Boost，請選取「使用 Spanner Data Boost」。[Data Boost](https://docs.cloud.google.com/bigquery/docs/spanner-federated-queries?hl=zh-tw#data_boost) 可讓您執行數據分析查詢和資料匯出作業，幾乎不會影響佈建的 BigQuery 執行個體上現有的工作負載。如要啟用 Data Boost，請選取「Data Boost」和「平行讀取資料」。
8. 點選「建立連線」。

### bq

如要建立連線，請使用 [`bq mk`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#mk-connection) 指令，並加上 `--connection` 旗標。

```
bq mk --connection \
    --connection_type=CLOUD_SPANNER \
    --properties='PROPERTIES' \
    --location=LOCATION \
    --display_name='FRIENDLY_NAME' \
    --description 'DESCRIPTION' \
    CONNECTION_ID
```

更改下列內容：

* `PROPERTIES`：包含下列欄位的 JSON 物件：

  + `"database"`：連線的 Spanner 資料庫

    請以字串形式指定，格式如下：`"projects/PROJECT_ID/instances/INSTANCE/databases/DATABASE"`。
  + `"use_parallelism"`：(選用) 如果 `true`，這個連線會執行平行讀取

    預設值為 `false`。Spanner 可將特定查詢分成較小的部分或分區，並平行擷取分區。詳情請參閱 Spanner 說明文件中的「[平行讀取資料](https://docs.cloud.google.com/spanner/docs/reads?hl=zh-tw#read_data_in_parallel)」。這個選項僅適用於執行計畫中第一個運算子為[分散式聯集](https://docs.cloud.google.com/spanner/docs/query-execution-operators?hl=zh-tw#distributed-union)運算子的查詢。其他查詢則會傳回錯誤。如要查看 Spanner 查詢的查詢執行計畫，請參閱「[瞭解 Spanner 如何執行查詢](https://docs.cloud.google.com/spanner/docs/sql-best-practices?hl=zh-tw#how-execute-queries)」。
  + `"database_role"`：(選用) 如果不是空白，這項連線預設會使用這個資料庫角色查詢 Spanner。透過這個連線提交查詢的 Spanner 精細存取權控管使用者，必須由管理員授予這個角色的存取權，且資料庫角色必須具備外部查詢中指定的所有結構定義物件 `SELECT` 權限。

    如未指定，連線會使用 Spanner 的 IAM 預先定義角色進行驗證，且使用這項連線執行查詢的主體必須已獲派 `roles/spanner.databaseReader` IAM 角色。

    如要瞭解精細的存取控管機制，請參閱「[關於精細的存取控管機制](https://docs.cloud.google.com/spanner/docs/fgac-about?hl=zh-tw)」。
  + `"useDataBoost"`：(選用) 如果設為 `true`，使用者就能透過這個連線使用 [Data Boost](https://docs.cloud.google.com/bigquery/docs/spanner-federated-queries?hl=zh-tw#data_boost)。Data Boost 可讓使用者在獨立的運算資源中執行聯合查詢，與佈建的執行個體分開，避免影響現有的工作負載。如要啟用 Data Boost，請將 `"useDataBoost"` 設為 `true`，並將 `"use_parallelism"` 設為 `true`。

    如要使用 Data Boost，透過這個連線執行查詢的主體必須具備 `spanner.databases.useDataBoost` 權限。根據預設，`roles/spanner.admin` 和 `roles/spanner.databaseAdmin` 角色都具備這項權限。
* `LOCATION`：[與外部資料來源區域相容](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw#supported_regions)的 BigQuery 位置。
* `CONNECTION_ID`：連線資源的 ID

  連線 ID 可以包含英文字母、數字和底線。如未提供連線 ID，BigQuery 會自動產生專屬 ID。

  以下範例會建立名為 `my_connection_id` 的新連線資源。

  ```
  bq mk --connection \
    --connection_type='CLOUD_SPANNER' \
    --properties='{"database":"projects/my_project/instances/my_instance/databases/database1"}' \
    --project_id=federation-test \
    --location=us \
    my_connection_id
  ```

### API

在 `ConnectionService` 服務中呼叫 [`CreateConnection` 方法](https://docs.cloud.google.com/bigquery/docs/reference/bigqueryconnection/rpc/google.cloud.bigquery.connection.v1?hl=zh-tw#createconnectionrequest)。

## 與使用者共用連線

您可以授予下列角色，讓使用者查詢資料及管理連結：

* `roles/bigquery.connectionUser`：可讓使用者透過連線連結外部資料來源，並對這些來源執行查詢。
* `roles/bigquery.connectionAdmin`：可讓使用者管理連線。

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/access-control?hl=zh-tw)」。

選取下列選項之一：

### 控制台

1. 前往「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)

   專案中的連線會列在「連線」群組中。
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 依序點選專案和「連線」，然後選取連線。
4. 在「詳細資料」窗格中，按一下「共用」即可共用連線。接著，按照下列步驟操作：

   1. 在「Connection permissions」(連線權限) 對話方塊中，新增或編輯主體，與其他主體共用連線。
   2. 按一下「儲存」。

### bq

您無法使用 bq 指令列工具共用連線。如要共用連線，請使用 Google Cloud 控制台或 BigQuery Connections API 方法。

### API

使用 BigQuery Connections REST API 參考資料部分的 [`projects.locations.connections.setIAM` 方法](https://docs.cloud.google.com/bigquery/docs/reference/bigqueryconnection/rest/v1/projects.locations.connections?hl=zh-tw#methods)，並提供 `policy` 資源的執行個體。

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.api.resourcenames.ResourceName;
import com.google.cloud.bigquery.connection.v1.ConnectionName;
import com.google.cloud.bigqueryconnection.v1.ConnectionServiceClient;
import com.google.iam.v1.Binding;
import com.google.iam.v1.Policy;
import com.google.iam.v1.SetIamPolicyRequest;
import java.io.IOException;

// Sample to share connections
public class ShareConnection {

  public static void main(String[] args) throws IOException {
    // TODO(developer): Replace these variables before running the sample.
    String projectId = "MY_PROJECT_ID";
    String location = "MY_LOCATION";
    String connectionId = "MY_CONNECTION_ID";
    shareConnection(projectId, location, connectionId);
  }

  static void shareConnection(String projectId, String location, String connectionId)
      throws IOException {
    try (ConnectionServiceClient client = ConnectionServiceClient.create()) {
      ResourceName resource = ConnectionName.of(projectId, location, connectionId);
      Binding binding =
          Binding.newBuilder()
              .addMembers("group:example-analyst-group@google.com")
              .setRole("roles/bigquery.connectionUser")
              .build();
      Policy policy = Policy.newBuilder().addBindings(binding).build();
      SetIamPolicyRequest request =
          SetIamPolicyRequest.newBuilder()
              .setResource(resource.toString())
              .setPolicy(policy)
              .build();
      client.setIamPolicy(request);
      System.out.println("Connection shared successfully");
    }
  }
}
```

## 後續步驟

* 瞭解不同的[連線類型](https://docs.cloud.google.com/bigquery/docs/connections-api-intro?hl=zh-tw)。
* 瞭解如何[管理連結](https://docs.cloud.google.com/bigquery/docs/working-with-connections?hl=zh-tw)。
* 瞭解[聯合查詢](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw)。
* 瞭解如何[查詢 Spanner 資料](https://docs.cloud.google.com/bigquery/docs/spanner-federated-queries?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-19 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-19 (世界標準時間)。"],[],[]]