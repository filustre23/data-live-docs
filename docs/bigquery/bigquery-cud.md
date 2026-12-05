Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [資源](https://docs.cloud.google.com/bigquery/docs/release-notes?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 承諾使用折扣

**重要事項：**本頁面說明 BigQuery PAYG 運算資源的承諾使用折扣。 如要瞭解其他 Google Cloud CUD，請參閱「[承諾使用折扣](https://docs.cloud.google.com/docs/cuds?hl=zh-tw)」。

本頁面說明依支出計算的承諾使用折扣 (CUD) 如何與 BigQuery 搭配使用。

BigQuery 支援兩種承諾使用合約：

* [運算資源承諾使用合約](https://cloud.google.com/bigquery/pricing?hl=zh-tw#capacity_compute_analysis_pricing)：承諾在管理專案中購買特定數量的版本運算單元。
* 依支出計算的承諾使用合約，如本頁所述。

## BigQuery 依支出計算的 CUD

BigQuery 的支出型承諾使用折扣 (CUD) 可讓您享有折扣價，前提是您承諾在特定區域使用 BigQuery 容量。

* **10% 折扣**：簽訂 1 年約期即可享有。在合約期間，您須支付 BigQuery 1 年期 CUD 價格 (計費模式 ID DD83-D9A3-79AF)，做為每小時承諾支出金額。
* **8 折優惠**：綁約 3 年即可享有。在合約期間，您必須支付 BigQuery CUD 3 年價格 (計費模式 ID 4D8D-49A7-C5B1) 做為承諾每小時支出金額。

BigQuery 依支出計算的 CUD 適合每小時支出可預測的工作負載。您承諾在一年或三年內，每小時支出固定金額 (以費用計算)。做為交換，您在承諾使用合約涵蓋的適用用量內，可享有 BigQuery SKU 的折扣費率。

您可以透過任何 Cloud Billing 帳戶購買依支出計算的 CUD，適用的折扣會套用至該 Cloud Billing 帳戶支付費用的專案中，任何符合資格的用量。購買 BigQuery 依支出計算的 CUD 時，您在整個承諾使用合約期間支付的承諾使用費都相同，即使適用用量的價格有所變動也一樣。承諾使用合約費用會按月收取。如果用量超額，系統會依 PAYG 費率計費。

決定購買依支出計算的 CUD 時，請注意下列事項：

* 區域：您購買的依支出計算 CUD 適用於個別區域。如果您在多個區域執行，請在每個區域分別計算及購買依支出計算的 CUD。
* 專案：決定每個專案每小時一致的 PAYG 運算單元用量。
* BigQuery 功能：依支出計算的 CUD 適用於所有 BigQuery PAYG SKU。

## BigQuery 依支出計算的 CUD 使用類型

依支出計算的 CUD 會自動套用至區域中的匯總 BigQuery 執行個體用量，讓您以低廉且可預測的費用使用服務，無須手動變更或更新。這項彈性機制可讓您在承諾使用合約中達到高使用率，節省時間和金錢。BigQuery 依支出計算的 CUD 適用於所有 BigQuery PAYG 用量。BigQuery 依支出計算的 CUD 適用於所有支援的運算容量類型，包括：

* BigQuery 版本
* Managed Service for Apache Airflow (第 3 代) (舊稱 *Cloud Composer 3*)
* Knowledge Catalog
* BigQuery 服務
* Managed Service for Apache Spark (舊稱 *Dataproc Serverless*)

如需適用 SKU 的完整清單，請參閱「[符合 BigQuery CUD 資格的 SKU](https://cloud.google.com/skus/sku-groups/bigquery-cud-eligible-skus?hl=zh-tw)」。

## 購買 BigQuery 依支出計算的 CUD

購買 CUD 後，即無法取消承諾使用合約。請確認承諾使用合約的規模和效期，符合您在 BigQuery 容量方面的歷來和預期最低支出。如要進一步瞭解如何取消承諾使用合約，請參閱「[依支出計算的 CUD 運作方式](https://docs.cloud.google.com/docs/cuds-multiprice?hl=zh-tw#how_spend-based_cuds_work)」。

如要為 Cloud Billing 帳戶購買或管理 BigQuery 承諾使用折扣，請按照「[購買依支出計算的承諾使用](https://docs.cloud.google.com/docs/cuds-multiprice?hl=zh-tw#steps_to_purchase)」一文的操作說明進行。

## 計算依支出計算的 CUD 折扣

以下範例說明如何計算使用 BigQuery 搭配依支出計算的 CUD 的費用。

重點回顧：

* BigQuery 依支出計算的 CUD 僅適用於上述功能的 PAYG 運算資源。
* BigQuery 依支出計算的 CUD 不適用於儲存空間或隨選。
* BigQuery 依支出計算的 CUD 適用於特定區域的所有 PAYG 運算單元 SKU。
* BigQuery 依支出計算的 CUD 是以每小時折扣承諾使用合約的美元金額計算。

計算要購買 CUD 的區域中 BigQuery PAYG 的每小時費率時，請先考量這是否能為您節省費用。超過承諾使用合約的部分，則按一般 PAYG 價格計費。

舉例來說，假設您執行的工作負載在 BigQuery 的 `us-central1` 區域中使用 Enterprise 版運算單元時數。

請參閱 [BigQuery 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw)頁面，判斷三年承諾使用合約的每小時費用，例如 $0.036 美元/運算單元時數 (20% 折扣)。這個金額就是承諾使用價格，代表您承諾在三年內，所有專案每小時在 BigQuery `us-central1` 支出的費用。如果用量超額，系統會依 PAYG 費率計費。

無論實際用量為何，整年最低費用為每小時 $0.036 美元/運算單元。一旦做出承諾，即使您在承諾使用合約期間決定停止或減少每小時用量，仍須支付該金額。

## 定價

BigQuery 提供 10% 的一年期折扣，以及 20% 的三年期依支出計算的承諾使用折扣。如需定價資訊，請洽詢業務代表。

如要進一步瞭解 BigQuery 依支出計算的 CUD 定價，請參閱「[BigQuery 定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw)」。所有區域和多區域的折扣都相同。

## 後續步驟

* 瞭解如何[購買依支出計算的承諾使用合約](https://docs.cloud.google.com/docs/cuds-multiprice?hl=zh-tw#steps_to_purchase)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-04 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-04 (世界標準時間)。"],[],[]]