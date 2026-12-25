<p align="center">
  <img src="icons/icon128.png" alt="YouTube & Bilibili AI Playlist Classifier icon" width="88" />
</p>

<h1 align="center">YouTube &amp; Bilibili AI Playlist Classifier</h1>

<p align="center">
  <strong>Chrome Manifest V3 Extension for Auto-Scraping, LLM Batch Classification &amp; Native Playlist Creation</strong><br />
  專為 YouTube 播放清單與 Bilibili 收藏夾打造的 AI 智慧批次分類與一鍵建單擴充功能
</p>

<p align="center">
  <a href="https://github.com/Uyen666/YoutubePlaylistManager/releases/latest"><img src="https://img.shields.io/github/v/release/Uyen666/YoutubePlaylistManager?style=flat-square&color=2ea043&label=Download" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-4285F4.svg?style=flat-square&logo=googlechrome&logoColor=white" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Platform-YouTube%20%7C%20Bilibili-FF0000.svg?style=flat-square" alt="YouTube and Bilibili" />
  <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI-FF6F00.svg?style=flat-square" alt="Gemini and OpenAI" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#-english">English</a> · <a href="#-繁體中文">繁體中文</a> · <a href="https://github.com/Uyen666/YoutubePlaylistManager/releases/latest"><strong>⬇ Download ZIP / 下載安裝包</strong></a>
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="YouTube & Bilibili AI Playlist Classifier Popup UI" width="380" />
</p>

---

## 🇺🇸 English

### Overview

**YouTube & Bilibili AI Playlist Classifier** (`YoutubePlaylistManager`) is a privacy-first **Chrome Manifest V3** extension that automatically scrolls and scrapes large playlists (500–2,000+ videos), classifies items into custom categories using **Google Gemini** or **OpenAI**, and lets you export or directly create native playlists on both platforms.

- **Dual-Platform Adapter Architecture**: Supports YouTube playlists (`/playlist`, `/watch?...&list=`) and Bilibili favorite folders / medialists with randomized anti-rate-limit paging delays.
- **75-Video Batch LLM Engine**: Minimizes API requests and handles quota limits gracefully with live cooldown countdowns and automatic retries.
- **One-Click Native Playlist Creation**: Creates real YouTube playlists (Innertube API + `SAPISIDHASH`) or Bilibili favorite folders (`bili_jct` CSRF) per category, with instant per-video manual recategorization.
- **0-Token Pure Scraping & Re-Import**: Background Service Worker extraction with desktop notifications, plus Markdown / JSON / CSV export and 0-token JSON/CSV re-import.
- **Local-Only Keys**: API keys stay strictly inside `chrome.storage.local`.

### Quick Install (Chrome Developer Mode)

1. Clone this repository: `git clone https://github.com/Uyen666/YoutubePlaylistManager.git`
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select the cloned folder containing `manifest.json`.

---

## 🇹🇼 繁體中文

專為 **YouTube 播放清單** 與 **Bilibili（B站）收藏夾** 設計的雙平台智慧管理 Chrome 擴充功能（Manifest V3）。支援自動滾動與跨頁擷取完整影片清單，透過 **Google Gemini** 或 **OpenAI** 依自訂標籤進行批次語意歸類，並支援一鍵建立原生播放清單／收藏夾與多格式匯出。

## ✨ 核心特色

1. **🌐 雙平台適配器架構 (Adapter Pattern)**：
   - **YouTube 支援**：播放清單頁面 (`/playlist?list=...`) 與影片播放頁右側面板 (`/watch?...&list=...`)，支援 500+ ~ 2000+ 部大清單動態滾動載入。
   - **Bilibili 支援**：個人空間收藏夾 (`space.bilibili.com/.../favlist`) 與媒體播放列表 (`bilibili.com/medialist/play/...`)，自動解析 BV 號、標題、UP 主與時長。
   - **B 站防風控機制**：自動翻頁間加入 800ms~1500ms 隨機擬人化延遲，安全穩定杜絕頻率限制。

2. **🧠 LLM 批次分類引擎 (支援 75 部大批次與冷卻倒數)**：
   - **多模型與自訂支援**：預載 **Google Gemini** (Gemini 3.6 Flash / 1.5 Flash / 1.5 Pro)、**OpenAI** (GPT-4o mini / GPT-4o) 以及「自訂模型 ID」。
   - **75 部大容量批次**：大幅縮減 API 請求次數（561 部影片僅需 7~8 次請求），徹底壓在免費頻率上限之內。
   - **即時秒級冷卻倒數**：若觸發 Google 每日/每分鐘配額限制，Popup 介面即時動態倒數冷卻並自動接續重試，保證不報錯、不中斷。

3. **🎯 輕量單鍵微調分類（隨點隨改 & 即時同步）**：
   - 每個影片項目右側嵌入微型「**📁 移至分類**」下拉選單。
   - 支援快速更換至現有分類或直接「➕ 新建分類」，切換瞬間即時遷移、刷新卡片計數並自動持久化儲存。
   - 微調成果無縫連動至 YouTube 原生建立播放清單與所有匯出格式。

