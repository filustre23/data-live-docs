Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 取得查詢效能深入分析

查詢的「執行圖」會以視覺化方式呈現 BigQuery 執行查詢的步驟。本文說明如何使用查詢執行圖診斷查詢效能問題，以及如何查看查詢效能深入分析。

BigQuery 提供強大的查詢效能，但也是複雜的分散式系統，有許多內部和外部因素會影響查詢速度。SQL 的宣告式特性也可能隱藏查詢執行的複雜性。這表示當查詢執行速度比預期或先前執行速度慢時，可能很難瞭解發生了什麼事。

查詢執行圖表提供動態圖形介面，可讓您檢查查詢計畫和查詢效能詳細資料。您可以查看任何執行中或已完成查詢的查詢執行圖。

您也可以使用查詢執行圖，取得查詢的效能深入分析。效能深入分析會提供最佳效能建議，協助您提高查詢效能。由於查詢效能涉及多個層面，效能深入分析可能只會顯示查詢效能的局部資訊，而非整體情況。

## 所需權限

如要使用查詢執行圖，您必須具備下列權限：

* `bigquery.jobs.get`
* `bigquery.jobs.listAll`

您可以透過下列 BigQuery 預先定義的身分與存取權管理 (IAM) 角色取得這些權限：

* `roles/bigquery.admin`
* `roles/bigquery.resourceAdmin`
* `roles/bigquery.resourceEditor`
* `roles/bigquery.resourceViewer`

## 執行圖結構

