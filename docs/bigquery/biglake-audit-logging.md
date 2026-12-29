Google 會運用 AI 技術將內容翻譯成您偏好的語言，但可能會出錯。

* [Home](https://docs.cloud.google.com/?hl=zh-tw)
* [Documentation](https://docs.cloud.google.com/docs?hl=zh-tw)
* [Data analytics](https://docs.cloud.google.com/docs/data?hl=zh-tw)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs?hl=zh-tw)
* [參考資料](https://docs.cloud.google.com/bigquery/quotas?hl=zh-tw)

提供意見




透過集合功能整理內容

您可以依據偏好儲存及分類內容。

# Lakehouse 稽核記錄

Lakehouse 的 Cloud 稽核記錄可讓您追蹤資源的管理和資料存取作業，協助監控存取權和設定變更。您可以在 Logs Explorer 中查詢這些記錄，並查看哪些 Lakehouse API 方法會產生 Cloud 稽核記錄。

如要進一步瞭解 Cloud 稽核記錄，請參閱下列文件：

* [稽核記錄類型](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#types)
* [稽核記錄項目結構](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#audit_log_entry_structure)
* [儲存及轉送稽核記錄](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#storing_and_routing_audit_logs)
* [Cloud Logging 定價摘要](https://docs.cloud.google.com/stackdriver/pricing?hl=zh-tw#logs-pricing-summary)
* [啟用資料存取稽核記錄](https://docs.cloud.google.com/logging/docs/audit/configure-data-access?hl=zh-tw)

## 服務名稱

如要查看 Lakehouse 稽核記錄，請按照下列步驟操作：

1. 前往 Google Cloud 控制台的「Logs Explorer」頁面：

   [前往 Logs Explorer](https://console.cloud.google.com/logs/query?hl=zh-tw)
2. 複製下列查詢，並貼到 Logs Explorer 的「Query」(查詢) 欄位，然後點選「Run query」(執行查詢)。

   ```
       protoPayload.serviceName="biglake.googleapis.com"
   ```

## 依權限類型區分的方法

每個 IAM 權限都具有 `type` 屬性，其值為以下四個列舉值之一：`ADMIN_READ`、`ADMIN_WRITE`、`DATA_READ` 或 `DATA_WRITE`。呼叫方法時，Lakehouse 會產生一筆稽核記錄，類別取決於執行該方法所需權限的 `type` 屬性。若方法需要的 IAM 權限，`type` 屬性值為 `DATA_READ`、`DATA_WRITE` 或 `ADMIN_READ`，就會產生[資料存取](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#data-access)稽核記錄；若所需 IAM 權限的 `type` 屬性值為 `ADMIN_WRITE`，則會產生[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)稽核記錄。

下表列出的 API 方法中，如標有 (LRO) 字樣，表示為長時間執行的作業。這類方法通常會產生兩個稽核記錄項目，作業開始和結束時各一個。詳情請參閱「[長時間執行的作業稽核記錄](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs?hl=zh-tw#lro)」。

| 權限類型 | 方法 |
| --- | --- |
| `ADMIN_READ` | `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListPartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListPartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListPartitions` `google.cloud.biglake.v1.IcebergCatalogService.GetIcebergCatalogConfig` `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergCatalogConfig` `google.cloud.bigquery.biglake.v1.MetastoreService.GetCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.GetDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.GetTable` `google.cloud.bigquery.biglake.v1.MetastoreService.ListCatalogs` `google.cloud.bigquery.biglake.v1.MetastoreService.ListDatabases` `google.cloud.bigquery.biglake.v1.MetastoreService.ListTables` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListCatalogs` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListDatabases` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListLocks` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListTables` |
| `ADMIN_WRITE` | `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.v1.DataProductSharingService.PublishDataProduct` `google.cloud.biglake.v1.DataProductSharingService.UnpublishDataProduct` `google.cloud.biglake.v1.DeltaSharingService.CreateDeltaSharingCatalog` `google.cloud.biglake.v1.DeltaSharingService.DeleteDeltaSharingCatalog` `google.cloud.biglake.v1.DeltaSharingService.UpdateDeltaSharingCatalog` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergCatalogIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergNamespaceIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergTableIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergViewIamPolicy` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergView` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergView` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergView` `google.cloud.biglake.v1alpha.DataProductSharingService.PublishDataProduct` `google.cloud.biglake.v1alpha.DataProductSharingService.UnpublishDataProduct` `google.cloud.biglake.v1alpha.DeltaSharingService.CreateDeltaSharingCatalog` `google.cloud.biglake.v1alpha.DeltaSharingService.DeleteDeltaSharingCatalog` `google.cloud.biglake.v1alpha.DeltaSharingService.UpdateDeltaSharingCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergView` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergView` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergView` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateTable` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteTable` `google.cloud.bigquery.biglake.v1.MetastoreService.RenameTable` `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CheckLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.RenameTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateTable` |

## API 介面稽核記錄

如要瞭解各方法所需的權限及評估方式，請參閱 Lakehouse 的 Identity and Access Management 說明文件。

### `google.cloud.biglake.hive.v1.HiveMetastoreService`

屬於 `google.cloud.biglake.hive.v1.HiveMetastoreService` 的方法會產生以下稽核記錄。

#### `BatchCreatePartitions`

* **方法**：`google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `biglake.tables.createPartitions - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions"`

#### `BatchDeletePartitions`

* **方法**：`google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `biglake.tables.deletePartitions - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions"`

#### `BatchUpdatePartitions`

* **方法**：`google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `biglake.tables.updatePartitions - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。
* **篩選條件**：`protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions"`

#### `CreateHiveCatalog`

* **方法**：`google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveCatalog`
* **稽核記錄類型**：[管理員活動](https://docs.cloud.google.com/logging/docs/audit?hl=zh-tw#admin-activity)
* **權限**：
  + `biglake.catalogs.create - ADMIN_WRITE`
* **方法的作業種類**：
  非長時間執行或串流作業。