4. **🤖 一鍵在 YouTube 建立播放清單 / 在 Bilibili 建立收藏夾**：
   - 每個分類卡片支援一鍵「**➕ 建立清單**」(YouTube) 或「**➕ 建立收藏**」(Bilibili)。
   - **YouTube 原生引擎**：透過本地 Innertube API 與 SAPISIDHASH 認證，秒速建立全新播放清單、設定隱私度（私人 / 不公開 / 公開）並自動批次加入影片。
   - **Bilibili 原生引擎**：透過 B 站 Web API 與 CSRF (bili_jct) 認證，支援 BVID/AID 自動轉換與批次加入，一鍵在 B 站個人空間建立對應名稱之收藏夾！

5. **⚡ 0 Token 快速純擷取（背景執行 & 免 API Key 快速備份）**：
   - 提供「**⚡ 僅擷取 (0 Token 匯出)**」功能，無須消耗任何 AI Tokens 或填寫 API Key。
   - 支援**獨立背景服務 (Background Service Worker)** 執行，關閉 Popup 視窗依然持續滾動載入，完成後發送桌面通知。
   - 秒級自動滾動載入完整清單的所有影片，並一鍵匯出為 **Markdown 報表、JSON 或 CSV** 試算表。

6. **📂 支援 JSON / CSV 檔案直接匯入（0 Token 消耗）**：
   - 支援將先前匯出的 `.json` 或 `.csv` 分類檔案直接匯入回擴充功能。
   - 匯入後瞬間還原分類卡片，直接跳過 AI 分析階段。

7. **🔔 Chrome 桌面通知即時提醒**：
   - 支援背景分析完成或異常中斷時自動發送系統桌面通知，無需盯著視窗等待。

8. **🎨 現代化深色 UI**：
   - 即時分頁狀態與平台辨識（自動切換 🔴 YouTube / 🔵 Bilibili 徽章）。
   - 雙階段進度條（DOM 擷取進度 ➔ AI 批次分類進度）。
   - 手風琴式分類卡片（依影片數量自動排序、支援展開/收合、點擊直達影片）。
   - 多種格式匯出：**📋 一鍵複製 Markdown**、**💾 匯出 JSON**、**📊 匯出 CSV**。

9. **🔒 安全與隱私保護**：
   - API Key 僅儲存於使用者本機 `chrome.storage.local`，絕不上傳任何第三方伺服器。

---

## 🛠️ 安裝方式 (Chrome 開發者模式)

1. Clone 本儲存庫至本機：
   ```bash
   git clone https://github.com/Uyen666/YoutubePlaylistManager.git
   ```
2. 開啟 Chrome 瀏覽器，在網址列輸入 `chrome://extensions/` 並按下 Enter。
3. 開啟右上角的「**開發者模式** (Developer mode)」。
4. 點選左上角的「**載入未封裝項目** (Load unpacked)」。
5. 選擇本專案所在資料夾（即包含 `manifest.json` 的目錄）。
6. 安裝完成後，即可在瀏覽器工具列中看見擴充功能圖示。建議將其固定 (Pin) 到工具列以方便使用。

---

## 🔑 取得 API 金鑰

本擴充功能支援兩種模型供應商，請依需求取得對應 API Key：

### 1. Google Gemini API (推薦 - 提供免費額度且速度極快)
1. 前往 [Google AI Studio](https://aistudio.google.com/app/apikey)。
2. 登入 Google 帳號後點選「**Create API key**」。
3. 複製產生的金鑰並貼入擴充功能的設定面板中。

### 2. OpenAI API
1. 前往 [OpenAI Platform API Keys](https://platform.openai.com/api-keys)。
2. 登入後點選「**Create new secret key**」。
3. 複製金鑰並貼入擴充功能設定中。

---

## 📖 使用教學

1. **開啟目標播放清單或收藏夾**：
   - **YouTube**：開啟播放清單頁面（例：`https://www.youtube.com/playlist?list=...`）。
   - **Bilibili**：開啟個人空間收藏夾（例：`https://space.bilibili.com/<uid>/favlist`）。
2. **開啟擴充功能**：
   - 點擊工具列上的擴充功能圖示，介面將自動識別平台並標註徽章。
3. **完成初次設定**：
   - 點擊右上角「⚙️」開啟偏好設定。
   - 選擇模型（預設推薦 `Gemini 3.6 Flash`）。
   - 貼上您的 API Key。
   - 依需求自訂分類標籤或點擊快速預設按鈕，點擊「💾 儲存設定」。
4. **開始分析**：
   - 點擊「🚀 **開始擷取並進行 AI 分類**」大按鈕。
   - 擴充功能將在背景自動滾動/翻頁擷取影片，並分批送交 AI 分析。
5. **檢視、微調與建立/匯出**：
   - **手風琴檢視**：點擊各分類卡片展開查看影片列表。
   - **單鍵微調分類**：若想修正特定影片分類，直接在影片右側下拉選單點選目標分類（或新建分類），即時遷移並自動同步。
   - **一鍵建立 YouTube 清單 / B 站收藏夾**：點擊分類卡片右上角的「➕ 建立清單」(YouTube) 或「➕ 建立收藏」(Bilibili)，自動在帳號建立全新播放清單/收藏夾並加入該分類之所有影片。
   - **多元格式匯出**：點擊「📋 複製 Markdown」貼至 Notion / Obsidian，或點擊「💾 匯出 JSON」/「📊 匯出 CSV」儲存結構化資料。

---

## 📄 授權條款
本專案採用 [MIT License](LICENSE) 授權。
