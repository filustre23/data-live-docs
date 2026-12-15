Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 安排筆記本執行時間

本文說明如何排定及部署 [BigQuery 中的 Colab Enterprise 筆記本](https://docs.cloud.google.com/bigquery/docs/programmatic-analysis?hl=zh-tw)，自動執行各項工作。舉例來說，您可以指定時間和頻率執行筆記本，自動訓練機器學習模型、呼叫外部 API，或執行 BigQuery DataFrames 程式碼。

您對筆記本所做的變更會自動儲存，但只有您和[有權存取筆記本](https://docs.cloud.google.com/bigquery/docs/manage-notebooks?hl=zh-tw#grant_access_to_notebooks)的使用者才能看到。如要使用新版筆記本更新排程，請[部署筆記本](#deploy)。部署筆記本後，系統會以目前的筆記本版本更新排程。排程會執行最新部署的筆記本版本。

每個筆記本排程都會使用您的 Google 帳戶使用者憑證，或您在設定排程時選取的[自訂服務帳戶](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#about-service-accounts)執行。

筆記本是由 [Dataform](https://docs.cloud.google.com/dataform/docs/overview?hl=zh-tw) 提供的程式碼資產。不過，Dataform 不會顯示筆記本。Dataform 會將排定的筆記本執行作業輸出內容，寫入建立排程時選取的 [Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/buckets?hl=zh-tw)。

Notebook 排程會使用[標準 E2 執行階段](https://docs.cloud.google.com/colab/docs/runtimes?hl=zh-tw)。Colab Enterprise 執行階段會產生費用。執行階段處理費用會依據 E2 機型計算。如要瞭解標準 E2 執行階段的定價，請參閱「[Colab Enterprise 定價](https://cloud.google.com/colab/pricing?hl=zh-tw)」。

## 事前準備

開始之前，請先[建立筆記本](https://docs.cloud.google.com/bigquery/docs/create-notebooks?hl=zh-tw)。

### 啟用筆記本排程功能

如要排定筆記本執行時間，您必須將下列角色授予要用於筆記本排程的自訂服務帳戶：

[Notebook 執行工具使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform?hl=zh-tw#aiplatform.notebookExecutorUser) (`roles/aiplatform.notebookExecutorUser`)
:   按照「[授予專案的單一角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw#grant-single-role)」一節的說明，將 Notebook 執行者使用者角色授予所選專案的服務帳戶。

[儲存空間管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.admin) (`roles/storage.admin`)
:   按照「[將主體新增至 bucket 層級政策](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions?hl=zh-tw#bucket-add)」一文的指示，將服務帳戶新增為主體，並指派給要用來儲存排定 Notebook 執行作業輸出的 Cloud Storage bucket，然後將 Storage 管理員角色授予這個主體。

[服務帳戶使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`)
:   按照[這篇文章](https://docs.cloud.google.com/iam/docs/manage-access-service-accounts?hl=zh-tw#grant-single-role)的指示，將單一角色授予服務帳戶，將服務帳戶新增為自身的主體。換句話說，請將服務帳戶新增為同一服務帳戶的主體。接著，將「服務帳戶使用者」角色授予這個主體。

此外，您必須將下列角色授予預設 Dataform 服務代理：

[服務帳戶權杖建立者](https://docs.cloud.google.com/iam/docs/service-account-permissions?hl=zh-tw#token-creator-role) (`roles/iam.serviceAccountTokenCreator`)
:   按照[將權杖建立權限授予自訂 Dataform 服務帳戶](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#grant-token-creation-access)一文的說明，將預設 Dataform 服務代理新增為服務帳戶的主體，並將「服務帳戶權杖建立者」角色授予這個主體。

[服務帳戶使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`)
:   按照「[使用 Google Cloud 控制台授予或撤銷多個 IAM 角色](https://docs.cloud.google.com/iam/docs/manage-access-service-accounts?hl=zh-tw#multiple-roles-console)」一文的指示，將「服務帳戶使用者」角色授予自訂服務帳戶的預設 Dataform 服務代理。

如要進一步瞭解 Dataform 中的服務帳戶，請參閱「[關於 Dataform 中的服務帳戶](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#about-service-accounts)」。

### VPC Service Controls 需求

如果您使用 VPC Service Controls 保護筆記本，請注意，排定的執行作業是由 Dataform 提供。為排定的執行作業設定 VPC Service Controls 時，請務必符合下列規定：

* 您必須設定 [`dataform.restrictGitRemotes` 組織政策服務](https://docs.cloud.google.com/dataform/docs/restrict-git-remotes?hl=zh-tw)。
* Dataform 和 BigQuery 必須受相同的 VPC Service Controls service perimeter 限制。
* 如要允許使用者在排定或手動觸發執行作業時，使用 Google 帳戶的使用者憑證進行驗證，您必須將他們的使用者身分新增至輸入規則。詳情請參閱「[更新 service perimeter 的輸入和輸出政策](https://docs.cloud.google.com/vpc-service-controls/docs/configuring-ingress-egress-policies?hl=zh-tw#updating)」和「[輸入規則參考資料](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules?hl=zh-tw#ingress-rules-reference)」。

如需詳細設定步驟和安全性考量，請參閱「[設定 Dataform 的 VPC Service Controls](https://docs.cloud.google.com/dataform/docs/vpc-service-controls?hl=zh-tw)」。

### 必要的角色

如要建立筆記本排程，您必須具備下列角色：

* [Dataform 管理員](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#dataform.admin) (`roles/dataform.admin`)
* [BigQuery 讀取工作階段使用者](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.readSessionUser) (`roles/bigquery.readSessionUser`) 或 [BigQuery Studio 使用者](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.studioUser) (`roles/bigquery.studioUser`)
* [筆記本執行階段使用者](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform?hl=zh-tw#aiplatform.notebookRuntimeUser) (`roles/aiplatform.notebookRuntimeUser`)
* 自訂服務帳戶的[服務帳戶使用者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`)

如要在排定筆記本執行時間時使用筆記本執行階段範本，您必須具備[筆記本執行階段使用者 (`roles/aiplatform.notebookRuntimeUser`)](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform?hl=zh-tw#aiplatform.notebookRuntimeUser) 角色。

如要編輯及刪除 Notebook 排程，您必須具備 [Dataform 編輯者 (`roles/dataform.editor`)](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#dataform.editor) 角色。

如要查看筆記本排程，您必須具備 [Dataform 檢視者 (`roles/dataform.viewer`)](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#dataform.viewer) 角色。

如要提高排程安全性，請參閱「[實作強化排程權限](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#enhanced-scheduling-permissions)」。

如要進一步瞭解 BigQuery IAM，請參閱「[BigQuery IAM 角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

如要進一步瞭解 Dataform IAM，請參閱「[使用 IAM 控管存取權](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw)」。

## 建立排程

**提示：**您也可以使用「Pipelines & Connections」(管道和連線) 頁面，透過[簡化的 BigQuery 專屬工作流程](https://docs.cloud.google.com/bigquery/docs/pipeline-connection-page?hl=zh-tw)建立筆記本排程。

如要建立筆記本排程，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下要排定的筆記本名稱。您可以使用搜尋功能或篩選器找出筆記本。
5. 在「Notebook」工具列中，按一下「排程」。

   或者，依序點選「calendar\_month 排程」和「建立排程」。
6. 在「Schedule Notebook」(排定筆記本執行作業) 窗格的「Schedule name」(排程名稱) 欄位中，輸入排程名稱。
7. 在「Authentication」(驗證) 區段中，使用 Google 帳戶使用者憑證或服務帳戶，為筆記本授權。

   * 如要使用 Google 帳戶使用者憑證，請選取「Execute with my user credentials」(以我的使用者憑證執行)。
   * 如要使用服務帳戶，請選取「Execute with selected service account」(以所選服務帳戶執行)，然後選取服務帳戶。
8. 在「Notebook options」(筆記本選項) 區段的「Runtime template」(執行階段範本) 欄位中，選取 Colab 筆記本執行階段範本或預設執行階段規格。如要進一步瞭解如何建立 Colab 筆記本執行階段範本，請參閱「[建立執行階段範本](https://docs.cloud.google.com/colab/docs/create-runtime-template?hl=zh-tw)」。

   **注意：**筆記本執行階段範本必須與筆記本位於相同區域。**注意：**如果您沒有使用筆記本執行階段範本的[必要角色](#required_permissions)，仍可使用預設執行階段規格執行及排定筆記本。
9. 在「Cloud Storage bucket」欄位中，按一下「Browse」(瀏覽)，然後選取或建立 Cloud Storage bucket。

   所選服務帳戶必須具備所選 bucket 的 [Storage 管理員 (`roles/storage.admin`)](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.admin) IAM 角色。詳情請參閱「[啟用筆記本排程功能](#enable-scheduling)」。
10. 在「Schedule frequency」(排程頻率) 部分執行下列操作：

    1. 在「Repeats」(重複頻率) 選單中，選取排定執行筆記本的頻率。
    2. 在「At time」欄位中，輸入排定的 Notebook 執行時間。
    3. 在「Timezone」(時區) 選單中，選取排程的時區。
11. 按一下「建立排程」。如果驗證方式選取「Execute with my user credentials」(使用我的使用者憑證執行)，則必須[授權 Google 帳戶](#authorize-google-account)。

建立排程時，系統會自動部署筆記本的目前版本。如要使用新版筆記本更新排程，請[部署筆記本](#deploy)。

最新部署的筆記本版本會按照所選時間和頻率執行。

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下「建立」，然後從選單中選取「Notebook 排程」。
3. 在「Schedule notebook」(排定筆記本執行作業) 窗格的「Notebook」(筆記本) 欄位中，選取要排定的筆記本。
4. 在「Schedule name」(排程名稱) 欄位中，輸入排程名稱。
5. 在「Authentication」(驗證) 區段中，使用 Google 帳戶使用者憑證或服務帳戶，為筆記本授權。

   * 如要使用 Google 帳戶使用者憑證，請選取「Execute with my user credentials」(以我的使用者憑證執行)。
   * 如要使用服務帳戶，請選取「Execute with selected service account」(以所選服務帳戶執行)，然後選取服務帳戶。
6. 在「Notebook options」(筆記本選項) 區段的「Runtime template」(執行階段範本) 欄位中，選取 Colab 筆記本執行階段範本或預設執行階段規格。如要進一步瞭解如何建立 Colab 筆記本執行階段範本，請參閱「[建立執行階段範本](https://docs.cloud.google.com/colab/docs/create-runtime-template?hl=zh-tw)」。

   **注意：**筆記本執行階段範本必須與筆記本位於相同區域。**注意：**如果您沒有使用筆記本執行階段範本的[必要角色](#required_permissions)，仍可使用預設執行階段規格執行及排定筆記本。
7. 在「Cloud Storage bucket」欄位中，按一下「Browse」(瀏覽)，然後選取或建立 Cloud Storage bucket。

   所選服務帳戶必須具備所選 bucket 的 [Storage 管理員 (`roles/storage.admin`)](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.admin) IAM 角色。詳情請參閱「[啟用筆記本排程功能](#enable-scheduling)」。
8. 在「Schedule frequency」(排程頻率) 部分執行下列操作：

   1. 在「Repeats」(重複頻率) 選單中，選取排定執行筆記本的頻率。
   2. 在「At time」欄位中，輸入排定的 Notebook 執行時間。
   3. 在「Timezone」(時區) 選單中，選取排程的時區。
9. 按一下「建立排程」。如果驗證方式選取「Execute with my user credentials」(使用我的使用者憑證執行)，則必須[授權 Google 帳戶](#authorize-google-account)。

建立排程時，系統會自動部署筆記本的目前版本。如要使用新版筆記本更新排程，請[部署筆記本](#deploy)。

最新部署的筆記本版本會按照所選時間和頻率執行。

### 授權給您的 Google 帳戶

如要使用 [Google 帳戶](https://docs.cloud.google.com/iam/docs/principals-overview?hl=zh-tw#google-account)使用者憑證驗證資源，您必須手動授予權限，讓 BigQuery 管道取得 Google 帳戶的存取權杖，並代表您存取來源資料。您可以透過 OAuth 對話方塊介面手動授予核准。如果選取任何「Extended access options」，就必須授予這些服務的存取權，例如 Google 雲端硬碟或 Knowledge Catalog。

**注意：**使用 Google 帳戶的使用者憑證執行或排定 BigQuery 管道時，不支援情境感知存取權 (CAA) 政策，包括 IP、地理位置和裝置法規遵循政策，因為權杖要求源自 Google 基礎架構。除非 Dataform OAuth 用戶端 ID [不受政策限制](https://docs.cloud.google.com/dataform/docs/troubleshooting?hl=zh-tw#euc-permission-denied)，否則 CAA 政策會封鎖這些執行作業。

您只需要授予 BigQuery 管道權限一次。

如要撤銷已授予的權限，請按照下列步驟操作：

1. 前往 [Google 帳戶頁面](https://myaccount.google.com/?hl=zh-tw)。
2. 按一下「BigQuery Pipelines」。
3. 按一下 [移除存取權]。

**警告：**撤銷存取權限後，這個 Google 帳戶在所有區域擁有的管道將無法再執行。

如果新的 Google 帳戶擁有者從未建立過排程，則透過更新憑證變更筆記本排程擁有者時，也需要手動核准。

## 部署筆記本

部署筆記本後，系統會以目前版本的筆記本更新排程。排程會執行最新部署的筆記本版本。

如果您已為這個筆記本設定排程，BigQuery 會在您編輯筆記本時，提示您部署變更來更新排程。

如要部署筆記本，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 點選「Deploy」(部署)。

相應排程會更新為目前的筆記本版本。筆記本最新部署的版本會在排定時間執行。

## 手動執行已部署的筆記本

手動執行已部署至特定排程的筆記本時，BigQuery 會執行該筆記本一次，不受排程影響。

如要手動執行已部署的筆記本，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本排程的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Run」(執行)。

## 查看所有時間表

如要查看專案中的所有筆記本排程，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 選用：如要顯示其他資料欄，查看筆記本排程詳細資料，請按一下 view\_column「Column display options」(資料欄顯示選項)，然後選取資料欄並點選「OK」(確定)。

## 查看排程詳細資料

您可以在「Explorer」窗格或「Scheduling」(排程) 頁面中，查看所選排程的詳細資料。

如要查看所選筆記本的排程詳細資料，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」**BigQuery**頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 在「Notebook」工具列中，按一下「排程」。

   或者，按一下 calendar\_month「Schedule」(排程)：

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本排程的名稱。

## 查看過往執行作業

您可以在「Explorer」窗格或「Scheduling」(排程) 頁面，查看所選筆記本排程的過往執行作業。

如要查看所選筆記本排程的過往執行作業，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 依序點選「排程」和「查看過去的執行作業」。

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本排程的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面的「Past executions」(過去執行作業) 部分，檢查過去的執行作業。
4. 選用：如要重新整理過去執行作業的清單，請按一下「Refresh」(重新整理)。

## 停用時間表

如要暫停所選筆記本的排定執行作業，但不刪除排程，可以停用排程。

如要停用所選筆記本的排程，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 在「Notebook」工具列中，按一下「排程」。

   或者，按一下 calendar\_month「Schedule」(排程)：
6. 在排程詳細資料表格中，按一下「Schedule state」(排程狀態) 列中的「Schedule is enabled」(排程已啟用) 切換鈕。

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Disable」(停用)。

## 啟用時間表

如要恢復已停用筆記本排程的排定執行作業，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 在「Notebook」工具列中，按一下「排程」。

   或者，按一下 calendar\_month「Schedule」(排程)。
6. 在排程詳細資料表格的「Schedule state」(排程狀態) 列中，按一下「Schedule is disabled」(排程已停用) 切換鈕。

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Enable」(啟用)。

## 編輯排程

您可以在「Explorer」窗格或「Scheduling」(排程) 頁面中編輯排程。

如要編輯時間表，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後點選「Notebooks」。
4. 按一下所選筆記本的名稱。
5. 依序點選「排程」和「編輯」。
6. 在「Schedule details」(排程詳細資料) 對話方塊中編輯排程，然後按一下「Update schedule」(更新排程)。

### 「Scheduling」頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選筆記本排程的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Edit」(編輯)。
4. 依序點選「查看時間表」和「編輯」。
5. 在「Schedule notebook」(排定筆記本執行作業) 對話方塊中編輯排程，然後按一下「Update schedule」(更新排程)。

## 刪除時間表

如要永久刪除所選筆記本的排程，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 執行下列其中一項操作：

   * 按一下所選排程的名稱，然後在「Schedule details」(排程詳細資料) 頁面上，按一下「Delete」(刪除)。
   * 在含有選定排程的資料列中，按一下「動作」欄中的 more\_vert「查看動作」，然後按一下「刪除」。
3. 在顯示的對話方塊中，按一下「刪除」。

## 後續步驟

* 進一步瞭解 [BigQuery 中的 Colab Enterprise 筆記本](https://docs.cloud.google.com/bigquery/docs/programmatic-analysis?hl=zh-tw)。
* 瞭解如何[建立筆記本](https://docs.cloud.google.com/bigquery/docs/create-notebooks?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-14 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-14 (世界標準時間)。"],[],[]]