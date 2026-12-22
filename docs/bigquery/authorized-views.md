Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 授權檢視表

在 BigQuery 中，授權檢視表和授權 materialized view 可讓您與特定使用者和群組 (主體) 共用資料集中的部分資料，主體可以查看共用資料並執行查詢，但無法直接存取來源資料集。

## 檢視類型

邏輯檢視表是 BigQuery 的預設檢視表類型，而 materialized view 是預先運算的檢視表，會定期快取查詢結果，提高效能和效率。

邏輯檢視表的授權檢視表稱為授權檢視表，但 materialized view 的授權檢視表稱為「授權 materialized view」。

如果邏輯檢視表仰賴[大型或運算成本高昂的查詢](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro?hl=zh-tw#use_cases)，則可改為建立 materialized view。如要瞭解邏輯檢視表和 materialized view 的用途，請參閱「[邏輯檢視表和 materialized view 總覽](https://docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview?hl=zh-tw)」。

## 建立授權檢視表的大致步驟

如要建立及共用 view，請參閱下列概略步驟。授權邏輯 view 和授權 materialized view 的步驟相同。

**注意：**您也可以[共用資料集中的所有檢視表](#share-all-views)。

* 建立資料集，以便加入來源資料。
* 執行查詢，將資料載入來源資料集的目的地資料表。
* 建立資料集，以便加入授權檢視表。
* 透過 SQL 查詢建立授權檢視表，限制資料分析師可在查詢結果中查看的資料欄。
* 授予資料分析師執行查詢工作的權限。
* 將包含授權檢視表的資料集存取權授予資料分析師。
* 將來源資料集的檢視權限授予授權檢視表。

## 替代方案

雖然授權檢視表具有彈性和擴充性，但下列其中一種方法可能更適合您的用途：

* 設定資料表的資料列層級政策。
* 在資料表設定資料欄層級政策。
* 將資料儲存在獨立資料表中。
* 共用資料集中的所有檢視表 (授權資料集)。

### 使用資料列層級或資料欄層級安全性，或分隔資料表

資料管理員可以對資料表設定資料列層級存取權政策，或建立獨立資料表來存放機密資料，藉此限制使用者查看該資料。將資料儲存在獨立資料表中，可隔離資料，並移除查看資料表中有多少資料列的功能。

此外，資料管理員可以建立及套用政策標記，限制使用者查看資料表資料欄的能力。

將資料儲存在獨立資料表是最安全，但彈性最低的方法。設定資料列層級政策既靈活又安全，而共用授權檢視表則兼具靈活性和最佳效能。

如要詳細比較這些方法，請參閱下列資源：

* [授權檢視表、資料列層級安全性和獨立資料表的比較](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw#comparison_of_authorized_views_row-level_security_and_separate_tables)
* [資料列層級安全性簡介](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw)
* [資料列層級安全性的用途範例](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw#example_use_cases)
* [資料欄層級存取控管機制簡介](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)

### 共用資料集中的所有檢視表

如要授予一組檢視表檢視權限，讓其存取資料集，而不必授權個別檢視表，可以將檢視表分組到資料集，然後授予包含檢視表的資料集存取權，讓其存取包含資料的資料集。

接著，您可以視需要將包含檢視表群組的資料集存取權，或資料集中個別檢視表的存取權，授予主體。可存取其他資料集的資料集稱為「授權資料集」。授權其他資料集存取其資料的資料集，稱為「共用資料集」。

資料集的存取控制清單最多可有 2,500 項授權資源，包括[授權檢視表](https://docs.cloud.google.com/bigquery/docs/authorized-views?hl=zh-tw)、[授權資料集](https://docs.cloud.google.com/bigquery/docs/authorized-datasets?hl=zh-tw)和[授權函式](https://docs.cloud.google.com/bigquery/docs/authorized-functions?hl=zh-tw)。
如果授權檢視表數量過多而超過這項限制，建議您將檢視表分組為授權資料集。
最佳做法是在設計新的 BigQuery 架構 (尤其是多租戶架構) 時，將相關檢視表分組到授權資料集。

詳情請參閱「[授權資料集](https://docs.cloud.google.com/bigquery/docs/authorized-datasets?hl=zh-tw)」和「[授權資料集](https://docs.cloud.google.com/bigquery/docs/authorized-datasets?hl=zh-tw#authorize_a_dataset)」。

## 限制

* 在其他資料集中建立授權檢視表或授權 materialized view 時，來源資料集和授權檢視表資料集必須位於相同的區域[位置](https://docs.cloud.google.com/bigquery/docs/locations?hl=zh-tw)。
* 刪除授權檢視表後，系統最多可能需要 24 小時，才會將該檢視表從清單中移除。在這段期間，您無法存取授權檢視表，但已刪除的授權檢視表可能會顯示在檢視表清單中，並計入[授權檢視表限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#dataset_limits)。如果新的授權檢視表會超過上限，這項限制可防止建立額外的授權檢視表。
* 您無法在次要副本中建立授權檢視表。詳情請參閱「[資料集複製中的資源行為](https://docs.cloud.google.com/bigquery/docs/data-replication?hl=zh-tw#resource-behavior)」。

## 事前準備

[授予 Identity and Access Management (IAM) 角色](#required_permissions)，讓使用者具備必要權限，可查詢您共用的授權檢視表或授權 materialized view。

### 授權檢視表和 VPC Service Controls

在 VPC Service Controls perimeter 使用授權 view 時，輸入和輸出規則必須允許主體存取包含 view 的專案，以及包含 view 存取來源資料的其他專案。

舉例來說，在下圖中，專案 R 中的呼叫端存取專案 A 中的授權檢視表，其來源資料表位於專案 B。在這種情況下，VPC Service Controls 輸入和輸出規則必須允許專案 R 中的呼叫端使用 BigQuery 服務存取專案 A 和專案 B。

#### 存取 VPC Service Controls 的必要權限

主體不需要來源資料專案的 Identity and Access Management 權限，但輸入規則必須允許存取包含來源資料表的來源專案中的 BigQuery 服務，以及包含檢視表的專案。

如要瞭解必要角色和權限，請參閱「[專案和資料集的使用者權限](https://docs.cloud.google.com/bigquery/docs/authorized-views?hl=zh-tw#user_permissions_on_the_project_and_dataset_for_the_view)」。

#### 輸入和輸出規則

下列 VPC Service Controls 輸入和輸出規則範例，可讓 BigQuery API 存取來源和檢視表專案。

* 如要進一步瞭解如何設定輸入和輸出規則，請參閱「[設定輸入和輸出政策](https://docs.cloud.google.com/vpc-service-controls/docs/configuring-ingress-egress-policies?hl=zh-tw)」。
* 如要瞭解如何設定 BigQuery 的輸入和輸出規則，請參閱「[VPC Service Controls 支援的產品：BigQuery](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products?hl=zh-tw#table_bigquery)」。

舉例來說，如果您在 `PROJECT_A` (檢視表) 中建立檢視表，用於存取 `PROJECT_B` (來源) 中的資料，則需要為 `PROJECT_B` 設定下列一組輸入規則，並為 `PROJECT_A` 設定另一組輸入規則：

```
- ingressFrom:
    identityType: caller_r
    sources:
    - resource:
      - projects/project_r
  ingressTo:
    operations:
    - serviceName: bigquery.googleapis.com
      methodSelectors:
      - method: *
    resources:
    - projects/project_b
  title: Ingress rules for the source project
```

下列 YAML 檔案顯示 `PROJECT_B` (來源) 的輸出規則集。您也需要為 `PROJECT_A` (檢視) 設定一組輸出規則：

```
- egressTo:
    operations:
    - serviceName: bigquery.googleapis.com
      methodSelectors:
      - method: *
    resources:
    - projects/project_b
  egressFrom:
    identityType: caller_r
    sources:
    - resource:
      - projects/project_r
  title: Egress rules for the source project
```

### 必要的角色

如要建立、授權或更新授權檢視表的 SQL 查詢，您必須具備檢視表所在資料集和來源資料所在資料集的權限。

您也必須授予主體角色，讓他們有權查詢授權檢視表。

#### 包含檢視表的資料集權限

在 BigQuery 中，檢視表會視為資料表資源，因此建立檢視表所需的權限與建立資料表相同。您也必須具備權限，才能查詢檢視表 SQL 查詢參照的任何資料表。

* 如要建立資料集，您必須具備專案的 `bigquery.datasets.create` IAM 權限。
* 如要建立檢視表，您必須具備資料集的 `bigquery.tables.create` IAM 權限。預先定義的 [BigQuery 資料編輯者角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.dataEditor) (`roles/bigquery.dataEditor`) 包含建立檢視表所需的權限。
* 如要建立檢視表來查詢您無權存取的資料表，您必須具備該資料表的 `bigquery.tables.getData` 權限。

如要進一步瞭解 BigQuery 的 IAM 角色和權限，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

如要更新現有的授權檢視表，您必須具備下列權限：

* 檢視畫面上的`bigquery.tables.update`。
* 使用 Google Cloud 控制台、`tables.patch` API 方法或 `bq update` 指令時，對檢視表執行`bigquery.tables.get`。
* 使用 `CREATE OR REPLACE VIEW` 陳述式時，對包含檢視表的資料集執行 `bigquery.tables.create`。

#### 含有來源資料的資料集權限

授權檢視表後，檢視表就會具備來源資料集的讀取權限。更新授權檢視表的 SQL 查詢時，您必須具備查詢直接參照的每個資料集的更新權限，例如包含參照資料表、檢視表、常式或模型的資料集，且這些資料集會個別授權檢視表。

每個適用來源資料集所需的權限，取決於是否啟用[資料集層級存取控管](https://docs.cloud.google.com/bigquery/docs/dataset-access-control?hl=zh-tw)的 `enable_fine_grained_dataset_acls_option` 設定：

* **預設設定，`enable_fine_grained_dataset_acls_option` 停用：**
  + 如要授權檢視表，則需要 `bigquery.datasets.update` 和 `bigquery.datasets.get` 權限。在 Google Cloud 控制台中，您也需要 `bigquery.datasets.getIamPolicy` 權限。如果透過 `datasetView=ACL` 呼叫 `datasets.get` API 方法，或執行 `bq show --dataset_view=ACL` 指令，擷取不含資料集中繼資料的存取清單，則需要 `bigquery.datasets.getIamPolicy` 權限，而非 `bigquery.datasets.get`。
  + 如要更新授權檢視表的 SQL 查詢：查詢直接參照且個別授權檢視表的每個資料集，都必須具備 `bigquery.datasets.update` 權限。
* **啟用 `enable_fine_grained_dataset_acls_option` 的精細存取控管機制：**
  + 如要授權檢視表，必須具備 `bigquery.datasets.setIamPolicy` 和 `bigquery.datasets.update` 權限，才能更新資料集，以及 `bigquery.datasets.getIamPolicy` 和 `bigquery.datasets.get` 權限，才能讀取資料集。如果您透過 `updateMode=UPDATE_ACL` 呼叫 `datasets.patch` API 方法，或執行 `bq update --update_mode=UPDATE_ACL` 指令，在沒有資料集中繼資料的情況下更新存取清單，則不需要 `bigquery.datasets.update` 權限。如果使用 `datasetView=ACL` 或 `--dataset_view=ACL` 擷取不含資料集中繼資料的存取清單，則不需要 `bigquery.datasets.get` 權限。
  + 如要更新授權檢視表的 SQL 查詢，請使用 `bigquery.datasets.setIamPolicy` 權限，而非 `bigquery.datasets.update` 權限。這項權限適用於查詢直接參照且個別授權檢視表的每個資料集。

下列資料集類型適用不同的來源資料集權限：

* **由 Knowledge Catalog 管理的資料集：**即使停用 `enable_fine_grained_dataset_acls_option` 設定，也需要 `bigquery.datasets.setIamPolicy` 權限才能授權檢視表，且需要 `bigquery.datasets.setIamPolicy` 權限 (而非 `bigquery.datasets.update`) 才能更新已授權檢視表的 SQL 查詢。
* **BigLake 命名空間資料集：**授權檢視表需要 `biglake.namespaces.getIamPolicy` 和 `biglake.namespaces.setIamPolicy` 權限，更新授權檢視表的 SQL 查詢則需要 `biglake.namespaces.setIamPolicy` 權限，而非 `bigquery.datasets.*` 權限。

建立或更新授權檢視表的 SQL 查詢時，您也需要查詢參照的任何資源權限，例如 `bigquery.tables.getData` 和 `bigquery.routines.get`。

如果只更新授權檢視表中的非 SQL 中繼資料 (例如說明或標籤)，則不需要來源資料集的 `bigquery.datasets.update` 或 `setIamPolicy` 權限。

**注意：**如果檢視表僅透過[授權資料集](https://docs.cloud.google.com/bigquery/docs/authorized-datasets?hl=zh-tw#create_or_update_view)取得授權，則在建立或更新其 SQL 查詢時，不需要來源資料集的 `bigquery.datasets.update` 或 `setIamPolicy` 權限。不過，如果已授權資料集中的檢視表也單獨列為來源資料集中的已授權檢視表，則更新其 SQL 查詢仍需要該資料集的 `bigquery.datasets.update` 或適用的 `setIamPolicy` 權限。

如要瞭解更新資料集所需的其他權限，請參閱「[必要權限](https://docs.cloud.google.com/bigquery/docs/updating-datasets?hl=zh-tw#required_permissions)」。

#### 檢視表所在專案和資料集的使用者權限

如要與使用者或群組共用授權檢視表，您必須將下列 IAM 角色授予使用者或群組：

* 在執行查詢工作的專案 (計費或執行專案) 中，具備 [BigQuery 工作使用者角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.jobUser) (`roles/bigquery.jobUser`) 或 [BigQuery 使用者角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.user) (`roles/bigquery.user`)。這些角色包含 `bigquery.jobs.create` 權限，可對檢視表執行查詢工作。

  無論檢視表託管於何處，您只需要在要執行工作的專案中，具備 BigQuery 工作使用者角色 (`roles/bigquery.jobUser`) 即可。
* 在包含授權檢視表的資料集上，具備 [BigQuery 資料檢視者角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.dataViewer) (`roles/bigquery.dataViewer`)。這個角色包含 `bigquery.tables.getData` 權限，這是查詢檢視表所需的權限。

  如果使用者從其他專案查詢授權檢視表，則不需要在託管檢視表的專案中具備 BigQuery 工作使用者角色 (`roles/bigquery.jobUser`)。他們需要具備包含檢視表的資料集的 BigQuery 資料檢視者角色 (`roles/bigquery.dataViewer`)，以及執行查詢的專案的 BigQuery 工作使用者角色 (`roles/bigquery.jobUser`)。

## 使用授權檢視表

以下各節說明如何使用授權檢視表和授權 materialized view。

### 建立授權檢視表

如要建立授權檢視表，請選擇下列其中一個選項。如需授權、共用及刪除授權檢視表的完整步驟，請參閱「[建立授權檢視表](https://docs.cloud.google.com/bigquery/docs/create-authorized-views?hl=zh-tw)」教學課程。

### 控制台

1. 前往「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中，輸入要用來建立授權檢視表的查詢。
3. 依序點選「檔案」>「儲存」>「儲存檢視畫面」。
4. 在「Save view」(儲存檢視畫面) 對話方塊中，執行下列操作：

   1. 在「專案」部分，輸入要儲存檢視表的專案。
   2. 在「Dataset」(資料集) 部分，輸入要儲存檢視表的資料集。這個資料集必須與來源查詢中使用的資料集不同。
   3. 在「Table」(資料表) 中，輸入檢視表名稱。
   4. 按一下「儲存」。
5. 將[必要權限](#user_permissions_on_the_project_and_dataset_for_the_view)授予可使用授權檢視表的使用者。
6. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
7. 在「Explorer」窗格中展開專案，然後按一下「Datasets」(資料集)。
8. 在「Datasets」(資料集) 頁面，點選來源查詢中使用的資料集。
9. 在詳細資料窗格中，依序點選「person\_add
   **共用」>「授權檢視表」**。
10. 在「Authorized views」(授權檢視表) 窗格的「Authorized View」(授權檢視表) 欄位中，輸入檢視表的完整名稱，格式為 PROJECT\_ID.DATASET\_ID.VIEW\_NAME。
11. 按一下「新增授權」。

### Terraform

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。詳情請參閱「[設定用戶端程式庫的驗證機制](https://docs.cloud.google.com/bigquery/docs/authentication?hl=zh-tw#client-libs)」。

**注意：**如要使用 Terraform 建立 BigQuery 物件，必須啟用 [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest?hl=zh-tw)。

```
# Creates an authorized view.

# Create a dataset to contain the view.
resource "google_bigquery_dataset" "view_dataset" {
  dataset_id  = "view_dataset"
  description = "Dataset that contains the view"
  location    = "us-west1"
}

# Create the view to authorize.
resource "google_bigquery_table" "movie_view" {
  project     = google_bigquery_dataset.view_dataset.project
  dataset_id  = google_bigquery_dataset.view_dataset.dataset_id
  table_id    = "movie_view"
  description = "View to authorize"

  view {
    query          = "SELECT item_id, avg(rating) FROM `movie_project.movie_dataset.movie_ratings` GROUP BY item_id ORDER BY item_id;"
    use_legacy_sql = false
  }
}


# Authorize the view to access the dataset
# that the query data originates from.
resource "google_bigquery_dataset_access" "view_authorization" {
  project    = "movie_project"
  dataset_id = "movie_dataset"

  view {
    project_id = google_bigquery_table.movie_view.project
    dataset_id = google_bigquery_table.movie_view.dataset_id
    table_id   = google_bigquery_table.movie_view.table_id
  }
}

# Specify the IAM policy for principals that can access
# the authorized view. These users should already
# have the roles/bigqueryUser role at the project level.
data "google_iam_policy" "principals_policy" {
  binding {
    role = "roles/bigquery.dataViewer"
    members = [
      "group:example-group@example.com",
    ]
  }
}

# Set the IAM policy on the authorized  view.
resource "google_bigquery_table_iam_policy" "authorized_view_policy" {
  project     = google_bigquery_table.movie_view.project
  dataset_id  = google_bigquery_table.movie_view.dataset_id
  table_id    = google_bigquery_table.movie_view.table_id
  policy_data = data.google_iam_policy.principals_policy.policy_data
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
2. 如果您正在按照教學課程操作，可以複製每個章節或步驟中的程式碼範例。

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
3. [開啟 Google Cloud 專案](https://console.cloud.google.com/?hl=zh-tw)即可查看結果。在 Google Cloud 控制台的使用者介面中，前往資源頁面，確認 Terraform 已建立或更新資源。

**注意：**Terraform 範例通常會假設 Google Cloud 專案已啟用必要的 API。

### 更新授權檢視表

如要更新授權檢視表，請使用與標準檢視表相同的方法，例如 `CREATE OR REPLACE VIEW` 陳述式、 Google Cloud 控制台、`bq update --view` 指令或 `tables.patch` API 方法。BigQuery 不會針對授權檢視表使用個別的 SQL 語法或 API 方法。如需逐步說明，請參閱「[更新檢視表的 SQL 查詢](https://docs.cloud.google.com/bigquery/docs/managing-views?hl=zh-tw#update-sql)」。

就地更新授權檢視表會保留現有授權：

* 如要更新授權檢視表的 SQL 查詢，您必須具備檢視表的權限，以及個別授權檢視表的每個直接參照來源資料集權限。詳情請參閱「[必要的角色](#required_permissions)」。
* 如果更新後的 SQL 查詢參照了新來源資料集中的資源，而該資料集尚未授權檢視表或其資料集，請在該來源資料集上授權檢視表，讓無法直接存取來源資料的主體可以查詢檢視表。
* 如果只更新非 SQL 選項 (例如使用 `ALTER VIEW SET OPTIONS` 陳述式更新說明、到期時間或標籤)，則不需要來源資料集的權限。

### 管理授權檢視表的使用者或群組

授權檢視表後，您可以對資料集、資料表或檢視表完成下列工作，以維持檢視表的存取權：

* 查看存取權政策。
* 授予存取權。
* 撤銷存取權。
* 拒絕存取。

詳情請參閱「[使用 IAM 控管資源存取權](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)」。

### 移除檢視表的授權

**注意：**如果您移除 VPC Service Controls 範圍內檢視表的授權，查詢可能會開始失敗，並顯示 VPC Service Controls 錯誤。詳情請參閱「[撤銷授權和 VPC Service Controls](#revoked-authorization-vpcsc)」。如果移除檢視表，請等待 24 小時再重複使用檢視表名稱，或使用不重複的名稱。如要進一步瞭解如何移除檢視表，請參閱「[配額與限制](#quotas_and_limits)」。

如要移除檢視畫面的授權，請選取下列其中一個選項：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案，然後按一下「Datasets」(資料集)。
4. 在「Datasets」(資料集) 頁面，按一下來源資料集。
5. 在詳細資料窗格中，依序點選「person\_add
   **共用」>「授權檢視表」**。
6. 在「Authorized views」(授權檢視表) 窗格中，按一下要移除的檢視表旁的 delete「Remove authorization」(移除授權)。
7. 按一下 [關閉]。

### bq

如要移除檢視表的授權，請使用 `bq rm` 指令。輸入要移除授權的檢視表 `table_id`。

```
    bq rm \
    project_id:dataset:table_id
```

### API

呼叫 [`tables.delete`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete?hl=zh-tw) 方法，並使用 `projectID`、`datasetID` 和 `tableID` 屬性，移除資料集的授權檢視表。詳情請參閱「[資料表](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables?hl=zh-tw)」。

### 撤銷授權和 VPC Service Controls

當授權檢視表跨 VPC Service Controls 範圍存取來源資料集中的資料時，查詢檢視表會略過對基礎資料表的標準 VPC Service Controls 檢查。

如果您撤銷或移除來源資料集的檢視表授權，BigQuery 會改用標準授權檢查，並直接查詢來源專案中的基礎資料表。如果這些基礎資料表跨越 VPC Service Controls perimeter 邊界，且沒有明確的輸出規則允許直接存取資料表，VPC Service Controls 就會封鎖查詢，並傳回輸入或輸出違規錯誤。

當您還原來源資料集上檢視表的授權時，BigQuery 會再次略過直接基礎資料表檢查，並解決 VPC Service Controls 錯誤。

## 配額與限制

* 授權檢視表受資料集限制。詳情請參閱「[資料集限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw#dataset_limits)」。
* 移除授權檢視表後，系統最多可能需要 24 小時，才會移除所有參照該檢視表的項目。為避免發生錯誤，請等待 24 小時再重複使用已移除檢視表的名稱，或為檢視表建立不重複的名稱。

## 進階主題

以下各節說明使用授權檢視表的進階方法。

### 結合資料列層級安全防護機制與授權檢視表

邏輯檢視表或 materialized view 中顯示的資料，會根據基礎來源資料表的資料列層級存取權政策進行篩選。

如要進一步瞭解資料列層級安全性與 materialized view 的互動方式，請參閱「[搭配使用資料列層級安全性與其他 BigQuery 功能](https://docs.cloud.google.com/bigquery/docs/using-row-level-security-with-features?hl=zh-tw#logical_materialized_and_authorized_views)」。

### 結合資料欄層級安全防護機制與授權檢視表

資料欄層級安全性對檢視表的影響，與檢視表是否為授權檢視表無關。

如要進一步瞭解權限的套用方式，請參閱[查詢檢視表](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw#views)，瞭解資料欄層級安全性。

### 使用 SECURE\_CONTEXT 動態篩選資料列

在多租戶架構中，如果無法為每位使用者或租戶建立獨立的授權檢視表，可信任的後端應用程式或中介層服務 (例如驗證使用者並使用共用服務帳戶查詢 BigQuery 的應用程式伺服器)，可以在 [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query?hl=zh-tw) 要求的 `secureContext.secureParameterEntries` 欄位中，或在 [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert?hl=zh-tw) 要求的 `configuration.query.secureContext.secureParameterEntries` 中，傳遞已驗證的個別要求屬性。接著，授權邏輯檢視表可以呼叫 [`SECURE_CONTEXT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions?hl=zh-tw#secure_context) ([預先發布版](https://cloud.google.com/products?hl=zh-tw#product-launch-stages))，動態篩選資料列。

只允許受信任的後端應用程式或中介層服務，在驗證呼叫端後設定 `secureContext` 參數。請勿讓不受信任的用戶端或 AI 代理直接設定 `secureContext`。只要查詢能存取邏輯檢視表，就能呼叫 `SECURE_CONTEXT` 並傳回參數值，包括後端服務帳戶可讀取的其他專案檢視表。如果後端執行不受信任或 AI 生成的 SQL，請套用下列控制項：

* 在中介軟體中強制執行管理員編寫的檢視表許可清單，而非僅依賴 AI 提示指令。請使用查詢範本或語意層，或在執行查詢前，透過[模擬測試](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#dry-run)檢查 `statistics.query.referencedLogicalViews` (以及基礎資料表的 `statistics.query.referencedTables`)，或剖析 SQL 抽象語法樹 (AST)。
* 使用 VPC Service Controls 範圍和 IAM [主體存取邊界 (PAB) 政策](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies?hl=zh-tw)，防止後端服務帳戶讀取不受信任外部專案中的檢視表。
* 請勿將 `bigquery.tables.create` 或 `bigquery.tables.update` 權限授予不受信任的主體，用於後端服務帳戶可讀取的任何資料集。請勿透過自訂角色或使用預先定義的角色 (例如 BigQuery 資料編輯者 (`roles/bigquery.dataEditor`)) 授予這些權限。

如要瞭解參數限制、工作中繼資料遮蓋、稽核記錄和安全性最佳做法，請參閱「[`SECURE_CONTEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions?hl=zh-tw#secure_context)」。

### 使用 BigQuery sharing 搭配授權檢視表

BigQuery sharing (舊稱 Analytics Hub) 是資料交換平台，具備下列功能：

* 可讓您跨組織大規模分享資料和洞察資訊。
* 採用完善的安全性和隱私權架構。
* 支援將 BigQuery 資料集 (稱為*共用資料集*) 及其相關聯的授權檢視表和授權資料集，發布給一組訂閱者。

*連結資料集*是唯讀 BigQuery 資料集，做為共用資料集的指標或參照。訂閱共用*資訊*後，系統會在您的專案中建立連結的資料集，而非資料集的副本，因此訂閱者可以讀取資料，但無法新增或更新其中的物件。

[不支援](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction?hl=zh-tw#limitations)參照連結資料集中資料表的 materialized view。

詳情請參閱「[共用簡介](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction?hl=zh-tw)」。

## 後續步驟

* 如需建立授權檢視表的教學課程，請參閱「[建立授權檢視表](https://docs.cloud.google.com/bigquery/docs/create-authorized-views?hl=zh-tw)」。
* 如要建立邏輯檢視表，請參閱「[建立邏輯檢視表](https://docs.cloud.google.com/bigquery/docs/views?hl=zh-tw)」。
* 如要建立支援其他存取控管類型的 materialized view，請參閱「[建立 materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-create?hl=zh-tw#access_control)」。
* 如要取得檢視表中繼資料，請參閱「[取得檢視表相關資訊](https://docs.cloud.google.com/bigquery/docs/view-metadata?hl=zh-tw)」。
* 如要管理檢視畫面，請參閱「[管理檢視畫面](https://docs.cloud.google.com/bigquery/docs/managing-views?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-22 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-22 (世界標準時間)。"],[],[]]