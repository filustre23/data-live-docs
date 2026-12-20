Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# BigQuery 資料政策稽核記錄

BigQuery 資料政策的 Cloud 稽核記錄可讓您追蹤資源的管理和資料存取作業，協助您監控存取權和設定變更。您可以在 Logs Explorer 中查詢這些記錄，並查看哪些 BigQuery Data Policy API 方法會產生 Cloud 稽核記錄。

如要進一步瞭解 Cloud 稽核記錄，請參閱下列文件：

* [稽核記錄類型](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#types)
* [稽核記錄項目結構](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#audit_log_entry_structure)
* [儲存及轉送稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#storing_and_routing_audit_logs)
* [Cloud Logging 定價摘要](https://docs.cloud.google.com/stackdriver/pricing?hl=zh-tw#logs-pricing-summary)
* [啟用資料存取稽核記錄](https://docs.cloud.google.com/logging/docs/audit/configure-data-access?hl=zh-tw)

## 服務名稱

如要查看 BigQuery Data Policy 稽核記錄，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Logs Explorer」頁面：

   [前往 Logs Explorer](https://console.cloud.google.com/logs/query?hl=zh-tw)
2. 複製下列查詢並貼到 Logs Explorer 的 **Query** 欄位，然後點選 **Run query**。

   ```
       protoPayload.serviceName="bigquerydatapolicy.googleapis.com"
   ```

## 依權限類型區分的方法

每個 IAM 權限都具有 `type` 屬性，其值為以下四個列舉值之一：`ADMIN_READ`、`ADMIN_WRITE`、`DATA_READ` 或 `DATA_WRITE`。呼叫方法時，BigQuery Data Policy 會產生一筆稽核記錄，記錄類別取決於執行該方法所需權限的 `type` 屬性。若方法需要的 IAM 權限，`type` 屬性值為 `DATA_READ`、`DATA_WRITE` 或 `ADMIN_READ`，就會產生[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)稽核記錄；若所需 IAM 權限的 `type` 屬性值為 `ADMIN_WRITE`，則會產生[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)稽核記錄。

下表列出的 API 方法中，如標有 (LRO) 字樣，表示為長時間執行的作業。這類方法通常會產生兩個稽核記錄項目，作業開始和結束時各一個。詳情請參閱「[長時間執行的作業稽核記錄](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs?hl=zh-tw#lro)」。

| 權限類型 | 方法 |
| --- | --- |
| `ADMIN_READ` | `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.ListDataPolicies` |
| `ADMIN_WRITE` | `google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.AddGrantees` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.RemoveGrantees` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.AddGrantees` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.RemoveGrantees` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.UpdateDataPolicy` |

## API 介面稽核記錄

如要瞭解各方法所需的權限及評估方式，請參閱 BigQuery Data Policy 的 Identity and Access Management 說明文件。

### `google.cloud.bigquery.datapolicies.v1.DataPolicyService`

屬於 `google.cloud.bigquery.datapolicies.v1.DataPolicyService` 的方法會產生以下稽核記錄。

#### `CreateDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.create - ADMIN_WRITE`
  + `datacatalog.taxonomies.get - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy"`

#### `DeleteDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.delete - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy"`

#### `GetDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.get - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy"`

#### `GetIamPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy"`

#### `ListDataPolicies`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.list - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies"`

#### `RenameDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.update - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy"`

#### `SetIamPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy"`

#### `UpdateDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.update - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy"`

### `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService`

屬於 `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService` 的方法會產生以下稽核記錄。

#### `CreateDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.create - ADMIN_WRITE`
  + `datacatalog.taxonomies.get - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy"`

#### `DeleteDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.delete - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy"`

#### `GetDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.get - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy"`

#### `GetIamPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy"`

#### `ListDataPolicies`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies`
* **稽核記錄類型**：[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)
* **權限**：
  + `bigquery.dataPolicies.list - ADMIN_READ`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies"`

#### `SetIamPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy"`

#### `UpdateDataPolicy`

* **方法**：`google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.update - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy"`

### `google.cloud.bigquery.datapolicies.v2.DataPolicyService`

屬於 `google.cloud.bigquery.datapolicies.v2.DataPolicyService` 的方法會產生以下稽核記錄。

#### `AddGrantees`

* **方法**：`google.cloud.bigquery.datapolicies.v2.DataPolicyService.AddGrantees`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `bigquery.dataPolicies.update - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.bigquery.data`