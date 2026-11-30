# 用程式碼拍教學動畫：完整產線與可複製提示詞

不開剪輯軟體，畫面、字幕、配音全部由程式產生。

這個倉庫整理了完整做法，並把提示詞拆成獨立檔案，方便直接複製使用。

- 線上教學頁：開啟 GitHub Pages 後可用（步驟見下方）
- 提示詞檔案：`prompts/` 資料夾
- 示範案例：`examples/` 資料夾

## 產線七步驟

| 步驟 | 做什麼 | 重點 |
|---|---|---|
| 1 選對模型 | 複雜任務用大模型 | 以官方模型頁為準 |
| 2 八參數提示詞 | 一次給齊規格 | 形容詞換成數字 |
| 3 分鏡 JSON | 先產出分鏡表 | 畫面、配音、字幕同步 |
| 4 畫面＋自我修正 | 渲染、截圖、自查 | 品質差距主要在這一步 |
| 5 配音 | 加停頓與語氣 | 機械感多來自語調太平 |
| 6 對齊字幕 | Whisper 取時間戳 | 文字以原稿為準 |
| 7 渲染成片 | 逐格截圖 + ffmpeg | 同一個 t 畫面要相同 |

## 提示詞清單

| 代號 | 用途 | 檔案 |
|---|---|---|
| A | 八參數總提示 | [prompts/A-eight-params.md](prompts/A-eight-params.md) |
| B | 分鏡 JSON 產生器 | [prompts/B-storyboard-json.md](prompts/B-storyboard-json.md) |
| C | 完整產線（畫面→配音→字幕→MP4） | prompts/C-claude-code-pipeline.md |
| D | 自我驗收回圈 | prompts/D-self-check.md |
| E | 配音稿標註 | prompts/E-voice-script.md |
| F | 逐字字幕對齊 | prompts/F-subtitle-align.md |
| G | 24 秒直式 Reels 版 | prompts/G-reels-24s.md |

## 資料夾結構

```
claude-animation-teaching/
├─ index.html              線上教學頁
├─ README.md               本說明
├─ prompts/                提示詞（A–G）
└─ examples/
   └─ enoden-sunset/       3D 示範案例（獨立路徑）
```

## 如何開啟 GitHub Pages

1. 進入倉庫 → **Settings**
2. 左側選 **Pages**
3. Source 選 **Deploy from a branch**
4. Branch 選 `main`，路徑選 `/ (root)`
5. 按 **Save**

約 1–3 分鐘後即可使用：
`https://whocare-lab.github.io/claude-animation-teaching/`

## 注意事項

- 江之島電鐵案例僅為 3D 示範，與主產線（2D 教學動畫）不同，已獨立放置。
- API 金鑰只放環境變數，勿貼進提示詞或程式。

## 授權

教學內容與提示詞歡迎分享與修改，請保留出處。