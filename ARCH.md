# ARCH.md — Emoji 架構說明（公開版）

本文件僅描述公開靜態網站的前端結構與資料流，不含任何私人環境資訊。

## 系統架構總覽

```mermaid
flowchart LR
  User["使用者瀏覽器 / PWA"] --> Pages["GitHub Pages (靜態根目錄)"]
  Pages --> HTML["index.html (表情庫 + 融合桌單檔)"]
  Pages --> Manifest["manifest.webmanifest + icons"]
  HTML --> Storage["瀏覽器 localStorage (本地狀態)"]
  HTML --> CDN["Google Emoji Kitchen CDN (gstatic.com)"]
```

- **部署方式**：GitHub Pages 原生部署（`Deploy from a branch`，根目錄 `/`）。
- **執行環境**：純前端靜態網頁，無後端伺服器、無資料庫、無帳號系統與第三方追蹤。
- **線上網址**：https://ning811015.github.io/Emojii/

## 核心模組

| 模組 | 職責 |
| --- | --- |
| **表情庫（主頁）** | 依情緒／用途分類瀏覽 Emoji 與顏文字、關鍵字搜尋、隨機推薦、一鍵複製、長按收藏與最近使用紀錄。 |
| **融合桌（覆蓋頁）** | 內建 Emoji Kitchen 支援組合索引，提供雙格自選、元素搜尋、隨機融合、成品區管理，點擊複製、長按下載融合圖或移除配方。 |
| **本地狀態層** | 將收藏、最近使用、自製與已移除配方儲存在瀏覽器 `localStorage`（key: `emoji-share-state-v1`）；若停用則自動退回當次記憶體暫存。 |
| **PWA 設定** | 透過 `manifest.webmanifest` 與 `icon-192.png`／`icon-512.png` 支援加入主畫面獨立開啟。 |

## 公開檔案清單

- `index.html`：未壓縮打包的單檔應用程式（含樣式、腳本與組合索引資料）
- `manifest.webmanifest`：PWA manifest（相對路徑設定）
- `icon-192.png`、`icon-512.png`：應用程式圖示
- `.nojekyll`：停用 GitHub Pages 的 Jekyll 建置
- `README.md`：公開專案說明
- `ARCH.md`：本架構文件

## 外部依賴

- **Google Emoji Kitchen CDN**（`https://www.gstatic.com/android/keyboard/emojikitchen/...`）：僅於顯示或下載融合圖時讀取圖片。
