# NotebookLM 資訊圖表風格一覽表

風格範例視覺展示面板與提示詞資料庫。完整鏡像收錄 NotebookLM 常用視覺風格與 BananaX 300 款設計資料庫，支援即時 Google Sheets 雲端連線、本地快取資料集與離線備用展示集。

## 🌟 核心特色

- **雙核心分頁系統**：
  1. **NotebookLM 風格**：收錄可愛風 (Kawaii)、黏土風 (Clay)、手繪筆記 (Sketch Note)、動漫風 (Anime)、社論風格 (Editorial)、教學 (Instructional)、便當盒排版 (Bento Grid)、積木 (Bricks)、科學 (Scientific) 與專業商務 (Professional)。
  2. **bananaX 提示詞庫**：整合收錄 300 款通用資訊圖表設計、商業提示詞庫與評估指標（收藏夾 favorites 直通）。支援全螢幕、新分頁開啟與即時更新。
- **安全存取防護**：整合純前端 Web Crypto API 原生 SHA-256 加密雜湊驗證門禁，保障展示環境安全與資料存取控制，未經授權無法檢視內容。
- **三重備援資料架構**：
  1. Google Sheet CSV 雲端即時連線
  2. 本地 `styles.json` 快取資料庫
  3. 離線備用內建展示集
- **極致視覺體驗**：
  - 4:6 黃金比例卡片版面與精緻圓角設計。
  - 支援深淺色（Dark / Light Mode）一鍵切換。
  - 雙欄式無縫詳細彈窗（支援原尺寸大圖新分頁檢視與平滑縮放）。
  - 100% 完整收錄本地高清範例圖檔與風格圖示。

## 🚀 部署與本機預覽

本專案支援純靜態網頁架構，已發布於 GitHub Pages：

```bash
# 本地伺服器預覽
python -m http.server 8080
```
瀏覽器訪問 `http://localhost:8080`
