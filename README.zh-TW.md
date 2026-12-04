# RH850 Classical CAN Device App

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F701684 的 App，配對同一上層目錄的 `Sample_Project_RH850_S1_Boot_loader_CAN` 工程。此工程包含自己的 HAL sources、設定與建置工具。

## 可編輯輸入

| Header | 用途 |
| --- | --- |
| `app_image_config.h` | 六個 release fields：version、build、target、role、transport、version control |
| `app_irq_handlers.h` | App 本地 `X(EIINT_channel, global_ISR)` mapping |
| `app_runtime_log.h` | UART 示範 tag，例如 V1／V2 |

- Version 以 0x00MMmmpp 打包。預設 version control 0 允許任意 App 版本，有效 installed App 的 policy 1 在一般 START 僅允許同版／新版。Boot minimum version 與 App release version 各自獨立。
- 產生的 identity／vector files 為輸出，不作為編輯輸入。
- 本地 `can_port_config.h` 啟用 CAN1／CAN4，與配對 Boot 使用相容選擇。Port／pin／buffer 設定見 Boot README。

- App 自帶 `hal/can`：共用 v4 service／driver，以及 EVM-specific board／config adapters。
- App RX 仍由 IRQ 擁有，foreground 消費完整 frames 與 TX completion events。ISP reply wrapper 只在相符 hardware completion 後回報成功，queue admission 不代表成功。
- 職責與明確控制見 Boot README 的 CAN service 章節。

- 使用 no-channel、global interrupt handlers，以 EIRET 返回。Channel 23 是共用 CAN RX FIFO IRQ，84 是 OSTM0 tick。
- 其他 channel indexes 依此 MCU hardware manual 與 SC interrupt table。新增 source file 後須在此 App 註冊。
- 完整 512-entry interface 與 linker layout 不隨使用的 IRQ 數量增加。Boot／App 為獨立映像，可使用相同 function 名稱。

## 建置與產物

以 CS+ 與 CC-RH 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

從此工程目錄執行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

CS+ Rebuild 使用本地 pre／post hooks。需要 CS+／CC-RH 與既有 PowerShell hooks，不需要 Python。App-only 建置不重建或改寫 Boot 映像。

| `DefaultBuild` 產物 | 用途 |
| --- | --- |
| `Sample_Project_RH850_S1_Boot_loader_CAN_app_update.bin` | 載入 Tool CAN Upgrade |
| `flash_app_variable_CRC.hex` | 含 absolute addresses 的 App-only 燒錄映像 |
| `app_build_report.html` | 實際 BIN identity、CRC／hash、metadata bytes 與 IRQ destinations |
| Raw linker MOT／ABS／MAP／ASM | 工程輸入，raw MOT 尚未完成最終 size／CRC 封裝 |

- App entry 10000、metadata 10100、EBASE 10200、INTBP 10400、code 從 11000 開始。
- 容量為 960 KiB，映像長度包含最後四個 CRC32 bytes。
- Post-build 在產生 BIN 前檢查 compiled metadata 與全部 512 個實際 vector destinations，拒絕過時的 compiled inputs。

## Tool 操作與執行行為

1. Open＋Probe Host，選 Classical 500K，載入 App BIN，Discover Target。
2. 若 discovery 回報 App，先 Enter Boot，否則直接從 Boot 開始更新。有效 App 的 ENTER session 在 START 前閒置 30 秒會返回 App。
3. Tool 在 END／reset 後確認 APP_READY 及相符 live identity。
4. UART0 TX P0_2／115200 顯示 image tag 與遞增 counter 的 `log(timer)-V1`。App 繼承 Boot clocks，並選擇自己的完整 interrupt table。

Linked-image guards 檢查 metadata 與 IRQ layout。Hardware acceptance 限定於受測 board／interface 設定，software models 不代表 reset 或中斷更新的故障覆蓋。見 [RH850 指南](https://released.github.io/slide_boot_loader_for_RL78/#rh850-can-device)及 [Tool 操作](https://released.github.io/slide_simple_renesas_isp_tool/#tool-operation)。

## App 計時測試映像

- 成功建置 App 後，`test_bins/auto/` 會產生以 FF 填充的測試 BIN。`test_bins/auto/index.html` 依實際 size、CRC 與 hash 列出可選映像。
- 測試集包含支援的 Flash-budget tiers 與宣告的 App capacity。小於可執行映像或大於實體 Flash 的 tier 會略過。
- `DefaultBuild/*_update.bin`、code、IRQ tables 與 release 設定保持不變。僅更新測試映像的長度、FF padding 與最後 CRC。
- 自動重建僅更新這組受管理的檔案，遇到已變更或未知的檔案時停止取代。手動 `generate_test_bins.bat` 另建一批。
- 量測時使用相符的 ISP workflow，保留 JSON／HTML operation report。

詳見 [測試映像指南](https://released.github.io/slide_boot_loader_for_RL78/#device-test-images)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## 診斷文字輸出

工程本地 `retarget_config.h` 在編譯時選擇 formatter：

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

- Mode 變更後須 Rebuild。Full 為預設，支援 C99 integer、string／character、pointer、`f/F/e/E/g/G/a/A`、`n`、`hh/h/l/ll/j/z/t/L`、flags、numeric／dynamic width 與 precision。
- Current 保留既有 format subset、finite rounding 與 attempted-character counts。
- 兩者均保留 streamed precision 與工程有界的 UART0 等待，ISP data 使用獨立介面。

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

- Full 使用固定 C locale 與 nearest／ties-to-even rounding。精確十進位轉換不呼叫 vendor `printf`。
- Double／long-double precision 依所選 CC-RH `-Xdbl_size` 設定，兩種類型須相同。多印小數位不會增加 floating-point precision。
- `%lc`／`%ls` 接受 C-locale ASCII wide characters，無法表示的字元回傳負值。一般 `%s` 複製 encoded bytes。
- `%p` 使用 hexadecimal `0x...`，null 為 `0x0`。C standard 將 pointer notation 定義為 implementation-defined。

- Full 回傳 UART 接受的字元數，format／count／encoding error 或 UART timeout 則回傳負值。這不代表 receiver／wire acknowledgement。
- `SendChar()` 在既有等待上限內回傳接受的 unsigned byte 或 -1。Current mode 忽略 hook error，保留 attempted-output count。
- Formatting 在 foreground 執行，不在 ISR 或 Flash P／E 路徑執行。

Format 範例與 mode table 見 [RH850 Log 指南](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log)。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：App。
- [RH850／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
