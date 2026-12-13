Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# 避免過度配適

訓練 BigQuery ML 模型時，常見的錯誤是[過度配適](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#overfitting)。過度配適是指模型與訓練資料過於吻合，導致處理新資料時成效不佳。BigQuery ML 支援兩種防止過度配適的方法：[提早停止](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#early_stopping)和[正規化](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#regularization)。

如要瞭解如何修改下列選項，請參閱 [`CREATE MODEL` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create?hl=zh-tw#model_option_list)。

## 提早中止訓練

在 BigQuery ML 中，提早停止是預設的過度配適預防選項。啟用提早中止訓練功能後，系統會在訓練期間監控[保留資料](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#holdout_data)的[損失](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#loss)，並在最新疊代的損失改善程度低於門檻時停止訓練。由於訓練期間不會使用保留資料，因此可以有效估算模型在新資料上的損失。`early_stop`、`min_rel_progress`、`data_split_method` 和 `data_split_eval_fraction` 選項可控制提早停止的行為。

## 正規化

正則化可防止[模型權重](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#weight)過大，避免模型與訓練資料過於相符。BigQuery ML 支援兩種控制模型權重大小的方法：[L1 正規化](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#L1_regularization)和 [L2 正規化](https://developers.google.com/machine-learning/glossary/?hl=zh-tw#L2_regularization)。

根據預設，`l1_reg` 和 `l2_reg` 的值為零，這會停用正規化。在某些資料集上，為 `l1_reg` 和 `l2_reg` 設定正值，可提升訓練模型在新資料上的成效。正規化參數的最佳值通常是透過反覆試驗找出，而且通常會嘗試多個數量級的值 (例如 0.01、0.1、1、10 和 100)。

以下是使用正規化的一般建議：

* 如果您正在測試正規化參數，請嘗試停用提早停止功能，以便清楚瞭解正規化的效果。
* 如果特徵數量大於訓練集大小，請嘗試使用較大的正規化參數值。如果每項特徵只有少數觀測值，過度配適的風險會更高。
* 如果您擔心許多特徵可能與預測標籤無關，請嘗試將 `l1_reg` 設為大於 `l2_reg`，反之亦然。[理論證據](http://www.robotics.stanford.edu/%7Eang/papers/icml04-l1l2.ps)顯示，當許多特徵不相關時，L1 正規化效果較佳。

L1 正則化的另一個好處是，它傾向於將許多模型權重設為零，這有助於找出最相關的特徵，並訓練精簡的模型。

## 後續步驟

* 如需 BigQuery ML 的總覽，請參閱 [BigQuery ML 簡介](https://docs.cloud.google.com/bigquery/docs/bqml-introduction?hl=zh-tw)。
* 如要開始使用 BigQuery ML，請參閱「[在 BigQuery ML 中建立機器學習模型](https://docs.cloud.google.com/bigquery/docs/create-machine-learning-model?hl=zh-tw)」。
* 如要進一步瞭解如何使用模型，請參閱：
  + [取得模型中繼資料](https://docs.cloud.google.com/bigquery/docs/getting-model-metadata?hl=zh-tw)
  + [列出模型](https://docs.cloud.google.com/bigquery/docs/listing-models?hl=zh-tw)
  + [更新模型中繼資料](https://docs.cloud.google.com/bigquery/docs/updating-model-metadata?hl=zh-tw)
  + [管理模型](https://docs.cloud.google.com/bigquery/docs/managing-models?hl=zh-tw)





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-11 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-11 (世界標準時間)。"],[],[]]