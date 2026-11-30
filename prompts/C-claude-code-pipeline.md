# C｜完整產線（畫面→配音→字幕→MP4）

適用：Claude Code（需 Node.js、ffmpeg、Python）

把分鏡變成完整影片。

```text
請依照已確認的 storyboard.json，完成整支教學動畫的產出流程：

1. 使用 HTML + CSS + GSAP 產出可在瀏覽器播放的動畫
2. 逐格截圖（或使用 headless 瀏覽器）
3. 使用 ffmpeg 合成為 MP4（H.264，1920x1080，30fps）
4. 若有配音稿，依標註產出語音並對齊
5. 產出最終成片與簡短說明

技術約束：
- 禁止 Math.random()、Date.now()
- 同一個 t 畫面必須完全相同
- 中文使用 Noto Sans TC

完成後請提供檔案路徑與預覽方式。
```