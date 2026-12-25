# WatermelonU-zh

[English](README.en.md) | 繁體中文 (台灣)

> 本儲存庫為 [SapphireRhodonite/Cemu](https://github.com/SapphireRhodonite/Cemu)（**WatermelonU**）的台灣繁體中文（`zh-TW`）在地化版本：
> - 完整涵蓋 Cemu 核心與 WatermelonU 雙螢幕新介面（457 條介面字串）台灣繁體中文翻譯。
> - 預設跟隨系統語言自動顯示繁體中文，支援 Android 13+ 分應用語言切換。
> - 採用獨立共存套件 ID（`info.cemu.cemu.watermelonu.zh`）與統一 Release 簽章，可與原版共存安裝。
> - 下載繁體中文 APK 請前往 [Releases](https://github.com/yangyws/WatermelonU-zh/releases)。

<p align="center">
  <img src=".github/images/readme/watermelonu-readme-banner.png" width="900" alt="WatermelonU — 專為 Android 掌機設計的 Wii U 模擬器" />
</p>

WatermelonU 是專為 Android 掌機設計的 Wii U 模擬器，基於 [Cemu](https://cemu.info/) 與 [SSimco 的 Android 移植版](https://github.com/SSimco/Cemu)打造。介面針對手把操作重新設計，支援單螢幕裝置與相容的雙螢幕掌機。

<p align="center">
  <a href="https://github.com/SapphireRhodonite/Cemu/releases"><img src=".github/images/readme/github-download-apk.png" width="147" alt="前往 GitHub Releases 下載 WatermelonU" /></a>
  <a href="#安裝方式"><img src=".github/images/readme/obtainium-official.png" width="147" alt="在 Obtainium 上取得" /></a>
  <a href="https://github.com/SapphireRhodonite/Cemu/issues/new/choose"><img src=".github/images/readme/report.png" width="147" alt="回報問題或建議功能" /></a>
</p>

[安裝方式](#安裝方式) · [快速上手](#快速上手) · [螢幕與控制](#螢幕與控制) · [功能特色](#功能特色) · [效能與相容性](#效能與相容性) · [回報問題](#回報問題) · [致謝](#致謝)

<p align="center">
  <img src=".github/images/readme/library.png" width="31%" alt="WatermelonU 遊戲庫" />
  <img src=".github/images/readme/tv-screen.png" width="31%" alt="TV 螢幕上的超級瑪利歐創作家" />
  <img src=".github/images/readme/gamepad-screen.png" width="31%" alt="GamePad 螢幕上的超級瑪利歐創作家" />
</p>

## 安裝方式

| 需求項目 | 說明 |
| --- | --- |
| **裝置需求** | Android 11 以上、arm64 架構，以及相容的 Vulkan 1.1 以上驅動程式。 |
| **GitHub APK** | 開啟 [GitHub Releases](https://github.com/SapphireRhodonite/Cemu/releases)，選擇明確標示為 **WatermelonU** 的版本，並從 **Assets** 下載 APK（非原始碼壓縮檔）。較舊的 Cemu Android 版本為不同應用程式。 |
| **Obtainium** | 在 [Obtainium](https://github.com/ImranR98/Obtainium) 中選擇 **新增應用程式** 並輸入倉庫網址。 |
| **遊戲與系統檔案** | 本專案不包含任何遊戲、金鑰或系統檔案，請使用您自行合法取得的檔案。 |

安裝或更換模擬器版本前請先備份存檔，並確認所選的儲存位置。

## 快速上手

1. 前往 **設定 → 一般 → 新增遊戲路徑** 選擇您的遊戲資料夾。
2. 若遊戲需要 `keys.txt`，請將您的檔案放入應用程式資料夾（可從 **選單 → 開啟 WatermelonU 資料夾** 進入）。切勿分享您的金鑰。
3. 前往 **設定 → 輸入 → 控制器 1** 指派並設定手把按鍵（全新安裝預設尚未指派任何手把）。
4. 啟動遊戲。在支援雙螢幕的掌機上，初次使用請開啟遊戲內選單並打開 **顯示 GamePad** 與 **在另一螢幕顯示 GamePad**（預設皆為關閉）。

## 螢幕與控制

| 模式 | 說明 |
| --- | --- |
| **單螢幕** | 在單一螢幕上遊玩 WatermelonU，並選擇 GamePad 的顯示方式。 |
| **雙螢幕** | 在相容裝置上將 TV 與 GamePad 分別顯示於兩塊螢幕，支援互換螢幕或在 TV 螢幕顯示 GamePad。 |
| **獨立縮放** | 可分別調整 TV 與 GamePad 的畫面縮放比例，觸控輸入會自動對應所選縮放。 |
| **手把操作** | 可全程使用手把瀏覽遊戲庫、選單與設定，並自由設定按鍵對應。 |

## 功能特色

| 功能 | 說明 |
| --- | --- |
| **遊戲庫** | 附帶封面圖與手把友善選單的遊戲瀏覽介面。 |
| **Wii Remote** | 支援 MotionPlus 與 Nunchuk 選項，並可透過 TV 螢幕觸控作為指標。 |
| **amiibo** | 支援從檔案掃描 amiibo 並重複使用最近項目。 |
| **Vulkan 驅動** | 支援系統內建驅動或自訂驅動程式（如 Turnip）。 |

### Wii Remote 與體感

Wii Remote 模擬包含 MotionPlus 與 Nunchuk 選項。當您的裝置手把指派給 Wii Remote 時，觸控 TV 螢幕即可作為指標使用；按下模擬 Wii Remote 的 HOME 鍵即可連線。體感效果取決於裝置本身的感測器與設定。

### amiibo

可透過遊戲內選單從檔案掃描 amiibo 傾印檔，最近使用過的檔案會保留在清單中方便再次掃描，遊戲寫入的資料會儲存在應用程式專屬副本中。實體 NFC 掃描功能亦已實作。

### Vulkan 驅動程式

系統內建驅動與 Turnip 等自訂驅動在不同遊戲與裝置上的表現可能不同。若自訂驅動啟動失敗，應用程式會自動退回使用系統驅動。

## 效能與相容性

WatermelonU 仍屬早期開發階段：部分遊戲可能發生閃退、需要真實 Wii U 的系統資源，或尚有未測試區域。效能與相容性依遊戲、裝置、GPU、驅動程式與設定而異。詳細測試結果與已知問題請參閱 [Release 說明](https://github.com/SapphireRhodonite/Cemu/releases)。

## 回報問題

歡迎前往 [Issues](https://github.com/SapphireRhodonite/Cemu/issues/new/choose) 回報錯誤或建議功能。回報時請附上 App 版本、裝置型號、遊戲版本與區域、驅動程式、顯示設定與重現步驟。

若發生閃退，可透過 **選單 → 分享紀錄檔** 取得 `log.txt`（上傳前請先移除個人路徑與隱私資訊）。**請勿上傳 ROM、遊戲檔案、金鑰、NAND、BIOS、韌體或個人資料。**

## 致謝

- [Cemu 團隊與貢獻者](https://github.com/cemu-project/Cemu) — Cemu 核心。
- [SSimco 與貢獻者](https://github.com/SSimco/Cemu) — Android 移植基礎。
- dfdx047 — Fractal 相關修正。
- LuismaSP89 — ZombiU 修正（[#2047](https://github.com/cemu-project/Cemu/pull/2047)、[#2048](https://github.com/cemu-project/Cemu/pull/2048)）。

## 授權條款

Cemu 採用 [Mozilla Public License 2.0](LICENSE.txt) 授權。
