# 用程式碼拍教學動畫

完整產線：從分鏡 JSON → 語言模型生成程式碼 → 瀏覽器渲染 → 配音與字幕

這個倉庫提供可直接複製使用的提示詞模板，讓你用 Claude、Grok 或其他語言模型，以「描述 + 程式碼」的方式製作教學動畫，而不是傳統剪輯軟體。

## 核心思想

語言模型不擅長「畫」，但擅長「描述」。  
把畫面變成結構化的分鏡 JSON + 動畫程式碼（GSAP / HyperFrames / Remotion / Three.js），模型就能穩定產出高品質教學動畫。

## 使用步驟

1. 複製 `index.html` 裡的 **8 參數提示詞模板**
2. 填入你的主題、觀眾、分鏡內容
3. 貼給 Claude Opus / Grok，讓它先產出 `storyboard.json`，再產出完整動畫程式碼
4. 在瀏覽器開啟 HTML 預覽
5. 必要時進行自我修正回圈（截圖 → 讓模型修正）
6. 配上語音（ElevenLabs 或其他 TTS）與字幕（Whisper 字級時間戳）

## 檔案說明

| 檔案 | 說明 |
|------|------|
| `index.html` | 主要教學頁面，含完整提示詞模板與複製按鈕 |
| `storyboard.json` | 分鏡範例（江之島電鐵夕陽案例） |
| `enoden-sunset.html` | 江之島電鐵夕陽海景列車示範（Three.js 電影感） |

## 開啟 GitHub Pages

1. 進入此倉庫 → **Settings**
2. 左側選單找 **Pages**
3. **Source** 選擇 `Deploy from a branch`
4. Branch 選 `main`，路徑選 `/ (root)`
5. 按 **Save**

約 1–2 分鐘後，網址會出現：  
`https://whocare-lab.github.io/claude-animation-teaching/`

直接開啟 `enoden-sunset.html` 的網址：  
`https://whocare-lab.github.io/claude-animation-teaching/enoden-sunset.html`

## 注意事項

- 江之島電鐵案例僅為示範，不是教學動畫產線的主要功能。
- 主要教學内容在 `index.html`。
- 提示詞模板設計為「可直接複製貼上」使用。

## 授權

MIT License — 可自由使用、修改與分享。