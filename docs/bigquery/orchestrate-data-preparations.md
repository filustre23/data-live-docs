Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 排定資料準備作業

本文說明如何在 BigQuery 中排定及手動執行資料準備工作，自動執行資料轉換工作流程。排程可確保資料保持最新且準確，不需手動介入，但您也可以手動執行資料準備作業，在部署前測試及驗證轉換。資料準備作業由 Dataform 支援。

您可以使用 Google 帳戶的使用者憑證或[自訂服務帳戶](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#about-service-accounts)，排定資料準備作業。

## 事前準備

開始之前，請先[建立資料準備作業](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions?hl=zh-tw)。

### VPC Service Controls 需求

如果您使用 VPC Service Controls 保護資料準備作業，請注意，排定的執行作業是由 Dataform 提供。為排定的執行作業設定 VPC Service Controls 時，請務必符合下列規定：

* 您必須設定 [`dataform.restrictGitRemotes` 組織政策服務](https://docs.cloud.google.com/dataform/docs/restrict-git-remotes?hl=zh-tw)。
* Dataform 和 BigQuery 必須受相同的 VPC Service Controls service perimeter 限制。
* 如要允許使用者在排定或手動觸發執行作業時，使用 Google 帳戶的使用者憑證進行驗證，您必須將他們的使用者身分新增至輸入規則。詳情請參閱「[更新 service perimeter 的輸入和輸出政策](https://docs.cloud.google.com/vpc-service-controls/docs/configuring-ingress-egress-policies?hl=zh-tw#updating)」和「[輸入規則參考資料](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules?hl=zh-tw#ingress-rules-reference)」。

如需詳細設定步驟和安全性考量，請參閱「[設定 Dataform 的 VPC Service Controls](https://docs.cloud.google.com/dataform/docs/vpc-service-controls?hl=zh-tw)」。

### 必要的角色

如要在[開發階段手動執行資料準備作業](#run-undeployed-manually)，或[排定資料準備作業](#create-schedule)時，使用服務帳戶授權資料準備作業，您必須為要用於執行資料準備作業的服務帳戶授予角色。詳情請參閱「[授予 Dataform 服務帳戶存取權](https://docs.cloud.google.com/bigquery/docs/manage-data-preparations?hl=zh-tw#dataform-service-account-iam)」。

如要排定資料準備作業，請按照下列步驟操作：

* 請管理員授予您自訂服務帳戶的[服務帳戶使用者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`)。
* 將[服務帳戶使用者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountUser) (`roles/iam.serviceAccountUser`) 和[服務帳戶權杖建立者角色](https://docs.cloud.google.com/iam/docs/roles-permissions/iam?hl=zh-tw#iam.serviceAccountTokenCreator) (`roles/iam.serviceAccountTokenCreator`) 授予自訂服務帳戶的預設 Dataform 服務代理。

如要提高排程安全性，請參閱「[實作強化排程權限](https://docs.cloud.google.com/dataform/docs/access-control?hl=zh-tw#enhanced-scheduling-permissions)」。

## 開發資料準備作業

開發資料準備作業時，您可以手動執行步驟並檢查輸出內容，再將變更部署至正式環境。您可以根據[排程](#create-schedule)，在資料上測試目前開發的版本，同時讓 BigQuery 繼續執行最新部署的版本。您必須先[設定目的地](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions?hl=zh-tw#add-or-change-destination)並修正所有驗證錯誤，才能執行。

### 手動執行開發中的資料準備作業

如要測試資料準備步驟，並驗證目的地資料表中的結果，請從資料準備編輯器手動執行資料準備：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中展開專案，然後按一下「Data preparations」(資料準備)。
4. 按一下要執行的資料準備作業名稱。
5. 在資料準備編輯器工具列中，依序點選**「More」(更多) >「Configure
   run now experience」(設定「立即執行」體驗)**。
6. 在「Authentication」(驗證) 區段中，使用 Google 帳戶使用者憑證或服務帳戶，授權資料準備作業。

   * 如要使用 Google 帳戶使用者憑證，請選取「Execute with my user credentials」(以我的使用者憑證執行)。這是預設選項。

     選用：在「Extended access options」(擴充存取權選項) 區段中，選取資料準備作業所需的額外服務：

     + **Google 雲端硬碟**：允許唯讀存取 Google 雲端硬碟檔案。
   * 如要使用服務帳戶，請選取「Execute with selected service account」(以所選服務帳戶執行)，然後選取服務帳戶。如果服務帳戶需要其他權限，請按一下「Grant all」(全部授予)，授予必要角色。**注意：**如要使用 Google 帳戶使用者憑證，驗證以 Google 雲端硬碟為資料來源的資料準備作業，請在「Extended access options」(擴充存取權選項) 區段中選取「Google Drive」(Google 雲端硬碟) 服務。
   如要使用服務帳戶驗證資料準備作業，請與該服務帳戶共用 Google 雲端硬碟檔案。
7. 按一下「儲存」。
8. 修正所有驗證錯誤。
9. 在資料準備編輯器工具列中，按一下「Run」(執行)。
10. 在「Run now」(立即執行) 對話方塊中，按一下「Confirm」(確認)，確認這項手動執行作業會將資料寫入目的地資料表，您可能也會將該資料表用於排定的執行作業。

    如果驗證方式選取「Execute with my user credentials」(使用我的使用者憑證執行)，則必須[授權 Google 帳戶](#authorize-google-account)。

    接著，執行作業會執行步驟，並將輸出內容載入目的地。
11. 選用：執行完成後，您可以在「Executions」(執行作業) 窗格中查看執行作業的詳細資料。

## 部署資料準備作業

如要排定資料準備作業版本的執行時間，請先儲存並部署變更。排程一律會執行最新部署的版本，並忽略任何未部署的變更。

如要部署資料準備作業，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後按一下「Data preparations」(資料準備)。
4. 按一下所選資料準備作業的名稱。

   資料準備編輯器隨即開啟。
5. 在資料準備編輯器工具列中，按一下「Deploy」(部署)。

## 建立排程

**提示：**您也可以使用「Pipelines & Connections」(管道和連線) 頁面，透過[簡化的 BigQuery 專屬工作流程](https://docs.cloud.google.com/bigquery/docs/pipeline-connection-page?hl=zh-tw)排定資料準備作業。

如要建立排程，執行已部署的資料準備步驟，並將準備好的資料載入目的地資料表，您必須先排定資料準備作業。如要排定執行作業，請[設定目的地](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions?hl=zh-tw#add-or-change-destination)，並修正所有驗證錯誤。

如要建立資料準備排程，請按照下列步驟操作：

### 「Explorer」窗格

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。
3. 在「Explorer」窗格中展開專案，然後按一下「Data preparations」(資料準備)。
4. 按一下要排定的資料準備作業名稱。
5. 在資料準備編輯器工具列中，按一下「排程」。
6. 輸入排程名稱。
7. 在「Authentication」(驗證) 區段中，使用 Google 帳戶使用者憑證或服務帳戶，授權資料準備作業。

   * 如要使用 Google 帳戶使用者憑證，請選取「Execute with my user credentials」(以我的使用者憑證執行)。

     選用：在「Extended access options」(擴充存取權選項) 區段中，選取資料準備作業所需的額外服務：

     + **Google 雲端硬碟**：允許唯讀存取 Google 雲端硬碟檔案。
   * 如要使用服務帳戶，請選取「Execute with selected service account」(以所選服務帳戶執行)，然後選取服務帳戶。**注意：**如要驗證使用 Google 雲端硬碟做為資料來源的資料準備作業，並使用 Google 帳戶使用者憑證進行驗證，請在「Extended access options」(擴充存取權選項) 區段中選取「Google Drive」(Google 雲端硬碟) 服務。如要使用服務帳戶驗證資料準備作業，請與該服務帳戶共用 Google 雲端硬碟檔案。
8. 排定頻率。
9. 按一下「建立排程」。如果驗證方式選取「Execute with my user credentials」(使用我的使用者憑證執行)，則必須[授權 Google 帳戶](#authorize-google-account)。

### 「Scheduling」(排程) 頁面

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下「建立」，然後從選單中選取「資料準備排程」。
3. 在「Schedule data preparation」(排定資料準備作業) 窗格的「Data preparation」(資料準備) 欄位中，選取要排定的資料準備作業。
4. 在「Schedule name」(排程名稱) 欄位中，輸入排程名稱。
5. 在「Authentication」(驗證) 區段中，使用 Google 帳戶使用者憑證或服務帳戶，授權資料準備作業。

   * 如要使用 Google 帳戶使用者憑證，請選取「Execute with my user credentials」(以我的使用者憑證執行)。

     選用：在「Extended access options」(擴充存取權選項) 區段中，選取資料準備作業所需的額外服務：

     + **Google 雲端硬碟**：允許唯讀存取 Google 雲端硬碟檔案。
   * 如要使用服務帳戶，請選取「Execute with selected service account」(以所選服務帳戶執行)，然後選取服務帳戶。**注意：**如要驗證使用 Google 雲端硬碟做為資料來源的資料準備作業，並使用 Google 帳戶使用者憑證進行驗證，請在「Extended access options」(擴充存取權選項) 區段中選取「Google Drive」(Google 雲端硬碟) 服務。如要使用服務帳戶驗證資料準備作業，請與該服務帳戶共用 Google 雲端硬碟檔案。
6. 在「Schedule frequency」(排程頻率) 部分執行下列操作：

   1. 在「Repeats」(重複頻率) 選單中，選取資料準備作業的執行頻率。
   2. 在「At time」(時間) 欄位中，輸入排定執行資料準備作業的時間。
   3. 在「Timezone」(時區) 選單中，選取排程的時區。
7. 按一下「建立排程」。如果驗證方式選取「Execute with my user credentials」(使用我的使用者憑證執行)，則必須[授權 Google 帳戶](#authorize-google-account)。

## 授權給您的 Google 帳戶

如要使用 [Google 帳戶](https://docs.cloud.google.com/iam/docs/principals-overview?hl=zh-tw#google-account)使用者憑證驗證資源，您必須手動授予權限，讓 BigQuery 管道取得 Google 帳戶的存取權杖，並代表您存取來源資料。您可以透過 OAuth 對話方塊介面手動授予核准。如果選取任何「Extended access options」，就必須授予這些服務的存取權，例如 Google 雲端硬碟或 Knowledge Catalog。

**注意：**使用 Google 帳戶的使用者憑證執行或排定 BigQuery 管道時，不支援情境感知存取權 (CAA) 政策，包括 IP、地理位置和裝置法規遵循政策，因為權杖要求源自 Google 基礎架構。除非 Dataform OAuth 用戶端 ID [不受政策限制](https://docs.cloud.google.com/dataform/docs/troubleshooting?hl=zh-tw#euc-permission-denied)，否則 CAA 政策會封鎖這些執行作業。

您只需要授予 BigQuery 管道權限一次。

如要撤銷已授予的權限，請按照下列步驟操作：

1. 前往 [Google 帳戶頁面](https://myaccount.google.com/?hl=zh-tw)。
2. 按一下「BigQuery Pipelines」。
3. 按一下 [移除存取權]。

**警告：**撤銷存取權限後，這個 Google 帳戶在所有區域擁有的管道將無法再執行。

如果新的 Google 帳戶擁有者從未建立過排程，則透過更新憑證變更資料準備排程擁有者時，也需要手動核准。

## 手動執行排定的資料準備作業

在所選排程中手動執行資料準備作業時，BigQuery 會執行資料準備作業一次，不受排程影響。

如要手動執行排定的資料準備作業，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選資料準備作業排程的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Run」(執行)。

## 查看時間表

您可以透過資料準備編輯器或「**Scheduling**」(排程) 頁面查看資料準備作業排程。

### 資料準備編輯器

如要查看資料準備作業的時間表，請按照下列步驟操作：

1. 在資料準備編輯器工具列中，按一下「schedule」(排程) **「View schedule」(查看排程)**。
2. 選用：如要查看排程記錄，請按一下「View past executions」(查看過去的執行作業)。

### 「Scheduling」(排程) 頁面

如要查看專案中的所有資料準備排程，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 選用：如要查看所選排程的執行記錄和詳細資料，請按一下排程名稱。不會顯示手動執行的記錄。

## 編輯排程

您可以透過資料準備編輯器或「Scheduling」(排程) 頁面編輯排程。

### 資料準備編輯器

如要編輯時間表，請按照下列步驟操作：

1. 在資料準備編輯器工具列中，按一下「schedule」(排程) **「View schedule」(查看排程)**。
2. 在「Schedule data preparation」(排定資料準備作業) 對話方塊中，按一下「Edit」(編輯)，然後更新排程。
3. 按一下「更新時間表」。

### 「Scheduling」(排程) 頁面

如要編輯時間表，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 按一下所選資料準備作業排程的名稱。
3. 在「Schedule details」(排程詳細資料) 頁面中，按一下「Edit」(編輯)。
4. 按一下「查看時間表」。
5. 在「Schedule data preparation」(排定資料準備作業) 對話方塊中，按一下「Edit」(編輯)，然後更新排程。
6. 按一下「更新時間表」。

## 刪除時間表

如要永久刪除所選資料準備作業的排程，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Scheduling」(排程) 頁面。

   [前往「排程」頁面](https://console.cloud.google.com/bigquery/orchestration?hl=zh-tw)
2. 在排程所在的資料列中，依序點選「more\_vert」more\_vert**「Actions」(動作) >「Delete」(刪除)**。

## 後續步驟

* 瞭解如何[建立資料準備](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions?hl=zh-tw)。
* 進一步瞭解如何[管理資料準備作業](https://docs.cloud.google.com/bigquery/docs/manage-data-preparations?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-14 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-14 (世界標準時間)。"],[],[]]