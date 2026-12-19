# maxscript

> 🌐 [English](README.md) | 繁體中文

2017 年為 3ds Max 日常工作寫的 MAXScript 工具集合，包含自訂屬性、隨機材質與材質 ID、物件收集與選取、檔案合併、貼圖改名、knot 數值取整與簡易計時器。

這些是獨立工具，不是一個 add-on。每個 `.ms` 都能在 3ds Max 的 Script Editor 開啟、檢視，再用 **Tools → MAXScript → Run Script** 執行。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `addCustAttr.ms`, `getCustAttr.ms` | 新增／讀取物件自訂屬性 |
| `random_material.ms`, `random_selected_vraymtl_id.ms`, `random_vraymtl_id.ms` | 隨機材質與 V-Ray 材質 ID |
| `random_select.ms` | 隨機選取物件 |
| `CollectOverLimitObject.ms` | 收集超過設定條件的物件 |
| `mergeFiles.ms` | 合併場景檔案 |
| `renameMaps.ms` | 重新命名貼圖檔 |
| `roundingKnots.ms` | 取整 spline knot 數值 |
| `loss_weight_for_max.ms` | loss weight 輔助 |
| `deleteRaytrace.ms` | 移除 ray trace 相關設定 |
| `scriptTimer.ms` | 簡易腳本計時器 |

## 使用方式

1. 先備份場景（`.max`）。
2. 在 Scripting → MAXScript Editor 開啟檔案，閱讀上方變數，調整路徑／物件名稱。
3. 選取需要的物件後，按 **Ctrl+E** 或 **Tools → MAXScript → Run Script**。

多數腳本針對 2017/2018 年代的 3ds Max 與 V-Ray，新版本可能需要調整路徑或 API。

## 測試／驗證

沒有自動化測試。請在真實場景的副本上執行，檢查它影響的選取／材質／自訂屬性，然後 undo；並查看 Listener 視窗是否有錯誤。沒有 CI。

## 授權

GPL-3.0 — 見 `LICENSE`。
