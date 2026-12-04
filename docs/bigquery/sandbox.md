Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 使用沙箱試用 BigQuery

BigQuery 沙箱可讓您免付費探索部分 BigQuery 功能，確認 BigQuery 是否符合需求。不需提供信用卡資訊或為專案建立帳單帳戶，就能透過 BigQuery 沙箱體驗 BigQuery。如果已建立帳單帳戶，仍然可以使用免付費層級的 BigQuery 服務，無須支付費用。

您可透過沙箱免付費使用部分 BigQuery 功能，藉此熟悉 BigQuery。您可以透過 BigQuery 沙箱查看及查詢公開資料集，藉此評估 BigQuery。

Google Cloud 提供儲存在 BigQuery 中的公開資料集，並透過 [Google Cloud 公開資料集計畫](https://cloud.google.com/datasets?hl=zh-tw)開放給一般大眾使用。如要進一步瞭解如何使用公開資料集，請參閱「[BigQuery 公開資料集](https://docs.cloud.google.com/bigquery/public-data?hl=zh-tw)」。

---

如要直接在 Google Cloud 控制台中，按照這項工作的逐步指南操作，請按一下「Guide me」(逐步引導)：

[「Guide me」(逐步引導)](https://console.cloud.google.com/?walkthrough_id=bigquery--bigquery-quickstart-query-public-dataset&hl=zh-tw)

---

## 事前準備

### 啟用 BigQuery 沙箱

1. 前往 Google Cloud 控制台的「BigQuery Studio」。

   [前往 BigQuery Studio](https://console.cloud.google.com/bigquery?hl=zh-tw)

   您也可以在瀏覽器中輸入下列網址，在 Google Cloud 控制台中開啟 BigQuery：

   ```
   https://console.cloud.google.com/bigquery
   ```

   Google Cloud 控制台是圖形介面，可用來建立及管理 BigQuery 資源，以及執行 SQL 查詢。
2. 使用 Google 帳戶進行驗證，或建立新帳戶。
3. 在歡迎頁面執行下列操作：

   1. 在「Country」(國家/地區)，選取您所在的國家/地區。
   2. 在「Terms of Service」(服務條款) 部分，勾選核取方塊，表示您同意服務條款。
   3. 選用：如果系統詢問是否要接收電子郵件通知，請勾選核取方塊。
   4. 點按「同意並繼續」。
4. 按一下 [Create Project]。
5. 在「New Project」(新增專案) 頁面執行下列操作：

   1. 在「專案名稱」部分，輸入專案名稱。
   2. 在「Organization」(組織) 部分，選取組織。如果您不屬於任何組織，請選取「No organization」(無組織)。受管理帳戶 (例如與學術機構相關聯的帳戶) 必須選取機構。
   3. 如果系統要求您選取「Location」(位置)，請按一下「Browse」(瀏覽)，然後選取專案的位置。
   4. 點選「建立」。系統會將您重新導向至 Google Cloud 控制台中的「BigQuery」**BigQuery**頁面。

您已成功啟用 BigQuery 沙箱。「BigQuery」**BigQuery**頁面現在會顯示 BigQuery 沙箱通知：

## 限制

BigQuery 沙箱有下列限制：

* 所有 BigQuery [配額和限制](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)均適用。
* 終身儲存空間上限為 10 GiB。刪除資料後，這項配額不會退還。
* 您享有的免費運算限制與 BigQuery [免費方案](https://cloud.google.com/bigquery/pricing?hl=zh-tw#free-usage-tier)相同，每月可處理 1 TiB 的查詢資料。
* 所有 BigQuery [資料集](https://docs.cloud.google.com/bigquery/docs/datasets-intro?hl=zh-tw)都有[預設資料表到期時間](https://docs.cloud.google.com/bigquery/docs/updating-datasets?hl=zh-tw#table-expiration)，所有[資料表](https://docs.cloud.google.com/bigquery/docs/tables-intro?hl=zh-tw)、[檢視表](https://docs.cloud.google.com/bigquery/docs/views-intro?hl=zh-tw)和[分區](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw)都會在 60 天後自動到期。
* BigQuery 沙箱不支援多項 BigQuery 功能，包括但不限於下列功能：

  + [以串流方式傳輸資料](https://docs.cloud.google.com/bigquery/docs/write-api?hl=zh-tw)
  + [data manipulation language (DML) 陳述式](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language?hl=zh-tw)
  + [持續查詢](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction?hl=zh-tw)
  + [BigQuery 資料移轉服務](https://docs.cloud.google.com/bigquery/docs/dts-introduction?hl=zh-tw)
  + [版本專屬功能](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)

在未連結 Cloud Billing 帳戶的情況下執行不支援的功能，會傳回 [`billingNotEnabled` 錯誤](https://docs.cloud.google.com/bigquery/docs/troubleshoot-access-control?hl=zh-tw#ts-billing-not-enabled)。如要使用這些功能，請[從 BigQuery 沙箱升級](#upgrade)。

## 查看公開資料集

根據預設，BigQuery 公開資料集會直接顯示在 BigQuery Studio 中，位於名為 `bigquery-public-data` 的專案。在本教學課程中，您將查詢紐約市 Citi Bike 行程資料集。Citi Bike 是大型共享單車計畫，在曼哈頓、布魯克林、皇后區和澤西市共有 10,000 輛單車和 600 個站點。這個資料集包含 Citi Bike 自 2013 年 9 月推出以來的行程資料。

1. 前往 Google Cloud 控制台的「BigQuery Studio」。

   [前往 BigQuery Studio](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的「資料庫」「資料探索工具」：

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在**「Data」(資料)** 窗格中，按一下
   **「add Add data」(新增資料)**。
4. 在「Add data」(新增資料) 對話方塊中，按一下 「Public datasets」(公開資料集)。
5. 在「Marketplace」頁面的「Search Marketplace」欄位中，輸入 `NYC
   Citi Bike Trips` 縮小搜尋範圍。
6. 在搜尋結果中，點選「NYC Citi Bike Trips」。
7. 在「產品詳細資料」頁面，點選「查看資料集」。您可以在「Details」(詳細資料) 分頁查看資料集相關資訊。

## 查詢公開資料集

在下列步驟中，您會查詢 `citibike_trips` 資料表，找出紐約市 Citi Bike 行程公開資料集中，最受歡迎的 100 個 Citi Bike 站點。這項查詢會擷取車站的名稱和位置，以及從該車站出發的行程數量。

查詢會使用 [ST\_GEOGPOINT 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/geography_functions?hl=zh-tw#st_geogpoint)，根據每個車站的經度和緯度參數建立一個點，並在 `GEOGRAPHY` 欄中傳回該點。`GEOGRAPHY` 欄用於在整合式地理資料檢視器中生成熱視圖。

1. 在 Google Cloud 控制台開啟「BigQuery Studio」。

   [前往 BigQuery Studio](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 按一下 add\_box「SQL query」(SQL 查詢)。
3. 在查詢編輯器中輸入下列查詢：

   ```
   SELECT
     start_station_name,
     start_station_latitude,
     start_station_longitude,
     ST_GEOGPOINT(start_station_longitude, start_station_latitude) AS geo_location,
     COUNT(*) AS num_trips
   FROM
     `bigquery-public-data.new_york.citibike_trips`
   GROUP BY
     1,
     2,
     3
   ORDER BY
     num_trips DESC
   LIMIT
     100;
   ```

   如果查詢有效，系統就會顯示勾號和查詢處理的資料量。如果查詢無效，則會顯示驚嘆號和錯誤訊息。
4. 點選「Run」(執行)，
   **「Query results」(查詢結果)**
   部分會列出最熱門的車站。
5. 選用步驟：如要查看工作持續時間和查詢工作處理的資料量，請點選「Query results」(查詢結果) 專區中的「Job information」(工作資訊) 分頁標籤。
6. 切換至「Visualization」(圖表) 分頁。這個分頁會生成地圖，快速以視覺化方式呈現結果。
7. 在「視覺化圖表設定」面板中：

   1. 確認「圖表類型」已設為「地圖」。
   2. 確認「**地理位置資料欄**」已設為「**`geo_location`**」。
   3. 在「**資料欄**」部分，選擇「**`num_trips`**」
   4. 使用 add「Zoom in」(放大) 選項，顯示曼哈頓地圖。

## 從 BigQuery 沙箱升級

有了 BigQuery 沙箱，您就能免付費探索[部分 BigQuery 功能](#limitations)，想增加儲存空間和查詢功能時，只要從 BigQuery 沙箱升級即可。

如要升級，請按照下列步驟操作：

1. [啟用專案的計費功能](https://docs.cloud.google.com/billing/docs/how-to/modify-project?hl=zh-tw#enable_billing_for_a_project)。
2. 探索 [BigQuery 版本](https://docs.cloud.google.com/bigquery/docs/editions-intro?hl=zh-tw)，並決定適合您的定價模式。

從 BigQuery 沙箱升級後，請[更新 BigQuery 資源的預設到期時間](https://docs.cloud.google.com/bigquery/docs/updating-datasets?hl=zh-tw#table-expiration)，例如資料表、檢視表和分區。

## 清除所用資源

為了避免系統向您的 Google Cloud 帳戶收取本頁面所用資源的費用，請按照下列步驟操作。

### 刪除專案

如果您使用 [BigQuery 沙箱](https://docs.cloud.google.com/bigquery/docs/sandbox?hl=zh-tw)查詢公開資料集，則專案未啟用計費功能，您不需要刪除專案。

如要避免付費，最簡單的方法就是刪除您為了本教學課程所建立的專案。

刪除專案的方法如下：

**警告**：刪除專案會出現以下結果：

* **專案中的所有內容都會遭到刪除。**如果使用現有專案來進行本文中的任務，刪除專案將一併移除當中已完成的其他任務'。
* **自訂專案 ID 會消失。**當您之前建立這個專案時，可能建立了想要在日後使用的自訂專案 ID。如要保留使用該專案 ID 的網址 (例如 `appspot.com` 網址)，請刪除在該專案中選取的資源，而不是刪除整個專案。

如果打算探索多種架構、教學課程或快速入門導覽課程，重複使用專案可避免超出專案配額限制。

1. 前往 Google Cloud 控制台的「Manage resources」(管理資源) 頁面。

   [前往「Manage resources」(管理資源)](https://console.cloud.google.com/iam-admin/projects?hl=zh-tw)
2. 在專案清單中選取要刪除的專案，然後點選「Delete」(刪除)。
3. 在對話方塊中輸入專案 ID，然後按一下 [Shut down] (關閉) 以刪除專案。

## 後續步驟

* 如要進一步瞭解如何使用免付費層級的 BigQuery，請參閱「[免付費層級](https://cloud.google.com/bigquery/pricing?hl=zh-tw#free-tier)」。
* 瞭解如何[在 BigQuery 建立資料集、載入資料及查詢資料表](https://docs.cloud.google.com/bigquery/docs/quickstarts/load-data-console?hl=zh-tw)。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-02 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-02 (世界標準時間)。"],[],[]]