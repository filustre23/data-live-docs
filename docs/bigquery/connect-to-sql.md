Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 連線至 Cloud SQL

BigQuery 中的 Cloud SQL [連線](https://docs.cloud.google.com/bigquery/docs/connections-api-intro?hl=zh-tw)可讓使用者即時[查詢 Cloud SQL 中的資料](https://docs.cloud.google.com/bigquery/docs/cloud-sql-federated-queries?hl=zh-tw)，不必將資料複製或移至 BigQuery。如要設定這項連線，請[建立 Cloud SQL 連線](#create-sql-connection)，並[授予 BigQuery 連線服務代理存取權](#access-sql)。

## 事前準備

1. 選取含有 Cloud SQL 資料庫的專案。  

   [前往專案選取器](https://console.cloud.google.com/projectselector2/home/dashboard?hl=zh-tw)
2. 啟用 BigQuery Connection API。  

   [啟用 API](https://console.cloud.google.com/apis/library/bigqueryconnection.googleapis.com?hl=zh-tw)
3. 確認 Cloud SQL 執行個體具有[公開 IP 連線](https://docs.cloud.google.com/sql/docs/mysql/configure-ip?hl=zh-tw)或[私人連線](https://docs.cloud.google.com/sql/docs/mysql/configure-private-ip?hl=zh-tw)：  
   * 如要保護 Cloud SQL 執行個體，您可以新增公開 IP 連線，而不指定授權位址。這樣一來，執行個體就無法透過公開網際網路存取，但可供 BigQuery 查詢。
   * 如要讓 BigQuery 透過私人連線存取 Cloud SQL 資料，請為[新](https://docs.cloud.google.com/sql/docs/mysql/configure-private-ip?hl=zh-tw#new-private-instance)或[現有](https://docs.cloud.google.com/sql/docs/mysql/configure-private-ip?hl=zh-tw#existing-private-instance) Cloud SQL 執行個體設定私人 IP 連線，然後勾選「啟用私人路徑」核取方塊。這項服務使用內部直接路徑，而非虛擬私有雲中的私人 IP 位址。
4. 如要取得建立 Cloud SQL 連線所需的權限，請要求管理員授予您專案的 [BigQuery 連線管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.connectionAdmin) (`roles/bigquery.connectionAdmin`) IAM 角色。如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

   您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

## 建立 Cloud SQL 連線

連線至 Cloud SQL 時，最佳做法是使用連線處理資料庫憑證。連線會經過加密，並安全地儲存在 BigQuery 連線服務中。如果使用者憑證對來源中的其他資料有效，您可以重複使用連結。例如，您可以使用一個連線，查詢位於同一個 Cloud SQL 執行個體中的多個資料庫。

選取下列其中一個選項，建立 Cloud SQL 連線：

### 控制台

1. 前往「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中，點選「add 新增資料」。

   「Add data」(新增資料) 對話方塊隨即開啟。
4. 在「篩選依據」窗格的「資料來源類型」部分，選取「資料庫」。

   或者，您也可以在「Search for data sources」(搜尋資料來源) 欄位中輸入 `mysql`。
5. 在「精選資料來源」部分，點選「MySQL」。
6. 按一下「CloudSQL (MySQL): BigQuery Federation」解決方案資訊卡。
7. 在「外部資料來源」對話方塊，輸入下列資訊：

   * 在「連線類型」部分，選取來源類型，例如「MySQL」或「PostgreSQL」。
   * 在「Connection ID」(連線 ID) 專區中輸入連線資源的 ID。可以使用英文字母、數字和底線，例如：`bq_sql_connection`。
   * 在「Data location」(資料位置) 部分，選取[與外部資料來源區域相容](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro?hl=zh-tw#supported_regions)的 BigQuery 位置 (或區域)。
   * (選用) 在「好記名稱」輸入使用者容易使用的連線名稱，例如 `My connection resource`。這可以是任何值，只要日後需修改時能輕鬆識別即可。
   * 選用：在「說明」部分，輸入這項連線資源的說明。
   * 選用：**加密**：如要使用[客戶自行管理的加密金鑰 (CMEK)](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption?hl=zh-tw) 加密憑證，請選取「客戶自行管理的加密金鑰 (CMEK)」，然後選取客戶自行管理的金鑰。否則，您的憑證會受到預設 Google-owned and Google-managed encryption key保護。
   * 如果連線類型選擇 Cloud SQL MySQL 或 Postgres，請在「Cloud SQL connection name」(Cloud SQL 連線名稱) 中輸入 [Cloud SQL 執行個體的全名](https://docs.cloud.google.com/sql/docs/mysql/instance-settings?hl=zh-tw#instance-id-2ndgen)，格式通常為 `project-id:location-id:instance-id`。您可以在要查詢的 [Cloud SQL 執行個體](https://console.cloud.google.com/sql/instances?hl=zh-tw)詳細資料頁面中找到執行個體 ID。
   * 在「Database name」(資料庫名稱) 中輸入資料庫名稱。
   * 在「Database username」(資料庫使用者名稱) 部分，輸入資料庫的使用者名稱。
   * 在「Database password」(資料庫密碼) 中，輸入資料庫密碼。

     + 選用：如要查看密碼，請按一下「顯示密碼」圖示 
       visibility\_off 。**注意：**如果相同的使用者憑證對外部資料來源中的其他資料庫有效，該使用者可以透過相同的連線資源查詢這些資料庫。
8. 點選「建立連線」。
9. 點選「前往連線」。
10. 在「連線資訊」窗格中，複製服務帳戶 ID，以便在後續步驟中使用。

### bq

輸入 `bq mk` 指令並提供連線旗標 `--connection`。還需加上以下旗標：

* `--connection_type`
* `--properties`
* `--connection_credential`
* `--project_id`
* `--location`

以下為選用旗標：

* `--display_name`：連線的易記名稱。
* `--description`：連線說明。
* `--kms_key_name`：客戶自行管理的加密金鑰。如果省略，憑證會受到預設 Google-owned and Google-managed encryption key保護。

`connection_id` 是選用參數，可做為指令的最後一個引數，用於內部儲存。如未提供連線 ID，系統會自動產生專屬 ID。`connection_id`可包含英文字母、數字和底線。

```
    bq mk --connection --display_name='friendly name' --connection_type=TYPE \
      --properties=PROPERTIES --connection_credential=CREDENTIALS \
      --project_id=PROJECT_ID --location=LOCATION \
      CONNECTION_ID
```

更改下列內容：

* `TYPE`：外部資料來源的類型。
* `PROPERTIES`：所建立連線的參數，採用 JSON 格式。例如：`--properties='{"param":"param_value"}'`。如要建立連線資源，您必須提供 `instanceID`、`database` 和 `type` 參數。
* `CREDENTIALS`：參數 `username` 和 `password`。
* `PROJECT_ID`：您的專案 ID。
* `LOCATION`：Cloud SQL 執行個體所在的區域，或對應的多區域。
* `CONNECTION_ID`：連線 ID。

舉例來說，下列指令會在 ID 為 `federation-test` 的專案中新建名為 my\_new\_connection (好記名稱：「My new connection」) 的連線資源。

```
bq mk --connection --display_name='friendly name' --connection_type='CLOUD_SQL' \
  --properties='{"instanceId":"federation-test:us-central1:mytestsql","database":"mydatabase","type":"MYSQL"}' \
  --connection_credential='{"username":"myusername", "password":"mypassword"}' \
  --project_id=federation-test --location=us my_connection_id
```

### API

在 BigQuery Connection API 中，您可以在 `ConnectionService` 內叫用 `CreateConnection`，將連線例項化。詳情請參閱[用戶端程式庫頁面](https://docs.cloud.google.com/bigquery/docs/reference/bigqueryconnection?hl=zh-tw)。

### Java

在試用這個範例之前，請先按照「[使用用戶端程式庫的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries?hl=zh-tw)」中的 Java 設定操作說明進行操作。詳情請參閱 [BigQuery Java API 參考文件](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

```
import com.google.cloud.bigquery.connection.v1.CloudSqlCredential;
import com.google.cloud.bigquery.connection.v1.CloudSqlProperties;
import com.google.cloud.bigquery.connection.v1.Connection;
import com.google.cloud.bigquery.connection.v1.CreateConnectionRequest;
import com.google.cloud.bigquery.connection.v1.LocationName;
import com.google.cloud.bigqueryconnection.v1.ConnectionServiceClient;
import java.io.IOException;

// Sample to create a connection with cloud MySql database
public class CreateConnection {

  public static void main(String[] args) throws IOException {
    // TODO(developer): Replace these variables before running the sample.
    String projectId = "MY_PROJECT_ID";
    String location = "MY_LOCATION";
    String connectionId = "MY_CONNECTION_ID";
    String database = "MY_DATABASE";
    String instance = "MY_INSTANCE";
    String instanceLocation = "MY_INSTANCE_LOCATION";
    String username = "MY_USERNAME";
    String password = "MY_PASSWORD";
    String instanceId = String.format("%s:%s:%s", projectId, instanceLocation, instance);
    CloudSqlCredential cloudSqlCredential =
        CloudSqlCredential.newBuilder().setUsername(username).setPassword(password).build();
    CloudSqlProperties cloudSqlProperties =
        CloudSqlProperties.newBuilder()
            .setType(CloudSqlProperties.DatabaseType.MYSQL)
            .setDatabase(database)
            .setInstanceId(instanceId)
            .setCredential(cloudSqlCredential)
            .build();
    Connection connection = Connection.newBuilder().setCloudSql(cloudSqlProperties).build();
    createConnection(projectId, location, connectionId, connection);
  }

  static void createConnection(
      String projectId, String location, String connectionId, Connection connection)
      throws IOException {
    try (ConnectionServiceClient client = ConnectionServiceClient.create()) {
      LocationName parent = LocationName.of(projectId, location);
      CreateConnectionRequest request =
          CreateConnectionRequest.newBuilder()
              .setParent(parent.toString())
              .setConnection(connection)
              .setConnectionId(connectionId)
              .build();
      Connection response = client.createConnection(request);
      System.out.println("Connection created successfully :" + response.getName());
    }
  }
}
```

## 授予服務代理存取權

在專案中建立第一個 Cloud SQL 連線時，系統會自動建立[服務代理](https://docs.cloud.google.com/iam/docs/service-agents?hl=zh-tw)。服務代理的名稱為「BigQuery Connection Service Agent」(BigQuery 連線服務代理)。如要取得服務代理程式 ID，請[查看連線詳細資料](https://docs.cloud.google.com/bigquery/docs/working-with-connections?hl=zh-tw#view-connections)。服務代理 ID 的格式如下：

`service-PROJECT_NUMBER@gcp-sa-bigqueryconnection.iam.gserviceaccount.com`。

如要連線至 Cloud SQL，您必須為新連線授予 Cloud SQL 唯讀存取權，讓 BigQuery 能夠代使用者存取檔案。服務代理必須具備下列權限：

* `cloudsql.instances.connect`
* `cloudsql.instances.get`

您可以將 [Cloud SQL 用戶端 IAM 角色](https://docs.cloud.google.com/sql/docs/mysql/iam-roles?hl=zh-tw#roles) (`roles/cloudsql.client`) 授予與連線相關聯的服務代理，該角色已指派這些權限。如果服務代理已具備必要權限，您可以略過下列步驟。

### 控制台

1. 前往「IAM & Admin」(IAM 與管理) 頁面。

   [前往「IAM & Admin」(IAM 與管理) 頁面](https://console.cloud.google.com/project/_/iam-admin?hl=zh-tw)
2. 按一下person\_add「Grant Access」(授予存取權)。

   「Add principals」(新增主體) 對話方塊隨即開啟。
3. 在「New principals」(新增主體) 欄位中，輸入服務代理名稱「BigQuery Connection Service Agent」(BigQuery 連線服務代理)，或從[連線資訊](https://docs.cloud.google.com/bigquery/docs/working-with-connections?hl=zh-tw#view-connections)取得的服務代理 ID。
4. 在「Select a role」(選取角色) 欄位中，依序選取「Cloud SQL」和「Cloud SQL Client」(Cloud SQL 用戶端)。
5. 按一下「儲存」。

### gcloud

使用 [`gcloud projects add-iam-policy-binding`](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw#grant-single-role) 指令：

```
gcloud projects add-iam-policy-binding PROJECT_ID --member=serviceAccount:SERVICE_AGENT_ID --role=roles/cloudsql.client
```

提供以下這些值：

* `PROJECT_ID`： Google Cloud 專案 ID。
* `SERVICE_AGENT_ID`：從[連線資訊](https://docs.cloud.google.com/bigquery/docs/working-with-connections?hl=zh-tw#view-connections)取得的服務代理 ID。

**注意：**如要進一步瞭解如何授予及撤銷 IAM 角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw#view-access)」。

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
* 瞭解如何[查詢 Cloud SQL 資料](https://docs.cloud.google.com/bigquery/docs/cloud-sql-federated-queries?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-15 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-15 (世界標準時間)。"],[],[]]