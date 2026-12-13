Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 查看版本運算單元建議

您可以使用 BigQuery 運算單元建議工具，充分運用 BigQuery 運算單元。並針對[版本](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)或隨選工作負載提供建議。推薦工具會分析查詢工作的歷來運算單元用量。這項分析有助於計算版本承諾使用運算單元和[自動調度資源](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro?hl=zh-tw)運算單元的最佳成本設定，同時維持類似的查詢效能。此外，系統也會建議預留項目大小上限，以提升效能。

無論是預留項目計費或隨選計費，您都可以使用運算單元建議工具：

* 如果是預留項目計費模式，可取得 Enterprise 或 Enterprise Plus 版本工作負載的成本最佳化建議。您也會收到預留項目的效能建議。
* 如果採用隨選計價模式，您會收到整個組織或特定專案的隨選工作負載成本最佳化建議。包括將專案轉換為 Enterprise 版本時的建議。

如要進一步瞭解建議工具服務，請參閱「[建議工具總覽](https://docs.cloud.google.com/recommender/docs/overview?hl=zh-tw)」。

## 成本最佳化建議

運算單元建議工具會根據過去 30 天的運算單元用量，估算自動調度資源用量。如要進一步瞭解運算單元自動調度資源，請參閱「[運算單元自動調度資源簡介](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro?hl=zh-tw)」。推薦工具可產生多個承諾使用合約選項，並計算每個選項的總費用。建議工具也能使用自訂定價，推薦總費用最低的選項。建議的承諾使用和自動調度資源運算單元，旨在涵蓋整個 30 天觀察期間的 P99 運算單元用量。

運算單元建議工具會針對不同定價類型提供建議，包括即付即用 (無承諾使用合約)、1 年和 3 年承諾使用合約。並根據自訂定價顯示每個選項的每月費用。

根據預設，運算單元建議工具會以一分鐘為最短時間長度，模擬自動配置器的用量。如果組織有多個預留項目，推薦工具會繼續使用一分鐘最低模型，直到至少 80% 的總預留容量選擇加入 BigQuery 流暢擴充功能。因此，推薦工具可能會高估您所需的自動調度資源用量。

最佳化建議包含下列詳細資料：

* 基準承諾使用運算單元：在不影響效能的情況下，達到最佳成本效益的承諾使用運算單元數量。您也可以選取「View optimal commitments」(查看最佳承諾使用合約)，在上述用量圖表中查看最佳承諾使用合約。
* 基準承諾使用合約每月費用：最佳承諾使用合約運算單元的每月費用，以自訂版本承諾使用合約價格計算。一個月定義為 730 小時。
* 自動調度運算單元：一次使用的自動調度運算單元數量上限。這代表自動調度資源涵蓋的最佳承諾使用合約運算單元以外的額外運算單元。這個值不包含承諾使用或基準運算單元。
* 預期自動調度資源使用率：自動調度資源運算單元的預期每月使用率，計算方式為預期使用的自動調度資源運算單元除以自動調度資源運算單元上限。
* 自動調度資源每月費用：使用預期自動調度資源運算單元數量的每月費用，依自訂自動調度資源價格計算。
* 每月費用總額：每月費用總額，包括承諾使用合約每月費用和自動調度資源每月費用。

### 套用最佳化建議的最佳做法

**注意：**系統提供的建議是根據歷來資料，實際結果可能因工作負載的特定特性而異。

1. 請確保該版本下所有預留項目的基準運算單元總和，小於或等於承諾使用合約運算單元。這樣一來，如果運算單元用量超過承諾使用量，就能透過自動調度資源運算單元因應需求。如果基準運算單元超過承諾使用運算單元，則須支付額外基準運算單元的費用。
2. 在設定中選擇自動調度資源運算單元，讓可用容量符合歷來用量高峰。這是為了確保效能不受影響。您也可以將自動調度運算單元調整為低於上限的值，提高自動調度資源使用率。不過請注意，如果運算單元用量無法完全涵蓋，查詢效能可能會受到影響。
3. 如果工作負載出現尖峰，且暫時超出容量上限，運算單元建議工具機制可能會高估建議。在這種情況下，如果您對目前的成效感到滿意，可以考慮維持現有設定。

即使運算單元用量有時超過設定的上限，您仍可能看到「`Slot Estimator doesn't have any recommendations
that would be more effective than your current settings`」訊息。這是因為 BigQuery 有時會暫時超額佈建運算單元，以提高查詢速度，且不收取額外費用。運算單元建議工具會盡量維持近期的成效，包括這些突發狀況。如果 P99 用量高於目前的最大值，則任何等於或低於目前設定的建議都無法達到這些效能等級，因此不會建議變更。

### 所需權限

如要查看成本最佳承諾使用時段建議，您必須具備下列 Identity and Access Management (IAM) 權限：

* `recommender.bigqueryCapacityCommitmentsRecommendations.get`
* `recommender.bigqueryCapacityCommitmentsRecommendations.list`

下列每個預先定義的 IAM 角色都包含這些權限：

* `BigQuery Resource Admin`
* `BigQuery Slot Recommender Viewer`
* `BigQuery Slot Recommender Admin`

如要查看版本工作負載的建議，您必須具備管理專案的列出權限。

如要查看隨選工作負載的專案層級建議，您必須具備上述專案層級權限。

如要查看一組專案中，隨選工作負載的成本最佳化建議，您必須具備先前列出的組織層級權限，以及 `bigquery.jobs.listExecutionMetadata` 或 `bigquery.jobs.listAll` 權限。

如要查看隨選工作負載的組織層級建議，您必須具備上述組織層級權限。您也需要 `resourcemanager.organizations.get` 權限。`Organization
Viewer` IAM 角色包含這項權限。

在建議設定中，系統會顯示「Baseline commitment slots」(基準承諾使用合約運算單元) 和「Total monthly cost」(每月總費用) 等資料列，但會隱藏每月費用明細的值。如要查看隱藏的值，您還需要下列權限：

* `billing.accounts.getPricing`

下列每個預先定義的 IAM 角色都包含這些權限：

* `Billing Account Viewer`
* `Billing Account Administrator`

如果是版本工作負載，您必須具備與管理員專案相關聯的帳單帳戶先前列出的權限。如果是專案層級的隨選工作負載，您必須具備與專案相關聯的帳單帳戶權限，或機構層級的權限 (適用於機構層級建議)。

如要進一步瞭解 BigQuery 的 IAM 角色，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 提升成效的最佳化建議

選取特定預留項目工作負載時，運算單元建議工具會建議可提升工作效能的預留項目大小上限。接著，運算單元估算工具會分析[運算單元模擬](https://docs.cloud.google.com/bigquery/docs/slot-estimator?hl=zh-tw#model_slot_performance)資料，並找出預留項目大小上限的最小增量值，讓工作效能至少提升 5%。如果目前的預留項目大小上限符合歷來需求，系統就不會提供建議。

**注意：**建議是根據歷來資料提供。工作效能可能會因實際使用情形而異。

如要採行最佳化建議，請按一下「套用」，系統會將您重新導向至可更新預留項目的頁面。

## 事前準備

您必須先[啟用 Recommender API](https://docs.cloud.google.com/recommender/docs/enabling?hl=zh-tw)，才能查看建議。如要在Google Cloud 控制台中查看建議，您也必須[啟用 Reservations API](https://docs.cloud.google.com/bigquery/docs/reservations-commitments?hl=zh-tw#enabling-reservations-api)。

### 所需權限

如要使用預留項目效能提升建議的運算單元推薦工具，您必須具備管理專案的下列 IAM 權限：

* `bigquery.reservations.list`
* `bigquery.reservationAssignments.list`
* `bigquery.capacityCommitments.list`

如要將建議的更新套用至預留項目，您也必須具備管理專案的下列 IAM 權限：

* `bigquery.reservations.update`

如要進一步瞭解 BigQuery 的 IAM 角色，請參閱「[預先定義的角色和權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw)」。

## 定價

這項建議工具會顯示在[運算單元估算工具](https://docs.cloud.google.com/bigquery/docs/slot-estimator?hl=zh-tw)中。您可以免付費使用建議功能。

## 查看運算單元建議

如要使用 Google Cloud 控制台查看運算單元建議，請按照下列步驟操作。

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 如要查看版本工作負載建議，請選取管理員專案。如要取得隨選工作負載建議，請選取組織內符合預先定義條件的任何專案。
3. 如果是隨選工作負載，且您具備組織層級權限，則可在側邊面板選項中選取任何個別專案或整個組織，查看特定範圍的建議。
4. 在導覽選單中，按一下「Workload management」(工作負載管理)。
5. 按一下「Slot estimator」(運算單元估算工具) 分頁標籤。
6. 在「Source」(來源) 窗格中，選取隨選工作負載或版本 (Enterprise 或 Enterprise Plus) 工作負載。

   * 如果選取版本工作負載，詳細建議會顯示在歷來用量圖表下方。
   * 如果選取隨選工作負載，組織管理員可以在組織層級和專案層級 (一或多個專案) 之間切換。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]