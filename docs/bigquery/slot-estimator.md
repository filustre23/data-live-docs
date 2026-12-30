Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 估算運算單元容量需求

BigQuery 運算單元估算工具會分析 30 天的運算單元容量、尖峰使用率和查詢延遲百分位數，協助您在整個組織或個別專案中，調整版本、預留項目和隨選工作負載的大小。本文說明如何查看使用率圖表，以及模擬變更預留項目運算單元數量上限對工作效能的影響。如需成本最佳的使用承諾和自動調度資源運算單元建議，請參閱「[查看版本運算單元建議](https://docs.cloud.google.com/bigquery/docs/slot-recommender?hl=zh-tw)」。

## 支援的工作負載

您可以使用運算單元估算工具，分析[版本](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)、預留項目和隨選工作負載：

所選版本工作負載：

* 查看過去 30 天的運算單元容量和使用率資料，找出運算單元用量最多的尖峰時段。
* 查看特定版本的現有預留設定。
* 如果是 Enterprise 和 Enterprise Plus 版本，請參閱「[查看版本運算單元建議](https://docs.cloud.google.com/bigquery/docs/slot-recommender?hl=zh-tw)」，瞭解如何取得效能相近的承諾使用和自動調度資源運算單元，並獲得成本效益最高的建議。

特定預留項目工作負載：

* 查看過去 30 天的運算單元容量和使用率資料，找出運算單元用量最多的尖峰時段。
* 查看工作時間長度百分位數 (例如 P90 或 P95)，瞭解查詢效能。
* 模擬提高或降低預留運算單元數量上限，對效能可能造成的影響。

隨選計費工作負載：

* 查看整個組織或個別專案過去 30 天的隨選運算單元用量資料。
* 在「[查看版本運算單元建議](https://docs.cloud.google.com/bigquery/docs/slot-recommender?hl=zh-tw)」中，查看改用 Enterprise 版本後，效能相近的承諾使用和自動調度資源運算單元，有哪些最符合成本效益的建議。

## 限制

* 資料僅限過去 30 天。
* 模型不含 [`ML_EXTERNAL`](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#assignments) 指派作業。如果大部分運算單元都用於 `ML_EXTERNAL` 指派作業，模擬結果的準確度就會降低。

## 事前準備

授予 Identity and Access Management (IAM) 角色，讓使用者具備必要權限，可執行本文件中的各項工作。

### 所需權限

如要使用運算單元估算工具來估算預留項目資料，您必須具備管理專案的下列 IAM 權限：

* `bigquery.reservations.list`
* `bigquery.reservationAssignments.list`
* `bigquery.capacityCommitments.list`

下列各項預先定義的 IAM 角色，都包含使用運算單元估算工具所需的權限：

* `roles/bigquery.admin`
* `roles/bigquery.resourceAdmin`
* `roles/bigquery.resourceEditor`
* `roles/bigquery.resourceViewer`
* `roles/bigquery.user`

如要使用運算單元估算工具，取得隨選用量資料，您必須在要用來管理預留項目的管理專案中，[啟用 Reservations API](https://docs.cloud.google.com/bigquery/docs/reservations-commitments?hl=zh-tw#enabling-reservations-api)。除了上述權限外，您還需要具備下列其中一項 IAM 權限，才能查看組織層級資料 (組織權限) 或專案層級資料 (專案權限)：

* `bigquery.jobs.listExecutionMetadata` (只能在機構層級套用)
* `bigquery.jobs.listAll` (可套用至組織或專案層級)

下列各項預先定義的 IAM 角色，都包含使用運算單元估算工具所需的權限：

* `roles/bigquery.admin`
* `roles/bigquery.resourceAdmin`
* `roles/bigquery.resourceEditor`
* `roles/bigquery.resourceViewer`

如要查看承諾使用運算單元建議，您也需要具備「[查看版本運算單元建議](https://docs.cloud.google.com/bigquery/docs/slot-recommender?hl=zh-tw#required_permissions)」一節所述的權限。

如要進一步瞭解 BigQuery 的 IAM 角色，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 查看運算單元數量和使用率

如要查看運算單元容量和使用率隨時間的變化，請前往運算單元估算工具：

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 選取管理專案。

   1. 點選頁面頂端的「Select from」下拉式選單。
   2. 在隨即顯示的「Select from」視窗中，選取所需專案。
3. 在導覽選單中，按一下「Workload management」(工作負載管理)。
4. 按一下「Slot estimator」(運算單元估算工具) 分頁標籤。

使用率圖表會顯示過去 30 天的運算單元容量和使用率，以小時為單位計算。

「Usage and utilization by percentage」(用量和使用率百分比) 分頁會顯示運算單元使用率，也就是運算單元用量占運算單元數量上限的百分比。

「Usage and utilization by capacity」(依容量區分的使用情形和使用率) 分頁會以絕對值顯示最大運算單元數和用量。

您可以從「Source」(來源) 下拉式選單中選擇版本或隨選選項，查看不同範圍的統計資料。選取版本後，「Reservation」(預留項目) 下拉式選單會填入相關預留項目。

如要使用隨選選項，您可以從「Recommendations for」(建議對象) 下拉式選單中選擇個別專案或整個組織 (如果您具備組織層級權限)。如果您只有專案層級權限，則「Slot Estimator」(運算單元估算工具) 頁面只會顯示專案層級資訊。

「Usage and utilization by capacity」(依容量區分的使用情形和使用率) 分頁中的統計資料可能會因範圍不同而略有差異：

* 如果是版本來源，則會顯示整個版本可用的運算單元數量上限、承諾使用運算單元、基準運算單元總和、平均運算單元用量、P99 運算單元用量和 P50 運算單元用量。
* 如果是特定預留項目，則會顯示預留項目運算單元數量上限、基準運算單元數量、平均運算單元用量、P99 運算單元用量和 P50 運算單元用量。
* 如果是隨需來源，則會顯示平均運算單元用量、P99 運算單元用量和 P50 運算單元用量。

## 模型運算單元效能

選取預留項目後，您可以使用運算單元估算工具查看工作成效資料，並模擬變更運算單元數量上限的效果。您可以使用運算單元估算工具，模擬不同容量層級的效能變化，範圍從觀察期內運算單元數量上限最低值的 80%，到目前運算單元數量上限的 150%。換句話說，減少的選擇權不得超過 30 天時間範圍內最低容量的 20%，而增加的選擇權不得超過目前容量的 50%。

模型會假設過去 30 天的使用模式重播，除了運算單元變更外，其他所有內容都保持不變。

預估成效提升幅度取決於多項因素，最重要的因素是模型中的運算單元數量，以及在尖峰時段與一般時段執行的各百分位數值區中的工作比例。尖峰時段是指幾乎所有運算單元都用完的時間。在這些時段執行的工作最容易受到運算單元爭用的影響，因此額外運算單元對效能的提升幅度最大。因此，不同工作區塊可能會因執行時間不同，而對相同的容量增加產生不同的效果。

**注意：**實際的工作效能變化可能會因之後的使用情形而異。預期效能資訊僅供參考。

如要模擬運算單元效能，請按照下列步驟操作：

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 選取管理專案。

   1. 點選頁面頂端的「Select from」下拉式選單。
   2. 在隨即顯示的「Select from」視窗中，選取所需專案。
3. 在導覽選單中，按一下「Workload management」(工作負載管理)。
4. 按一下「Slot estimator」(運算單元估算工具) 分頁標籤。
5. 在「Reservation」(預留項目) 下拉式選單中，選取特定預留項目。模型包含預留項目在任何指定時間可借用的閒置的運算單元數量。
6. 在「Model with additional slots on max slots」(提供額外運算單元的模式 (超過運算單元數量上限)) 下拉式選單中，選取一或多個要模擬的運算單元值，然後按一下「OK」(確定)。

「Changes in job performance with additional slots」(增加額外運算單元後的工作成效變化) 下方的表格會顯示過去 30 天的工作成效資料，以及增加或減少運算單元數量上限後的預估成效變化。在所選時間範圍內執行的所有工作，會依工作時間長度百分比分組。標有燈泡圖示的資料欄，對應的是所選預留項目的成效提升建議。

### 工作時間長度百分位數

成效資料會依百分位數細分。表格最多會將資料分成 12 個值區：P10 到 P90，以及 P95、P99 和 P100。P100 值區代表執行時間最長的前 1% 工作；P99 包含前 96% 至 99%；P95 包含前 91% 至 95%；P90 包含 81% 至 90%，依此類推。視資料而定，表格可能會將資料分組到較少的 bucket。在這種情況下，表格中的資料列會減少。

表格會顯示每個百分位數值區的下列資訊：

* 工作時間長度百分位數：這個資料列的百分位數值區。
* 平均工作時間長度：該百分位數值區中工作的平均執行時間。
* 工作數量：該百分位數值區中的工作數量。
* 各個模型在該百分位數的工作預估平均時間長度。

表格也會列出每個模型的「30 天變化」預估統計資料。這個值是預估的總時數變化，代表在不同運算單元容量下，處理 30 天記錄中工作的總時數。

## 瞭解運算單元用量的模擬結果

如果是固定容量預留項目，且已啟用閒置運算單元共用功能，則該預留項目中的工作可以從其他預留項目借用閒置的運算單元。因此，使用率可能會超過分配到的運算單元 100%。如果預留項目持續使用其他預留項目的閒置運算單元，可能需要增加預留項目大小。這點非常重要，因為如果日後閒置的運算單元可用性降低，工作負載效能可能會降低。反之，如果預留項目很少用滿運算資源，則可能過大。

使用[自動調度資源](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro?hl=zh-tw)的預留項目會依據下列順序使用及新增運算單元：

1. 基準運算單元。
2. 閒置的運算單元共用功能 (如果已啟用)。
3. 自動調度運算單元。

如果自動調度資源預留項目持續用盡自動調度資源運算單元，可能表示需要增加預留項目運算單元數量上限。如要瞭解如何查看運算單元用量，請參閱「[查看管理資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw#view-admin-resource-charts)」。

## 定價

您可以免付費使用運算單元估算工具。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-30 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-30 (世界標準時間)。"],[],[]]