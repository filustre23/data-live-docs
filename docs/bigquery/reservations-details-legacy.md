Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 舊版容量承諾使用方案

**注意：**舊版預留項目 (包括固定費率計費或特定承諾使用合約長度) 僅適用於許可清單中的客戶。如要確認您是否能存取這些舊版功能，請與管理員聯絡。固定費率計費模式會定義運算資源的計費方式，但固定費率預留項目和承諾使用合約會做為 Enterprise 版運算單元。

BigQuery 舊版承諾使用合約可讓您透過[彈性運算單元](#flex_slots)、[月費方案](#monthly-commitments)和[年約方案](#annual-commitments)，以 100 個運算單元為單位購買 BigQuery 運算單元容量。[BigQuery 版本](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)可選擇是否購買承諾使用合約，但購買承諾使用合約可降低穩定狀態工作負載的成本。詳情請參閱「[工作負載管理簡介](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)」和「[BigQuery 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw)」。

## 彈性運算單元承諾使用方案

**注意：**使用隨選計費模式的客戶，通常有 2,000 個以上的運算單元可用於處理查詢。如果分配 100 個運算單元，查詢效能可能會降低。

彈性運算單元可讓您購買 **60 秒**的 BigQuery 容量。購買彈性運算單元承諾使用合約後，您可以在合約生效 60 秒後刪除合約。這項服務以秒計費。您可以將彈性運算單元合約方案轉換為[月約](#monthly-commitments)或[年約](#annual-commitments)合約方案。

舉例來說，如果您在下午 6:00 購買承諾使用合約，系統會立即開始計費。您可以在下午 6:01 (即承諾使用合約生效 60 秒後) 刪除承諾使用合約，這樣一來，系統會向您收取 60 秒的使用費用。系統會依據承諾使用合約的有效秒數計費。

## 月費制承諾使用合約方案

**注意：**我們已於 2023 年 8 月停止支援月約，並將月約轉換為年約或基準運算單元。如要進一步瞭解承諾使用合約和續約，請參閱「[運算單元承諾使用合約](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management?hl=zh-tw#slot_commitments)」。

## 年約方案

如果選擇年約方案，您必須支付一年的指定運算單元數量費用，之後則按秒計費。方案到期後，您隨時可以刪除承諾使用合約，或按照續訂方案的條件繼續付款。

續約方案是指年約到期後生效的容量承諾使用方案。

### 續訂年約

購買年約方案，或將其他合約方案轉換為年約方案時，您需要選取續約方案。在年約到期前，您隨時可以變更續約方案。

如果您採用固定費率運算資源模式，可以在方案到期前，將續訂方案變更為下列任一選項：

* **無。**365 天後，方案就會到期，不會續訂。已移除。
* **每月：**365 天後，承諾使用合約會轉換為月約。系統會按月費率向您收費，您可以在 30 天後刪除承諾使用合約。
* **Flex：**365 天後，承諾使用合約會轉換為彈性運算單元承諾使用合約。系統會按照彈性運算單元費率向您收費，您隨時可以刪除承諾使用合約。
* **按年：**365 天後，承諾使用合約會續約一年。

**注意：**自 2023 年 7 月 5 日起，BigQuery 客戶將無法再購買固定費率年約、固定費率月約和彈性運算單元承諾使用合約。詳情請參閱「[BigQuery 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#flat-rate_compute_analysis_pricing)」一文。

如果您並非採用固定費率運算資源模式，請參閱「[建立運算資源承諾使用合約](https://docs.cloud.google.com/bigquery/docs/reservations-commitments?hl=zh-tw#create_a_capacity_commitment)」，瞭解如何購買及續購承諾使用合約。

舉例來說，假設您在 2019 年 10 月 5 日下午 6:00 購買年約方案，會立即開始計費。承諾使用合約會在 2020 年 10 月 4 日下午 6:00 後到期或續約 (請注意，2020 年是閏年)。

* 如果您選擇續訂每月承諾使用合約，則在 2020 年 10 月 4 日下午 6:00，您的承諾使用合約會轉換為每月承諾使用合約。系統會按照每月承諾使用費率向您收費，且您在月付續約方案生效後的 30 天內無法刪除承諾使用合約。
* 如果您選擇續約為彈性運算單元承諾使用合約，則在 2020 年 10 月 4 日下午 6:00，您的承諾使用合約會轉換為彈性運算單元承諾使用合約。系統會按照彈性運算單元費率向您收費，您可以在 60 秒後刪除承諾使用合約。
* 如果您選擇按年續約，則在 2020 年 10 月 4 日下午 6:00，您的約期會再續約一年。

### 已到期的承諾使用合約

如果您有固定費率承諾使用合約，除非指定續約方案，否則合約到期時就會移除。為確保運算資源不會減少，額外的運算單元會移至系統建立的預留項目 `system-created-Enterprise` 的基準。承諾使用合約到期後，帳單會包含三個部分：

1. 剩餘承諾使用合約。
2. 未涵蓋於剩餘承諾使用合約的基準運算單元。
3. 由自動調度資源功能管理的擴充運算單元。

以下說明承諾使用合約到期時會發生的情況：

#### 情境 1：承諾使用運算單元等於基準運算單元總數

您有一項承諾使用合約即將到期，內含 100 個運算單元，以及一項預留項目，內含 100 個基準運算單元。

100 個運算單元會移除，系統會依據 100 個基準向您收費。

#### 情境 2：承諾使用量大於基準總量

您有一項即將到期的承諾使用合約，內含 200 個運算單元，以及一項預留項目，內含 100 個基準運算單元。

系統會移除 200 個運算單元，並建立 `system-created-Enterprise`，基準為 100。系統會依據 200 個基準運算單元總數向您收費。

#### 情境 3：承諾使用合約採用固定費率的年約續約方案

您有一項固定費率的承諾使用年約方案，包含 100 個運算單元和固定費率的續約方案，即將到期。

這 100 個運算單元會移至 Enterprise 年約方案，並採用每年續約方案。

## 刪除承諾使用合約

承諾使用合約建立後，必須等到到期才能刪除。

如要刪除年約方案，請將續約方案設為彈性運算單元。年約到期並續約為彈性運算單元承諾使用合約後，即可刪除。

如需刪除承諾使用合約的操作說明，請參閱「[承諾使用合約到期](https://docs.cloud.google.com/bigquery/docs/reservations-commitments?hl=zh-tw#commitment_expiration)」。

如果您不小心購買了使用承諾，或是在設定使用承諾時發生錯誤，請向 [Cloud Billing 支援團隊](https://docs.cloud.google.com/support/billing?hl=zh-tw)尋求協助。

## 後續步驟

* 瞭解[預留項目、限制、配額和定價](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)。
* 瞭解[運算單元](https://docs.cloud.google.com/bigquery/docs/slots?hl=zh-tw)。
* 瞭解如何[購買及管理運算單元容量](https://docs.cloud.google.com/bigquery/docs/reservations-commitments?hl=zh-tw)。
* 瞭解 [BigQuery 版本](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-22 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-22 (世界標準時間)。"],[],[]]