查詢執行圖表會在控制台中以圖形呈現查詢計畫。每個方塊代表查詢計畫中的一個[階段](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#stage-overview)，例如：

* **輸入**：從資料表讀取資料或選取特定資料欄
* **Join**：根據 `JOIN` 條件合併兩個資料表的資料
* **匯總**：執行 `SUM` 等計算
* **排序**：排列結果

階段是由[步驟](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#per-stage_step_information)組成，用於描述階段中每個 worker 執行的個別作業。點選階段即可開啟並查看步驟。階段也包含[相對和絕對時間資訊](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#per-stage_timing_classification)。階段名稱會總結執行的步驟。舉例來說，如果階段名稱包含 *join*，表示該階段的主要步驟是 `JOIN` 作業。如果階段名稱結尾為 `+`，表示該階段會執行其他重要步驟。例如，名稱中含有 `JOIN+` 的階段，代表該階段會執行彙整作業和其他重要步驟。

連接階段的線條代表階段之間的中介資料交換。BigQuery 會在階段執行期間，將中繼資料儲存在重組記憶體中。邊緣上的數字代表階段之間交換的預估資料列數。重組記憶體配額與分配給帳戶的運算單元數量相關。如果超過重組配額，重組記憶體可能會溢出至磁碟，導致查詢效能大幅降低。

## 查看查詢效能深入分析

### 控制台

請按照下列步驟查看查詢效能深入分析：

1. 在 Google Cloud 控制台開啟「BigQuery」頁面。

   [前往「BigQuery」頁面](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」窗格中，點選「工作記錄」。
4. 按一下「個人記錄」或「專案記錄」。
5. 在工作清單中，找出您感興趣的查詢工作。按一下 more\_vert「Actions」(動作)，然後選擇「View job in editor」(在編輯器中查看工作)。
6. 選取「Execution graph」(執行圖) 分頁標籤，查看查詢各階段的圖形表示法：

   如要判斷查詢階段是否有成效洞察，請查看顯示的圖示。如果階段有info\_outline資訊圖示，表示有效能深入分析。如果階段有 check\_circle\_outline 勾號圖示，則表示沒有。
7. 按一下階段，開啟階段詳細資料窗格，即可查看下列資訊：

   * 階段的[查詢計畫資訊](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#query_plan_information)。
   * 在階段中執行的[步驟](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#per-stage_step_information)。
   * 任何適用的成效洞察。
8. 選用：如要檢查執行中的查詢，請按一下 sync「Sync」(同步)，更新執行圖表，反映查詢的目前狀態。
9. 選用：如要在圖表上醒目顯示持續時間最長的階段，請按一下「Highlight top stages by duration」(醒目顯示持續時間最長的階段)。
10. 選用：如要依圖表上使用的運算單元時間醒目顯示主要階段，請按一下「Highlight top stages by processing」(醒目顯示處理時間最長的階段)。
11. 選用：如要在圖表上加入重組重新分配階段，請按一下「Show shuffle redistribution stages」(顯示重組重新分配階段)。

    使用這個選項，即可顯示預設執行圖中隱藏的重新分區和合併階段。

    重新分區和合併階段會在查詢執行期間導入，用於改善處理查詢的工作站之間的資料分布。由於這些階段與查詢文字無關，因此會隱藏，以簡化顯示的查詢計畫。

如果查詢有效能迴歸問題，系統也會在查詢的「Job Information」(工作資訊) 分頁中顯示效能深入分析：

### SQL

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中輸入下列陳述式：

   ```
   SELECT
     `bigquery-public-data`.persistent_udfs.job_url(
       project_id || ':us.' || job_id) AS job_url,
     query_info.performance_insights
   FROM
     `region-REGION_NAME`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
   WHERE
     DATE(creation_time) >= CURRENT_DATE - 30 -- scan 30 days of query history
     AND job_type = 'QUERY'
     AND state = 'DONE'
     AND error_result IS NULL
     AND statement_type != 'SCRIPT'
     AND EXISTS ( -- Only include queries which had performance insights
       SELECT 1
       FROM UNNEST(
         query_info.performance_insights.stage_performance_standalone_insights
       )
       WHERE
         slot_contention
         OR insufficient_shuffle_quota
         OR bi_engine_reasons IS NOT NULL
         OR high_cardinality_joins IS NOT NULL
         OR partition_skew IS NOT NULL
       UNION ALL
       SELECT 1
       FROM UNNEST(
         query_info.performance_insights.stage_performance_change_insights
       )
       WHERE input_data_change.records_read_diff_percentage IS NOT NULL
     );
   ```
3. 按一下「play\_circle 執行」。

如要進一步瞭解如何執行查詢，請參閱「[執行互動式查詢](https://docs.cloud.google.com/bigquery/docs/running-queries?hl=zh-tw#queries)」。

### API

您可以呼叫 [`jobs.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/list?hl=zh-tw) API 方法，並檢查傳回的 [`JobStatistics2`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job?hl=zh-tw#JobStatistics2) 資訊，以非圖形格式取得查詢效能深入分析。

## 解讀查詢效能深入分析

本節將進一步說明效能深入分析的意義，以及如何解決相關問題。

效能深入分析資訊適用於兩種對象：

* 分析師：在專案中執行查詢。您想瞭解為什麼先前執行的查詢速度突然變慢，並取得提升查詢效能的提示。您具備「[必要權限](#required_permissions)」一節所述的權限。
* 資料湖泊或資料倉儲管理員：管理組織的 BigQuery 資源和預留項目。您具備與 [BigQuery 管理員角色](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bigquery.admin)相關聯的權限。

以下各節將根據您扮演的角色，說明如何處理收到的效能深入分析。

### 運算單元爭用情況

執行查詢時，BigQuery 會嘗試將查詢所需的工作拆分為多個「工作」。工作是指輸入和輸出階段的單一資料片段。單一運算單元會挑選工作，並執行該階段的資料切片。理想情況下，BigQuery [運算單元](https://docs.cloud.google.com/bigquery/docs/slots?hl=zh-tw)會平行執行這些工作，以達到高效能。如果查詢有多項工作準備開始執行，但 BigQuery 無法取得足夠的可用運算單元來執行這些工作，就會發生運算單元爭用情形。

#### 分析人員應採取的行動

請按照「[減少查詢處理的資料](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-communication?hl=zh-tw)」中的指引，減少查詢處理的資料。

#### 管理員應採取的行動

請採取下列行動，增加可用運算單元或減少運算單元用量：

* 如果您使用 BigQuery 的[隨選定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#on_demand_pricing)，查詢會使用共用運算單元集區。建議您改為購買[預留項目](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)，採用[以運算資源為基礎的分析定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#capacity_compute_analysis_pricing)。預留項目可讓您為組織的查詢預留專屬運算單元。
* 如果您使用 BigQuery 預留項目，請確認指派給執行查詢專案的預留項目有足夠的運算單元。在下列情況下，預留項目可能沒有足夠的運算單元：

  + 其他工作正在使用預留項目運算單元。您可以使用[管理員資源圖表](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts?hl=zh-tw)，查看貴組織如何使用預留項目。
  + 預留項目指派的運算單元數量不足，無法快速執行查詢。您可以使用[運算單元估算工具](https://docs.cloud.google.com/bigquery/docs/slot-estimator?hl=zh-tw)，估算預留項目的大小，以便有效率地處理查詢工作。

  如要解決這個問題，請嘗試下列任一方法：

  + 為該預留項目新增更多運算單元 (基準運算單元或預留項目運算單元數量上限)。
  + 建立額外的預留項目，並指派給執行查詢的專案。
  + 將資源密集型查詢分散到預留項目內的不同時間，或分散到不同的預留項目。
* 確認要查詢的資料表已[分群](https://docs.cloud.google.com/bigquery/docs/clustered-tables?hl=zh-tw)。分群功能可確保 BigQuery 快速讀取含有相關資料的資料欄。
* 確認要查詢的資料表已[分區](https://docs.cloud.google.com/bigquery/docs/partitioned-tables?hl=zh-tw)。如果是未分區的資料表，BigQuery 會讀取整個資料表。將資料表分區，可確保您只查詢感興趣的資料表子集。

### 重組配額不足

執行查詢前，BigQuery 會[將查詢邏輯拆分為多個*階段*](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#background)。BigQuery 運算單元會執行每個階段的工作。當運算單元完成階段工作的執行作業時，會將中繼結果儲存在[重組](https://cloud.google.com/blog/products/bigquery/in-memory-query-execution-in-google-bigquery?hl=zh-tw)中。查詢的後續階段會從重組讀取資料，繼續執行查詢。如果需要寫入重組的資料量超過重組容量，就會發生重組配額不足的情況。

#### 分析人員應採取的行動

與運算單元爭用類似，減少查詢處理的資料量，可能會降低重組用量。如要這麼做，請按照「[減少查詢處理的資料](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-communication?hl=zh-tw)」一文中的指引操作。

SQL 中的某些作業往往會更廣泛地使用重組，尤其是 [`JOIN` 作業](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw#join_types)和 [`GROUP BY` 子句](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw#group_by_clause)。盡可能減少這些作業中的資料量，或許能降低重組用量。

#### 管理員應採取的行動

採取下列行動，減少重組配額爭用情形：

* 與運算單元爭用類似，如果您使用 BigQuery 的[隨選定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#on_demand_pricing)，查詢會使用共用的運算單元集區。建議您改為購買[預留項目](https://docs.cloud.google.com/bigquery/docs/reservations-intro?hl=zh-tw)，採用[以運算資源為基礎的分析定價](https://cloud.google.com/bigquery/pricing?hl=zh-tw#capacity_compute_analysis_pricing)。預留項目可為專案查詢提供專屬運算單元和重組容量。
* 如果使用 BigQuery 預留項目，運算單元會隨附專屬重組容量。如果預留項目執行的某些查詢大量使用重組，可能會導致其他平行執行的查詢無法取得足夠的重組容量。如要找出哪些工作大量使用重組容量，請查詢 [`INFORMATION_SCHEMA.JOBS_TIMELINE` 檢視表](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline?hl=zh-tw)中的 `period_shuffle_ram_usage_ratio` 欄。

  如要解決這個問題，請嘗試下列一或多個解決方案：

  + 為該預留項目新增更多運算單元。
  + 建立額外的預留項目，並指派給執行查詢的專案。
  + 在保留項目內或不同保留項目之間，分散重組密集型查詢。

如需其他疑難排解資訊，請參閱 BigQuery 疑難排解頁面的「[重組大小限制錯誤](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas?hl=zh-tw#ts-shuffle-limit-errors)」一節。

### 資料輸入規模調整

如果收到這項成效洞察，表示查詢讀取的指定輸入資料表資料量，比上次執行查詢時多出至少 50%。您可以使用[資料表變更記錄](https://docs.cloud.google.com/bigquery/docs/change-history?hl=zh-tw)，查看查詢中使用的任何資料表大小最近是否有所增加。

#### 分析人員應採取的行動

請按照「[減少查詢處理的資料](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-communication?hl=zh-tw)」中的指引，減少查詢處理的資料。

### 高基數彙整

如果查詢包含彙整，且彙整兩側都有非不重複索引鍵，則輸出資料表的大小可能會遠大於任一輸入資料表的大小。這項洞察指出輸出列與輸入列的比率偏高，並提供這些資料列數量的相關資訊。

#### 分析人員應採取的行動

請檢查彙整條件，確認輸出資料表的大小增加是否符合預期。避免使用 [cross join](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw#cross_join)。如果必須使用 cross join，請嘗試使用 `GROUP BY` 子句預先匯總結果，或使用 window 函式。詳情請參閱「[在使用 `JOIN` 之前減少資料](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-communication?hl=zh-tw#reduce_data_before_using_a_join)」。

### 分區偏差

資料分布不均可能會導致查詢執行速度緩慢。執行查詢時，BigQuery 會將資料分割成小區塊，以便平行處理。如果資料在這些分區中分布不均，通常是因為 join 或分組索引鍵中經常出現的值，導致某些分區明顯大於其他分區，就會發生偏斜。由於單一運算單元會處理整個分區，且無法分擔工作，因此過大的分區可能會降低處理速度、導致「超出資源」錯誤，在極端情況下甚至會導致運算單元停止運作。

執行 `JOIN` 作業時，BigQuery 會根據彙整索引鍵，對彙整作業左側和右側的資料進行分區。如果分區過大，BigQuery 會嘗試重新平衡資料。如果偏斜過於嚴重，無法完全重新平衡，系統會在執行圖的 `JOIN` 階段新增分區偏斜洞察。

#### 找出分區偏斜

在 BigQuery Studio 中，使用「Execution graph」(執行圖) 分頁，找出查詢的哪個階段發生分區偏斜。洞察資訊會在階段中標示。您可以從階段詳細資料中，判斷查詢文字的相關部分和正在處理的資料表。詳情請參閱「[瞭解含有查詢文字的步驟](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation?hl=zh-tw#query_text_heatmap)」。

**範例**

下列查詢會將存放區資訊與檔案資訊彙整。如果某些存放區的檔案數量遠多於其他存放區，就可能發生偏斜。

```
SELECT r.repo_name, COUNT(f.path) AS file_count
FROM `bigquery-public-data.github_repos.sample_repos` AS r
JOIN `bigquery-public-data.github_repos.sample_files` AS f
  ON r.repo_name = f.repo_name
WHERE r.watch_count > 10
GROUP BY r.repo_name
```

彙整索引鍵為 `repo_name`。在 `sample_repos` 資料表中，`repo_name` 應為不重複值。不過，在 `sample_files` 資料表中，`repo_name` 可以出現多次。如果 `sample_files` 中有少數 `repo_name` 值出現的頻率過高，就會造成資料偏斜。

如要確認是否存在資料偏斜，請分析較大資料表 (在本例中為 `sample_files`) 中彙整索引鍵的分佈情形。執行下列查詢，評估 `repo_name` 的分布情形：

```
SELECT repo_name, COUNT(*) AS occurrences
FROM `bigquery-public-data.github_repos.sample_files`
GROUP BY repo_name
ORDER BY occurrences DESC
```

如果是非常大的資料表，請使用 [`APPROX_TOP_COUNT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/approximate_aggregate_functions?hl=zh-tw#approx_top_count) 函式，有效率地估算最常出現的值。

```
SELECT APPROX_TOP_COUNT(repo_name, 100)
FROM `bigquery-public-data.github_repos.sample_files`
```

如果熱門值的計數比其他值高出好幾個數量級，就表示資料偏斜。

#### 減少分區偏斜

您可以採用下列策略來解決分區偏斜問題：

* **盡早篩選資料**。在查詢中盡早套用篩選器，減少處理的資料量。這樣一來，與偏斜鍵相關聯的資料列數量，在到達 `JOIN` 或 `GROUP BY` 等作業前就會減少。
* **分割查詢以隔離偏斜索引鍵**。如果偏斜是由少數特定鍵值造成，類似於上述範例中的 `repo_name` 欄位，請考慮分割查詢。將偏斜鍵的資料與其餘資料分開處理，然後使用 `UNION ALL` 合併結果。

  **範例**：隔離常用金鑰。

  ```
  -- Query for the skewed key
  SELECT r.repo_name, COUNT(f.path) AS file_count
  FROM `bigquery-public-data.github_repos.sample_repos` AS r
  JOIN `bigquery-public-data.github_repos.sample_files` AS f
    ON r.repo_name = f.repo_name
  WHERE r.watch_count > 10 AND r.repo_name = 'popular_repo'
  GROUP BY r.repo_name

  UNION ALL

  -- Query for all other keys
  SELECT r.repo_name, COUNT(f.path) AS file_count
  FROM `bigquery-public-data.github_repos.sample_repos` AS r
  JOIN `bigquery-public-data.github_repos.sample_files` AS f
    ON r.repo_name = f.repo_name
  WHERE r.watch_count > 10 AND r.repo_name != 'popular_repo'
  GROUP BY r.repo_name
  ```
* **處理 `NULL` 和預設值**：造成偏斜的常見原因，是索引鍵資料欄中含有大量 `NULL` 或空字串值的資料列。如果不需要分析這些資料列，請在 `JOIN` 或 `GROUP BY` 之前使用 `WHERE` 子句篩除。
* **重新排序作業**：在有多個 join 的查詢中，順序可能很重要。如果可以，請在查詢初期執行可大幅減少資料列數的彙整作業。
* **使用近似函式**：匯總偏斜資料時，請考量是否能接受近似結果。相較於 [`COUNT(DISTINCT)`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions?hl=zh-tw#count) 等精確函式，[`APPROX_COUNT_DISTINCT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/approximate_aggregate_functions?hl=zh-tw#approx_count_distinct) 等函式對資料偏斜的容忍度較高。

## 解讀查詢階段資訊

除了使用[查詢效能深入分析](#interpret_query_performance_insights)，您也可以在查看查詢階段詳細資料時，參考下列指南，判斷查詢是否有問題：

* 如果一或多個階段的「Wait ms」(等待毫秒數) 值高於先前的查詢執行作業：
  + 確認您是否有足夠的[運算單元](https://docs.cloud.google.com/bigquery/docs/slots?hl=zh-tw)來處理工作負載。如果沒有，請在執行耗用大量資源的查詢時進行負載平衡，以免查詢彼此競爭。
  + 如果「Wait ms」值高於單一階段的值，請查看前一個階段，確認是否出現瓶頸。如果查詢涉及的資料表資料或結構定義有重大變更，可能會影響查詢效能。
* 如果某個階段的「Shuffle output bytes」(重組輸出位元組) 值高於先前執行的查詢，或高於前一個階段，請評估該階段處理的步驟，看看是否有任何步驟產生了異常大量的資料。常見原因之一是步驟處理 [`INNER JOIN`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=zh-tw#inner_join) 時，彙整作業兩側有重複的鍵。這可能會傳回超乎預期的大量資料。
* 使用執行圖，依時間長度和處理作業查看主要階段。請考量產生的資料量，以及是否與查詢中參照的資料表大小相稱。如果不是，請查看這些階段的步驟，看看是否有任何步驟可能會產生非預期的臨時資料量。

## 後續步驟

* 請參閱[查詢最佳化指南](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-overview?hl=zh-tw)，瞭解如何提高查詢效能。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-09 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-09 (世界標準時間)。"],[],[]]