# ESP-32-CAM_remote_monitor todo
最後更新：2026-11-19

## 現況（交接）
- ESP32-CAM（AI-Thinker／OV2640 + PSRAM）韌體：Telegram Bot + 區網 MCP（8 工具）+ 板端 TFLite Micro `person_detection`（96×96 灰階 int8）。無雲端 API。指令、工具與設定參數見 README。
- 建置：**必須** `espressif32@6.12.0`（Arduino 2.x；54.x 會讓 TFLite 編譯失敗）、`huge_app.csv`、上傳埠 COM3。驗證：`pio run` → `pio run -t upload` → Serial 115200 見 `Local person_detection ready`。
- 2026-10-17 八工具版全數驗證通過（build、WSL host checks、官方 MCP SDK 2.3.0、COM3 燒錄、實機 8 工具、UXGA 拍照、Telegram 送圖、兩次重開機 NVS 恢復）。證據在 `.pio/parity-*.log`、`.pio/device-check/`（私有，不提交）。
- 多台命名：依出廠 MAC 產生 `esp32cam-<MAC 12 碼>.local`（本機 COM3 板 `esp32cam-a4f00f75bbe0`）；`DEVICE_NAME` 選填顯示名；舊 `esp32cam.local` 會被 403。

## 架構
```
/photo, /monitor_*  → capturePhoto(JPEG，需要時才切 format) → Telegram
/ai_*               → captureGray96（可停留灰階）→ TFLite Invoke
                    → 達標且 cooldown 未擋 → VGA JPEG 警報
Telegram / POST /mcp → 認證與驗證 → device_control → 相機／偵測／排程／NVS／結果／health
```
| 檔案 | 說明 |
|------|------|
| `src/main.cpp` | setup/loop、互斥重型任務、cooldown |
| `src/scheduler.*` | due + markRunning/Done |
| `src/camera.*` | JPEG／灰階 lazy 切換、init 連敗重啟 |
| `src/ai_monitor.*` | TFLite init + 推論 |
| `src/telegram.*` / `src/mcp_server.*` | Bot 指令；有界 HTTP、JSON-RPC、分段 base64 圖片 |
| `src/device_control.*` | 兩入口共用設定、NVS 單一版本化 blob、操作、結果、health |
| `src/device_identity.*` | MAC → hostname、顯示名稱 |
| `src/config.h` | secrets + 預設門檻（gitignore，不提交） |
| `test/run_host_checks.py` / `test/check_mcp_sdk.py` | 真實 C++ + 硬體替身、官方 MCP SDK 檢查 |

## 關鍵決策（仍有效）
- 人物判定：`person > no_person + 0.20` **且** `person >= 0.70`；monitor／AI 預設各 10 秒（範圍 3～86400），警報冷卻預設 0；可由 Telegram／MCP 改並存 NVS。
- 排程做完再計時；同 loop 只跑一個重型任務，AI 優先於 monitor。MCP 與 Telegram 串行，兩入口共用 3 秒操作間隔。
- 相機 lazy format；曝光／增益／白平衡自動，曝光補償 +1（COM3 暗場實拍：0 約 78/255、+1 約 144/255），增益上限 16x，JPEG quality=8。
- 切換後以 ROM decoder 1/8 縮圖 RGB 平均等待亮度與色偏收斂（至少 2 秒、最多約 10 秒）；固定等待無效（2／4 秒仍偏暗）。
- PSRAM JPEG 緩衝依 UXGA 配置；一般拍 SVGA，無 PSRAM 降 CIF。
- 立即偵測只回結果不發警報；排程警報送成功才起算冷卻，失敗 30 秒後重試。結果與 health 只保留到重開機。
- MCP：`MCP_AUTH_TOKEN` ≥ 32 字元才啟用；同子網、Host／Origin 白名單、header/body 各 2048 bytes、讀取 1500ms。

## 待辦
- [ ] 從真人 Telegram 帳號逐條送入所有新指令（目前以真實 router + Bot 替身驗證）。
- [ ] 實測真人進出辨識準度、戶外與明暗切換環境光線。

## 已知問題／刻意不處理
- TinyML 準度有限（遠距／暗處／雜物易誤判）；警報 JPEG ≠ 模型輸入幀；固定對焦。
- `setInsecure()` 不驗 TLS 憑證（家用簡化）；MCP 為區網預共享金鑰 HTTP，未加密、無 OAuth，勿轉發上網。
- monitor + AI 皆短間隔時仍會忙碌，同步工作會讓其他請求等待。
