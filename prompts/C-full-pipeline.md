# C｜完整產線（給 Grok Bot）

適用：Grok Bot

在電腦的專案資料夾執行。每一步完成會先回報，不會一口氣跑到底。

把下方整段複製貼上，【　】內換成你自己的內容。

```text
請在目前資料夾建立一條「程式碼拍動畫」產線，依序完成。每一步做完先告訴我結果，再繼續下一步。

0. 環境：檢查 Node.js、ffmpeg、Python 是否已安裝；缺少就列出安裝指令讓我決定，不要自行更改系統設定。
1. 分鏡：讀取 storyboard.json；若不存在，請我提供主題與內容，產生後先讓我確認。
2. 設計系統：若有 design.md 就照它；沒有就用：1920×1080、30 fps、背景 #F4F1EA、文字 #111111、強調 #19C3E6、字型 Noto Sans TC、四周安全邊界 80 px、進場 0.6 秒 ease-out。
3. 畫面：每一幕做成 HTML + GSAP 場景。所有動畫由一條暫停（paused）的 GSAP timeline 控制，並提供 window.seek(t) 讓外部指定時間。禁止 Math.random()、Date.now()。
4. 預覽與自檢：用 Playwright 開啟頁面，每幕擷取開頭、中間、結尾三張截圖存到 checks/，自己查看是否有文字超框、未對齊、中文缺字；有問題就修正並重新截圖，最多 3 輪，最後列出仍未解決的問題。
5. 配音：依 storyboard 的 narration 產生配音稿 voice_script.txt（標註停頓與語氣）。若環境變數 ELEVENLABS_API_KEY 存在，再呼叫 API 產生每幕音檔；不存在就停在這一步，告訴我需要什麼。不要把金鑰寫進任何檔案。
6. 時間戳：用 faster-whisper（language="zh"，word_timestamps=True）取得每個字的開始與結束時間。以 storyboard 原文為正確文字，只採用 Whisper 的時間，輸出 words.json 與 subtitles.srt。
7. 音畫同步：依 words.json 調整每幕長度，讓重點動畫剛好在念到關鍵詞時出現。
8. 渲染：以 30 fps 逐格呼叫 seek(t) 截圖，再用 ffmpeg 合併畫面、音軌與字幕，輸出 output/final.mp4（H.264、yuv420p、-preset veryfast）。
9. 回報：影片總長、檔案位置、自檢結果，以及沒有完成或需要我確認的事項。
```
