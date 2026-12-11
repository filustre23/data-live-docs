Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [指南](https://docs.cloud.google.com/bigquery/docs/introduction?hl=zh-tw)

提供意見

# 使用 ONNX 格式的 Transformer 模型生成嵌入 透過集合功能整理內容 您可以依據偏好儲存及分類內容。

在本教學課程中，您將使用 [Hugging Face Optimum CLI](https://huggingface.co/docs/optimum-onnx/onnx/overview)，將 `sentence-transformers/all-MiniLM-L6-v2` 模型匯出為 [Open Neural Network Exchange (ONNX)](https://onnx.ai) 格式。您可以使用 [`CREATE MODEL` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-onnx?hl=zh-tw)，將 ONNX 模型匯入 BigQuery。最後，您可以使用 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)，透過匯入的 ONNX 模型生成嵌入。

本教學課程使用 [`sentence-transformers/all-MiniLM-L6-v2` 模型](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)。這個句子轉換器模型以快速、有效率地生成句子嵌入而聞名。句子嵌入可擷取文字的潛在含義，進而執行語意搜尋、分群和句子相似度等工作。

ONNX 提供統一格式，可用於表示任何機器學習 (ML) 架構。BigQuery ML 支援 ONNX，可讓您執行下列操作：

* 使用偏好的架構訓練模型。
* 將模型轉換為 ONNX 模型格式。
* 將 ONNX 模型匯入 BigQuery，並使用 BigQuery ML 進行預測。

## 目標

* 將 `sentence-transformers/all-MiniLM-L6-v2` 模型匯出為 ONNX。
* 將 ONNX 模型匯入 BigQuery。
* 使用 `ML.PREDICT` 函式，透過匯入的 ONNX 模型生成嵌入。

## 費用

在本文件中，您會使用下列 Google Cloud計費元件：

* [BigQuery](https://cloud.google.com/bigquery/pricing?hl=zh-tw)
* [BigQuery ML](https://cloud.google.com/bigquery/pricing?hl=zh-tw#bigquery-ml-pricing)
* [Cloud Storage](https://cloud.google.com/storage/pricing?hl=zh-tw)

您可以使用 [Pricing Calculator](https://docs.cloud.google.com/products/calculator?hl=zh-tw)，根據預測用量估算費用。

初次使用 Google Cloud 的使用者可能符合[免費試用期](https://docs.cloud.google.com/free?hl=zh-tw)資格。

完成本文所述工作後，您可以刪除建立的資源，避免繼續計費，詳情請參閱「[清除所用資源](#clean-up)」。

## 事前準備

- 登入 Google Cloud 帳戶。如果您未曾使用過 Google Cloud，歡迎[建立帳戶](https://console.cloud.google.com/freetrial?hl=zh-tw)，親自體驗實際使用我們產品的成效。新客戶還能獲得價值 $300 美元的免費抵免額，用於執行、測試及部署工作負載。
- In the Google Cloud console, on the project selector page,
  select or create a Google Cloud project.

  **Roles required to select or create a project**

  * **Select a project**: Selecting a project doesn't require a specific
    IAM role—you can select any project that you've been
    granted a role on.
  * **Create a project**: To create a project, you need the Project Creator role
    (`roles/resourcemanager.projectCreator`), which contains the
    `resourcemanager.projects.create` permission. [Learn how to grant
    roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).
  **Note**: If you don't plan to keep the
  resources that you create in this procedure, create a project instead of
  selecting an existing project. After you finish these steps, you can
  delete the project, removing all resources associated with the project.

  [Go to project selector](https://console.cloud.google.com/projectselector2/home/dashboard?hl=zh-tw)

- In the Google Cloud console, on the project selector page,
  select or create a Google Cloud project.

  **Roles required to select or create a project**

  * **Select a project**: Selecting a project doesn't require a specific
    IAM role—you can select any project that you've been
    granted a role on.
  * **Create a project**: To create a project, you need the Project Creator role
    (`roles/resourcemanager.projectCreator`), which contains the
    `resourcemanager.projects.create` permission. [Learn how to grant
    roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw).
  **Note**: If you don't plan to keep the
  resources that you create in this procedure, create a project instead of
  selecting an existing project. After you finish these steps, you can
  delete the project, removing all resources associated with the project.

  [Go to project selector](https://console.cloud.google.com/projectselector2/home/dashboard?hl=zh-tw)

1. 確認 Google Cloud 專案[已啟用計費功能](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled?hl=zh-tw#confirm_billing_is_enabled_on_a_project)。
2. 啟用 BigQuery 和 Cloud Storage API (如果尚未啟用)。

   **啟用 API 所需的角色**

   如要啟用 API，您必須具備 `serviceusage.services.enable` 權限。如果您建立了專案，可能已透過擁有者角色 (`roles/owner`) 取得這項權限。否則，您可以透過 Service Usage 管理員角色 (`roles/serviceusage.serviceUsageAdmin`) 取得這項權限。[瞭解如何授予角色](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)。

   [啟用 API](https://console.cloud.google.com/apis/enableflow?apiid=bigquery.googleapis.com%2Cstorage-component.googleapis.com&hl=zh-tw)
3. 請確認您具備[必要權限](#required_permissions)，可執行本文件中的工作。

### 必要的角色

如要取得完成本教學課程所需的權限，請要求管理員在專案中授予您下列 IAM 角色：

* 建立資料集、資料表和模型，以及執行 BigQuery 工作：[BigQuery Studio 管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery?hl=zh-tw#bigquery.studioAdmin) (`roles/bigquery.studioAdmin`)
* 建立 Cloud Storage bucket 並建立儲存空間物件 (如果您手動將轉換器模型檔案轉換為 ONNX)：[Storage 管理員](https://docs.cloud.google.com/iam/docs/roles-permissions/storage?hl=zh-tw#storage.admin) (`roles/storage.admin`)

如要進一步瞭解如何授予角色，請參閱「[管理專案、資料夾和組織的存取權](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access?hl=zh-tw)」。

您或許也能透過[自訂角色](https://docs.cloud.google.com/iam/docs/creating-custom-roles?hl=zh-tw)或其他[預先定義的角色](https://docs.cloud.google.com/iam/docs/roles-overview?hl=zh-tw#predefined)，取得必要權限。

如果您建立新專案，您就是專案擁有者，並會獲得完成本教學課程所需的所有必要 Identity and Access Management (IAM) 權限。

如要進一步瞭解 BigQuery 的 IAM 權限，請參閱「[IAM 權限](https://docs.cloud.google.com/bigquery/docs/access-control?hl=zh-tw#bq-permissions)」。

## 選用：手動將轉換器模型檔案轉換為 ONNX

如要手動將 `sentence-transformers/all-MiniLM-L6-v2` 模型和權杖化工具轉換為 ONNX，請按照下列各節的步驟操作。或者，您也可以使用 `gs://cloud-samples-data` Cloud Storage bucket 中的範例檔案。這個 bucket 中的檔案已轉換。如果使用範例檔案，請跳至「[建立資料集](#create_a_dataset)」。

如果選擇手動轉換檔案，您必須具備已安裝 Python 的本機指令列環境。如要進一步瞭解如何安裝 Python，請參閱 [Python 下載](https://www.python.org/downloads/)。

### 將 Transformer 模型匯出為 ONNX 格式

使用 Hugging Face Optimum CLI，將 `sentence-transformers/all-MiniLM-L6-v2` 模型匯出至 ONNX。如要進一步瞭解如何使用 Optimum CLI 匯出模型，請參閱「[使用 `optimum.exporters.onnx` 將模型匯出至 ONNX](https://huggingface.co/docs/optimum-onnx/onnx/usage_guides/export_a_model#exporting-a-model-to-onnx-using-the-cli)」。

如要匯出模型，請開啟指令列環境，並按照下列步驟操作：

1. 安裝 Optimum CLI：

   ```
   pip install optimum[onnx]
   ```
2. 匯出模型：

   ```
   optimum-cli export onnx \
       --model sentence-transformers/all-MiniLM-L6-v2 \
       --task sentence-similarity \
       --opset 17 all-MiniLM-L6-v2/
   ```

   `--model` 引數會指定 Hugging Face 模型 ID。`--opset` 引數會指定 ONNXRuntime 程式庫版本，並設為 `17`，以維持與 BigQuery 支援的 ONNXRuntime 程式庫相容。

模型檔案會匯出至 `all-MiniLM-L6-v2` 目錄，並命名為 `model.onnx`。

### 對 Transformer 模型套用量化

使用 Optimum CLI 對匯出的轉換器模型套用量化，縮減模型大小並加快推論速度。詳情請參閱「[量化](https://huggingface.co/docs/optimum-onnx/onnxruntime/usage_guides/quantization)」。

如要對模型套用量化，請執行下列指令：

```
optimum-cli onnxruntime quantize \
    --onnx_model all-MiniLM-L6-v2/ \
    --avx512_vnni -o all-MiniLM-L6-v2_quantized
```

量化模型檔案會匯出至 `all-MiniLM-L6-v2_quantized` 目錄，並命名為 `model_quantized.onnx`。

### 將 tokenizer 轉換為 ONNX

如要使用 ONNX 格式的轉換器模型生成嵌入，通常會使用[權杖化工具](https://huggingface.co/docs/transformers/en/main_classes/tokenizer)，為模型產生兩個輸入內容：[`input_ids`](https://huggingface.co/docs/transformers/glossary#input-ids) 和 [`attention_mask`](https://huggingface.co/docs/transformers/glossary#attention-mask)。

如要產生這些輸入內容，請使用 [`onnxruntime-extensions`](https://github.com/microsoft/onnxruntime-extensions) 程式庫，將 `sentence-transformers/all-MiniLM-L6-v2` 模型的 tokenizer 轉換為 ONNX 格式。轉換符記工具後，您可以直接對原始文字輸入內容執行符記化，產生 ONNX 預測結果。

如要轉換詞元分析器，請在指令列中按照下列步驟操作：

1. 安裝 Optimum CLI：

   ```
   pip install optimum[onnx]
   ```
2. 使用您選擇的文字編輯器，建立名為 `convert-tokenizer.py` 的檔案。以下範例使用 nano 文字編輯器：

   ```
   nano convert-tokenizer.py
   ```
3. 複製下列 Python 指令碼，並貼到 `convert-tokenizer.py` 檔案中：

   ```
   from onnxruntime_extensions import gen_processing_models

   # Load the Huggingface tokenizer
   tokenizer = AutoTokenizer.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")

   # Export the tokenizer to ONNX using gen_processing_models
   onnx_tokenizer_path = "tokenizer.onnx"

   # Generate the tokenizer ONNX model, and set the maximum token length.
   # Ensure 'max_length' is set to a value less than the model's maximum sequence length, failing to do so will result in error during inference.
   tokenizer_onnx_model = gen_processing_models(tokenizer, pre_kwargs={'max_length': 256})[0]

   # Modify the tokenizer ONNX model signature.
   # This is because certain tokenizers don't support batch inference.
   tokenizer_onnx_model.graph.input[0].type.tensor_type.shape.dim[0].dim_value = 1

   # Save the tokenizer ONNX model
   with open(onnx_tokenizer_path, "wb") as f:
     f.write(tokenizer_onnx_model.SerializeToString())
   ```
4. 儲存 `convert-tokenizer.py` 檔案。
5. 如要轉換 tokenizer，請執行 Python 指令碼：

   ```
   python convert-tokenizer.py
   ```

轉換後的 tokenizer 會匯出至 `all-MiniLM-L6-v2_quantized` 目錄，並命名為 `tokenizer.onnx`。

### 將轉換後的模型檔案上傳至 Cloud Storage

轉換 Transformer 模型和權杖化工具後，請執行下列操作：

* [建立 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets?hl=zh-tw)，用於儲存轉換後的檔案。
* [將轉換後的 Transformer 模型和 tokenizer 檔案上傳至 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/uploading-objects?hl=zh-tw)。

## 建立資料集

如要建立 BigQuery 資料集，請選取下列其中一個選項：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery」頁面。

   [前往「BigQuery」](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 點選左側窗格中的 explore「Explorer」。

   如果沒有看到左側窗格，請按一下 last\_page「Expand left pane」(展開左側窗格)，開啟窗格。
3. 在「Explorer」中展開專案，然後點選「資料集」。
4. 在「Datasets」(資料集) 頁面，按一下add「Create dataset」(建立資料集)。
5. 在「建立資料集」窗格中，執行下列操作：

   * 在「Dataset ID」(資料集 ID) 中輸入 `bqml_tutorial`。
   * 在「資料位置」部分，選取「US」。

   其餘設定均保留預設值。
6. 點選「建立資料集」。

### bq

如要建立新的資料集，請使用 [`bq mk --dataset` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#mk-dataset)。

1. 建立名為 `bqml_tutorial` 的資料集，並將資料位置設為 `US`：

   ```
   bq mk --dataset \
     --location=US \
     --description "BigQuery ML tutorial dataset." \
     bqml_tutorial
   ```
2. 確認資料集已建立：

   ```
   bq ls
   ```

### API

使用定義的[資料集資源](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets?hl=zh-tw)呼叫 [`datasets.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/insert?hl=zh-tw) 方法：

```
{
  "datasetReference": {
     "datasetId": "bqml_tutorial"
  }
}
```

### BigQuery DataFrames

在試用這個範例之前，請先按照「[使用 BigQuery DataFrames 的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/dataframes-quickstart?hl=zh-tw)」中的 BigQuery DataFrames 設定操作說明進行操作。詳情請參閱 [BigQuery DataFrames 參考文件](https://docs.cloud.google.com/python/docs/reference/bigframes/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。
詳情請參閱「[為本機開發環境設定 ADC](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment?hl=zh-tw)」。

```
import google.cloud.bigquery

bqclient = google.cloud.bigquery.Client()
bqclient.create_dataset("bqml_tutorial", exists_ok=True)
```

## 將 ONNX 模型匯入 BigQuery

將轉換後的 tokenizer 和句子轉換器模型匯入為 BigQuery ML 模型。

選取下列選項之一：

### 控制台

1. 前往 Google Cloud 控制台的「BigQuery Studio」頁面。

   [前往工作室](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中，執行下列 `CREATE MODEL` 陳述式，建立 `tokenizer` 模型：

   ```
    CREATE OR REPLACE MODEL `bqml_tutorial.tokenizer`
     OPTIONS (MODEL_TYPE='ONNX',
      MODEL_PATH='TOKENIZER_BUCKET_PATH');
   ```

   將 `TOKENIZER_BUCKET_PATH` 替換為您上傳至 Cloud Storage 的模型路徑。如果您使用範例模型，請將 `TOKENIZER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/tokenizer.onnx`。

   作業完成後，「Query results」(查詢結果) 窗格中會顯示類似以下的訊息：`Successfully created model named tokenizer`。
3. 點選「前往模型」，開啟「詳細資料」窗格。
4. 如要查看模型輸入和「Label Column」(標籤欄) 中的模型輸出，請查看「Feature Columns」(特徵欄) 部分：
5. 如要建立 `all-MiniLM-L6-v2` 模型，請在查詢編輯器中執行下列 `CREATE MODEL` 陳述式：

   ```
    CREATE OR REPLACE MODEL `bqml_tutorial.all-MiniLM-L6-v2`
     OPTIONS (MODEL_TYPE='ONNX',
      MODEL_PATH='TRANSFORMER_BUCKET_PATH');
   ```

   將 `TRANSFORMER_BUCKET_PATH` 替換為您上傳至 Cloud Storage 的模型路徑。如果使用範例模型，請將 `TRANSFORMER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/model_quantized.onnx`。

   作業完成後，「Query results」(查詢結果) 窗格中會顯示類似以下的訊息：`Successfully created model named all-MiniLM-L6-v2`。
6. 點選「前往模型」，開啟「詳細資料」窗格。
7. 如要查看「Label Column」(標籤欄) 中的模型輸入和模型輸出內容，請查看「Feature Columns」(特徵欄) 部分：

### bq

使用 bq 指令列工具 [`query` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_query)執行 `CREATE MODEL` 陳述式。

1. 建立 `tokenizer` 模型：

   ```
   bq query --use_legacy_sql=false \
   "CREATE OR REPLACE MODEL
   `bqml_tutorial.tokenizer`
   OPTIONS
   (MODEL_TYPE='ONNX',
     MODEL_PATH='TOKENIZER_BUCKET_PATH')"
   ```

   將 `TOKENIZER_BUCKET_PATH` 替換為您上傳至 Cloud Storage 的模型路徑。如果使用範例模型，請將 `TOKENIZER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/tokenizer.onnx`。

   作業完成後，您會看到類似下列的訊息：`Successfully created model named tokenizer`。
2. 建立 `all-MiniLM-L6-v2` 模型：

   ```
   bq query --use_legacy_sql=false \
   "CREATE OR REPLACE MODEL
     `bqml_tutorial.all-MiniLM-L6-v2`
   OPTIONS
     (MODEL_TYPE='ONNX',
       MODEL_PATH='TRANSFORMER_BUCKET_PATH')"
   ```

   將 `TRANSFORMER_BUCKET_PATH` 替換為您上傳至 Cloud Storage 的模型路徑。如果使用範例模型，請將 `TRANSFORMER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/model_quantized.onnx`。

   作業完成後，您會看到類似以下的訊息：`Successfully created model named all-MiniLM-L6-v2`。
3. 匯入模型後，請確認模型顯示在資料集中。

   ```
   bq ls -m bqml_tutorial
   ```

   輸出結果會與下列內容相似：

   ```
   tableId            Type
   ------------------------
   tokenizer          MODEL
   all-MiniLM-L6-v2   MODEL
   ```

### API

使用 [`jobs.insert` 方法](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert?hl=zh-tw)匯入模型。在要求主體中，使用 `CREATE MODEL` 陳述式填入 [`QueryRequest` 資源](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query?hl=zh-tw#QueryRequest)的 `query` 參數。

1. 如要建立 `tokenizer` 模型，請使用下列 `query` 參數：

   ```
   {
     "query": "CREATE MODEL `PROJECT_ID :bqml_tutorial.tokenizer` OPTIONS(MODEL_TYPE='ONNX' MODEL_PATH='TOKENIZER_BUCKET_PATH')"
   }
   ```

   更改下列內容：

   * `PROJECT_ID`：您的專案 ID。
   * `TOKENIZER_BUCKET_PATH`：上傳至 Cloud Storage 的模型路徑。如果您使用範例模型，請將 `TOKENIZER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/tokenizer.onnx`。
2. 如要建立 `all-MiniLM-L6-v2` 模型，請使用下列 `query` 參數值：

   ```
   {
     "query": "CREATE MODEL `PROJECT_ID :bqml_tutorial.all-MiniLM-L6-v2` OPTIONS(MODEL_TYPE='ONNX' MODEL_PATH='TRANSFORMER_BUCKET_PATH')"
   }
   ```

   更改下列內容：

   * `PROJECT_ID`：您的專案 ID。
   * `TRANSFORMER_BUCKET_PATH`：上傳至 Cloud Storage 的模型路徑。如果使用範例模型，請將 `TRANSFORMER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/model_quantized.onnx`。

### BigQuery DataFrames

在試用這個範例之前，請先按照「[使用 BigQuery DataFrames 的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/dataframes-quickstart?hl=zh-tw)」中的 BigQuery DataFrames 設定操作說明進行操作。詳情請參閱 [BigQuery DataFrames 參考文件](https://docs.cloud.google.com/python/docs/reference/bigframes/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。
詳情請參閱「[為本機開發環境設定 ADC](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment?hl=zh-tw)」。

使用 `ONNXModel` 物件匯入 tokenizer 和句子轉換器模型。

```
import bigframes
from bigframes.ml.imported import ONNXModel

bigframes.options.bigquery.project = PROJECT_ID

bigframes.options.bigquery.location = "US"

tokenizer = ONNXModel(
  model_path= "TOKENIZER_BUCKET_PATH"
)
imported_onnx_model = ONNXModel(
  model_path="TRANSFORMER_BUCKET_PATH"
)
```

更改下列內容：

* `PROJECT_ID`：您的專案 ID。
* `TOKENIZER_BUCKET_PATH`：上傳至 Cloud Storage 的模型路徑。如果您使用範例模型，請將 `TOKENIZER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/tokenizer.onnx`。
* `TRANSFORMER_BUCKET_PATH`：上傳至 Cloud Storage 的模型路徑。如果使用範例模型，請將 `TRANSFORMER_BUCKET_PATH` 替換為下列值：`gs://cloud-samples-data/bigquery/ml/onnx/all-MiniLM-L6-v2/model_quantized.onnx`。

## 使用匯入的 ONNX 模型生成嵌入

使用匯入的詞元分析器和句子轉換器模型，根據 `bigquery-public-data.imdb.reviews` 公開資料集的資料生成嵌入。

選取下列選項之一：

### 控制台

使用 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)，透過模型生成嵌入。

查詢會使用巢狀 `ML.PREDICT` 呼叫，直接透過詞元分析器和嵌入模型處理原始文字，如下所示：

* **權杖化 (內部查詢)：**內部 `ML.PREDICT` 呼叫會使用 `bqml_tutorial.tokenizer` 模型。它會從 `bigquery-public-data.imdb.reviews` 公開資料集擷取 `title` 欄，做為 `text` 輸入內容。`tokenizer` 模型會將原始文字字串轉換為主要模型所需的數值符記輸入內容，包括 `input_ids` 和 `attention_mask` 輸入內容。
* **生成嵌入 (外部查詢)：**外部 `ML.PREDICT` 呼叫會使用 `bqml_tutorial.all-MiniLM-L6-v2` 模型。查詢會從內部查詢的輸出內容中，擷取 `input_ids` 和 `attention_mask` 欄做為輸入內容。

`SELECT` 陳述式會擷取 `sentence_embedding` 資料欄，這是一組 `FLOAT` 值，代表文字的語意嵌入。

如要生成嵌入，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「BigQuery Studio」頁面。

   [前往工作室](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在查詢編輯器中執行下列查詢。

   ```
   SELECT
   sentence_embedding
   FROM
   ML.PREDICT (MODEL `bqml_tutorial.all-MiniLM-L6-v2`,
     (
     SELECT
       input_ids, attention_mask
     FROM
       ML.PREDICT(MODEL `bqml_tutorial.tokenizer`,
         (
         SELECT
           title AS text
         FROM
           `bigquery-public-data.imdb.reviews` limit 10))));
   ```

   結果大致如下：

   ```
   +-----------------------+
   | sentence_embedding    |
   +-----------------------+
   | -0.02361682802438736  |
   | 0.02025664784014225   |
   | 0.005168713629245758  |
   | -0.026361213997006416 |
   | 0.0655381828546524    |
   | ...                   |
   +-----------------------+
   ```

### bq

使用 bq 指令列工具 [`query` 指令](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference?hl=zh-tw#bq_query)執行查詢。查詢會使用 [`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)，透過模型生成嵌入。

查詢會使用巢狀 `ML.PREDICT` 呼叫，直接透過詞元分析器和嵌入模型處理原始文字，如下所示：

* **權杖化 (內部查詢)：**內部 `ML.PREDICT` 呼叫會使用 `bqml_tutorial.tokenizer` 模型。它會從 `bigquery-public-data.imdb.reviews` 公開資料集擷取 `title` 欄，做為 `text` 輸入內容。`tokenizer` 模型會將原始文字字串轉換為主要模型所需的數值符記輸入內容，包括 `input_ids` 和 `attention_mask` 輸入內容。
* **生成嵌入 (外部查詢)：**外部 `ML.PREDICT` 呼叫會使用 `bqml_tutorial.all-MiniLM-L6-v2` 模型。查詢會從內部查詢的輸出內容中，擷取 `input_ids` 和 `attention_mask` 欄做為輸入內容。

`SELECT` 陳述式會擷取 `sentence_embedding` 資料欄，這是一組 `FLOAT` 值，代表文字的語意嵌入。

在指令列執行下列指令，執行查詢。

```
bq query --use_legacy_sql=false \
'SELECT
sentence_embedding
FROM
ML.PREDICT (MODEL `bqml_tutorial.all-MiniLM-L6-v2`,
  (
  SELECT
    input_ids, attention_mask
  FROM
    ML.PREDICT(MODEL `bqml_tutorial.tokenizer`,
      (
      SELECT
        title AS text
      FROM
        `bigquery-public-data.imdb.reviews` limit 10))))'
```

結果大致如下：

```
+-----------------------+
| sentence_embedding    |
+-----------------------+
| -0.02361682802438736  |
| 0.02025664784014225   |
| 0.005168713629245758  |
| -0.026361213997006416 |
| 0.0655381828546524    |
| ...                   |
+-----------------------+
```

### BigQuery DataFrames

在試用這個範例之前，請先按照「[使用 BigQuery DataFrames 的 BigQuery 快速入門導覽課程](https://docs.cloud.google.com/bigquery/docs/dataframes-quickstart?hl=zh-tw)」中的 BigQuery DataFrames 設定操作說明進行操作。詳情請參閱 [BigQuery DataFrames 參考文件](https://docs.cloud.google.com/python/docs/reference/bigframes/latest?hl=zh-tw)。

如要向 BigQuery 進行驗證，請設定應用程式預設憑證。
詳情請參閱「[為本機開發環境設定 ADC](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment?hl=zh-tw)」。

使用 [`predict` 方法](https://dataframes.bigquery.dev/reference/api/bigframes.ml.llm.TextEmbeddingGenerator.predict.html#bigframes.ml.llm.TextEmbeddingGenerator.predict)，透過 ONNX 模型生成嵌入。

```
import bigframes.pandas as bpd

df = bpd.read_gbq("bigquery-public-data.imdb.reviews", max_results=10)
df_pred = df.rename(columns={"title": "text"})
tokens = tokenizer.predict(df_pred)
predictions = imported_onnx_model.predict(tokens)
predictions.peek(5)
```

輸出結果會與下列內容相似：

## 清除所用資源

為避免因為本教學課程所用資源，導致系統向 Google Cloud 收取費用，請刪除含有相關資源的專案，或者保留專案但刪除個別資源。

### 刪除專案

### 控制台

**注意**：刪除專案會造成以下影響：

* **專案中的所有內容都會遭到刪除。**如果使用現有專案來進行本文中的任務，刪除專案將一併移除當中已完成的其他任務'。
* **自訂專案 ID 會消失。**當您之前建立這個專案時，可能建立了想要在日後使用的自訂專案 ID。如要保留使用該專案 ID 的網址 (例如 `appspot.com` 網址)，請刪除在該專案中選取的資源，而不是刪除整個專案。

如果打算探索多種架構、教學課程或快速入門導覽課程，重複使用專案可避免超出專案配額限制。

1. 前往 Google Cloud 控制台的「Manage resources」(管理資源) 頁面。

   [前往「Manage resources」(管理資源)](https://console.cloud.google.com/iam-admin/projects?hl=zh-tw)
2. 在專案清單中選取要刪除的專案，然後點選「Delete」(刪除)。
3. 在對話方塊中輸入專案 ID，然後按一下 [Shut down] (關閉) 以刪除專案。

### gcloud

**注意**：刪除專案會造成以下影響：

* **專案中的所有內容都會遭到刪除。**如果使用現有專案來進行本文中的任務，刪除專案將一併移除當中已完成的其他任務'。
* **自訂專案 ID 會消失。**當您之前建立這個專案時，可能建立了想要在日後使用的自訂專案 ID。如要保留使用該專案 ID 的網址 (例如 `appspot.com` 網址)，請刪除在該專案中選取的資源，而不是刪除整個專案。

如果打算探索多種架構、教學課程或快速入門導覽課程，重複使用專案可避免超出專案配額限制。

刪除 Google Cloud 專案：

```
gcloud projects delete PROJECT_ID
```

### 刪除個別資源

或者，如要保留專案並刪除本教學課程中使用的資源，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「BigQuery Studio」頁面。

   [前往工作室](https://console.cloud.google.com/bigquery?hl=zh-tw)
2. 在左側窗格中展開專案，然後點選「資料集」。
3. 在 `bqml_tutorial` 資料集，依序點按 more\_vert
   **「Open actions」(開啟動作) >「Delete」(刪除)**。
4. 在「刪除資料集」對話方塊中，點選「刪除」確認操作。
5. 如果您按照步驟手動將 Transformer 模型檔案轉換為 ONNX，請[刪除 Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/deleting-buckets?hl=zh-tw#delete-bucket)。

## 後續步驟

* 瞭解如何[使用文字嵌入執行語意搜尋和檢索增強生成 (RAG)](https://docs.cloud.google.com/bigquery/docs/vector-index-text-search-tutorial?hl=zh-tw)。
* 如要進一步瞭解如何將轉換器模型轉換為 ONNX，請參閱「[使用 `optimum.exporters.onnx` 將模型匯出至 ONNX](https://huggingface.co/docs/optimum-onnx/onnx/usage_guides/export_a_model)」。
* 如要進一步瞭解如何匯入 ONNX 模型，請參閱「[ONNX 模型的 `CREATE MODEL` 陳述式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-onnx?hl=zh-tw)」。
* 如要進一步瞭解如何執行預測，請參閱「[`ML.PREDICT` 函式](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict?hl=zh-tw)」。
* 如需 BigQuery ML 的總覽，請參閱 [BigQuery ML 簡介](https://docs.cloud.google.com/bigquery/docs/bqml-introduction?hl=zh-tw)。
* 如要開始使用 BigQuery ML，請參閱「[在 BigQuery ML 中建立機器學習模型](https://docs.cloud.google.com/bigquery/docs/create-machine-learning-model?hl=zh-tw)」。





提供意見

除非另有註明，否則本頁面中的內容是採用[創用 CC 姓名標示 4.0 授權](https://creativecommons.org/licenses/by/4.0/)，程式碼範例則為[阿帕契 2.0 授權](https://www.apache.org/licenses/LICENSE-2.0)。詳情請參閱《[Google Developers 網站政策](https://developers.google.com/site-policies?hl=zh-tw)》。Java 是 Oracle 和/或其關聯企業的註冊商標。

上次更新時間：2026-12-09 (世界標準時間)。




想進一步說明嗎？

[[["容易理解","easyToUnderstand","thumb-up"],["確實解決了我的問題","solvedMyProblem","thumb-up"],["其他","otherUp","thumb-up"]],[["難以理解","hardToUnderstand","thumb-down"],["資訊或程式碼範例有誤","incorrectInformationOrSampleCode","thumb-down"],["缺少我需要的資訊/範例","missingTheInformationSamplesINeed","thumb-down"],["翻譯問題","translationIssue","thumb-down"],["其他","otherDown","thumb-down"]],["上次更新時間：2026-12-09 (世界標準時間)。"],[],[]]