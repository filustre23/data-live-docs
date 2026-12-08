Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# BigQuery 資料列層級安全防護機制的最佳做法

遵循 BigQuery 資料列層級安全性的最佳做法，有助於保護機密資料、限制未經授權的存取，以及維持查詢效能。本文提供設計資料列存取政策、使用服務帳戶模擬功能測試政策，以及防範潛在旁路攻擊的指南。如要瞭解資料列層級安全性的概念和設定，請參閱「[BigQuery 資料列層級安全性簡介](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro?hl=zh-tw)」和「[使用資料列層級安全性](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security?hl=zh-tw)」。

## 資料列存取政策設計考量

在資料表設定資料列存取權政策時，至少需要兩項資料列存取權政策：

* 授予資料表存取權的政策。第一個資料列存取權政策應授予存取權給需要完整存取資料表資料的使用者和群組，以便維護或支援資料。例如，使用 DML 陳述式轉換資料表資料的 BigQuery 管理員和服務帳戶。
* 第二項政策會根據商業邏輯使用篩選器，並授予特定群組。

如要進一步瞭解如何設定資料列存取權政策，請參閱「[建立或更新資料列層級存取權政策](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security?hl=zh-tw#create_or_update_a_row-level_access_policy)」。

## 使用資料列存取政策測試服務帳戶

您可以使用服務帳戶模擬功能，測試資料列存取權政策的套用方式。如要使用服務帳戶測試資料列存取權政策，請按照下列步驟操作：

1. [建立服務帳戶](https://docs.cloud.google.com/iam/docs/service-account-overview?hl=zh-tw#locations)。
2. [更新資料列存取權政策](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security?hl=zh-tw#create-policy)，授予服務帳戶存取權。或者，將服務帳戶新增至資料列存取權政策授予存取權的 Google 群組。
3. 使用[服務帳戶模擬](https://docs.cloud.google.com/iam/docs/service-account-impersonation?hl=zh-tw)功能，驗證資料列存取權政策是否正常運作。

## 限制使用者授權，減少旁路攻擊

**最佳做法：**請勿將私密資訊權限授予只能查看篩選資料的使用者。

旁路攻擊是一種安全攻擊，根據從系統本身取得的資訊發動。如果攻擊者取得過多權限，就能發動旁路攻擊，並透過**觀察**或**搜尋**帳單、記錄或系統訊息，取得機密資料。

為降低這類風險，BigQuery 會隱藏所有查詢中，針對具有資料列層級安全性的資料表所產生的敏感統計資料。這些機密統計資料包括處理的位元組和分區數量、計費的位元組數量，以及查詢計畫階段。

*建議管理員不要將下列權限授予只能查看篩選資料的使用者，以免他們存取機密資料。*

| **權限** | **機密資料** |
| --- | --- |
| 專案擁有者 | 專案擁有者只能在稽核記錄中，查看已處理的位元組和相關資料。您無法從工作詳細資料查看計費中繼資料。沒有特定權限或角色可授予這項帳單中繼資料的檢視權限。 |
| BigQuery 資料編輯者、擁有者或檢視者角色 | 查看查詢的錯誤訊息。 |
| Cloud Billing 檢視者權限 | 查看 BigQuery 帳單。 |

**範例**

* 如果使用者在查詢具有資料列層級存取權政策的資料表時，反覆**觀察**查詢時間長度，就有可能推斷出資料列的值，而這些資料列原本可能受到資料列層級存取權政策的保護。這類攻擊需要對分區或分群欄中的一系列鍵值進行多次重複嘗試。雖然觀察或測量查詢時間時，會出現固有的雜訊，但攻擊者只要反覆嘗試，就能取得可靠的估計值。*如果您對這種保護層級較為敏感，建議您改用不同的資料表，隔離具有不同存取控管需求的資料列。*
* 攻擊者可以監控超出查詢工作限制 (例如計費位元組上限或自訂費用控制項) 時發生的錯誤，**搜尋**查詢處理的位元組。不過，這類攻擊需要大量查詢。
* 使用者可以透過重複查詢和**觀察** Cloud Billing 中的 BigQuery 帳單金額，推斷出可能受資料列層級存取政策保護的資料列值。這類攻擊需要對分區或分群欄中的一系列鍵值進行多次重複嘗試。*如果您對這類保護措施較為敏感，建議您限制帳單資料的查詢權限。*

*我們也建議管理員監控 Cloud 稽核記錄 (/bigquery/docs/reference/auditlogs)，查看具有資料列層級安全性的資料表是否有可疑活動，例如非預期的新增、修改和刪除資料列層級存取權政策。*

## 限制使用者授權，避免資料遭到竄改

**最佳做法：**請勿將資料表寫入權限授予只能查看篩選資料的使用者。

具備資料表寫入權限的使用者，可以使用 [`bq load` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_load)或 BigQuery Storage Write API (gRPC)，將資料插入資料表。這可讓具備寫入權限的使用者修改其他使用者的查詢結果。

*建議管理員為資料表寫入權限和資料列層級存取權政策，建立個別的 Google 群組。如果使用者只能查看篩選後的資料表結果，就不應具備篩選後資料表的寫入權限。*

## 重新建立資料列層級存取權政策時，避免不慎授予存取權

**最佳做法：**如果資料表只有一個資料列層級存取權政策，請勿使用 `CREATE OR REPLACE` 指令重新建立該政策。請先使用資料表存取控管功能，移除資料表的所有存取權，再視需要重新建立政策，然後重新啟用存取權。

首次在資料表新增資料列存取權政策時，系統會立即開始篩選查詢結果中的資料。移除資料表的最後一項資料列層級存取權政策時，即使您只是想重新建立資料列層級存取權政策，也可能不小心授予未經篩選的存取權，讓更多人可以存取資料。

*建議管理員在重新建立資料表的最後一個資料列層級存取權政策時，特別留意下列規範：*

1. 請先使用[資料表存取控管](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam?hl=zh-tw)功能，移除資料表的所有存取權。
2. 移除所有資料列層級存取權政策。
3. 重新建立資料列層級存取權政策。
4. 重新啟用資料表的存取權。

或者，您也可以先在資料表上建立新的資料列層級存取權政策，然後刪除不再需要的舊政策。

## 僅在組織內使用資料列層級安全性，不跨組織使用

**最佳做法：**僅在組織內使用資料列層級安全性。

請勿跨組織使用資料列層級安全性功能，以免資料因旁路攻擊而外洩，並進一步控管機密資料的存取權。

如要使用子查詢資料列層級存取權政策，請在組織或專案中建立及搜尋資料表。這可提高安全性並簡化 ACL 設定，因為被授權者必須具備政策中目標和參照資料表的 `bigquery.tables.getData` 權限，以及任何相關的[資料欄層級安全性](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro?hl=zh-tw)權限。

*建議您僅將資料列層級安全防護功能用於組織內部的安全性限制 (例如在組織/企業/公司內共用資料)，而非用於跨組織或公開安全性。*

**範例**

在組織外部，您對資料存取權的控管能力較低。在組織內，您可以控管哪些人有權存取查詢的帳單資訊，這些查詢是針對具有資料列層級存取權政策的資料表執行。帳單資訊是[旁路攻擊](#limit-side-channel-attacks)的媒介。

## 透過資料列層級存取政策管理 `Filtered Data Viewer` 角色

**最佳做法：**`bigquery.filteredDataViewer` 是透過資料列層級存取權政策授予的系統管理角色。只能透過資料列層級存取權政策管理角色。請勿透過 Identity and Access Management (IAM) 套用角色。

[建立資料列層級存取權政策](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security?hl=zh-tw#create-policy)時，系統會自動將 `bigquery.filteredDataViewer` 角色授予政策中的主體。您只能[使用 DDL 陳述式](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security?hl=zh-tw#examples)，在存取權政策中新增或移除主體。

*不得*透過 [IAM](https://docs.cloud.google.com/bigquery/access-control?hl=zh-tw) 將 `bigquery.filteredDataViewer` 角色授予較高層級的資源，例如資料表、資料集或專案。透過這種方式授予角色，使用者就能查看該範圍內「所有」資料列層級存取權政策定義的資料列，不受預期限制影響。雖然資料列層級存取權政策篩選器的聯集可能不會涵蓋整個資料表，但這種做法會帶來重大安全性風險，並破壞資料列層級安全性的目的。

建議您一律透過資料列層級存取權政策管理 `bigquery.filteredDataViewer` 角色。這種方法可確保主體以隱含且正確的方式，取得 `bigquery.filteredDataViewer` 角色，並遵循每項政策定義的篩選條件。

## 篩選器對分區資料欄的效能影響

**最佳做法：**請盡量避免建立會篩選分群和分區資料欄的資料列存取權政策。

資料列層級存取權政策篩選器不會參與[分區和分群資料表的查詢剪除](https://docs.cloud.google.com/bigquery/docs/using-row-level-security-with-features?hl=zh-tw#partitioned_and_clustered_tables)。

如果資料列層級存取權政策指定了分區資料欄，查詢就不會獲得查詢剪除的效能優勢。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-07 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-07 (世界標準時間)。"],[],[]]